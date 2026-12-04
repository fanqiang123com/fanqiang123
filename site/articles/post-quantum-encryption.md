---
layout: PortalLayout
title: 后量子加密是什么？用两个实验看懂 RSA 和 ML-KEM
articleId: post-quantum-encryption
author: 翻墙123
description: 用两段可以本地运行的代码，比较 RSA 加密和 ML-KEM 密钥封装，再看 HTTPS、SSH 和代理节点该怎么判断有没有用上后量子方案。
---

两台电脑第一次通信，怎样得到一把只有彼此知道的临时密钥？这一步叫密钥协商。后量子密码学要解决的是，今天建立连接的方式，能不能保护这条连接里几年后仍需保密的内容。

## 为什么要提前换密钥协商算法？

RSA 的公钥里有一个很大的整数，它由两个大质数相乘而成。从两个质数算乘积很快，拿到乘积再找回那两个数则难得多。现代 HTTPS 常见的 X25519 依赖另一道数学难题，也就是椭圆曲线离散对数。

足够强的量子计算机有望用 Shor 算法高效解决这两类难题。假如有人今天保存握手记录和加密流量，将来又能从握手记录推回当年的会话密钥，就有机会读取那些旧流量。这就是「先收集，后解密」的风险。最需要提前考虑的是那些保密期很长的数据。

HTTPS 建立连接还涉及两个不同的问题。证书和签名用来验证对方身份，密钥协商用来建立会话密钥，后续数据再由 AES-GCM 等对称加密保护。换掉其中一环的算法，只改变那一环的安全性。

## 实验一：用 RSA 公钥加密一条短消息

两段实验都可用 Node.js 24.7.0 或更新版本直接运行。把每段代码各存成一个 `.mjs` 文件，执行 `node rsa.mjs` 或 `node ml-kem.mjs`。它们只在本机运行，每次临时生成密钥，用公开测试文字即可。

下面用 RSA-OAEP 加密一条短消息。公钥可以发给发送方，接收方用自己保留的私钥还原消息。

```js
import {
  constants,
  generateKeyPairSync,
  privateDecrypt,
  publicEncrypt,
} from 'node:crypto'

const { publicKey, privateKey } = generateKeyPairSync('rsa', {
  modulusLength: 2048,
})
const options = {
  padding: constants.RSA_PKCS1_OAEP_PADDING,
  oaepHash: 'sha256',
}
const message = Buffer.from('hello')
const ciphertext = publicEncrypt({ ...options, key: publicKey }, message)
const decoded = privateDecrypt({ ...options, key: privateKey }, ciphertext)

console.log(ciphertext.length, decoded.toString())
```

输出是 `256 hello`。前面的数字是密文的字节数，后面是用私钥解出的原文。这里的 RSA 操作用来观察公钥与私钥的分工。现代 TLS 1.3 不使用这种 RSA 加密方式交换会话密钥。

## 实验二：用 ML-KEM 让双方拿到同一份秘密

ML-KEM 是 NIST 在 FIPS 203 中标准化的密钥封装机制。它依赖的是带误差的模格问题。可以先想象一组彼此关联的算式，每条公开结果都加了新的小误差。手里没有私钥的人，必须同时处理这些带误差的关系，无法靠简单的消元把秘密变量求出来。目前还没有已知的高效量子算法能解开 ML-KEM 依赖的难题。

运行下面的例子时，发送方拿接收方的公钥做**封装**，当场得到一份共享秘密，以及一段可发送的封装密文。接收方用私钥对这段密文**解封装**，得到同一份共享秘密。

```js
import {
  decapsulate,
  encapsulate,
  generateKeyPairSync,
  timingSafeEqual,
} from 'node:crypto'

const { publicKey, privateKey } = generateKeyPairSync('ml-kem-768')
const { sharedKey: senderSecret, ciphertext } = encapsulate(publicKey)
const receiverSecret = decapsulate(privateKey, ciphertext)

console.log(ciphertext.length, senderSecret.length)
console.log(timingSafeEqual(senderSecret, receiverSecret))
```

第一行输出 `1088 32`，依次是封装密文和共享秘密的字节数。第二行输出 `true`，表示双方各自算到了同一份秘密。**网络上传的是 1088 字节的封装密文。** 后续协议从共享秘密派生会话密钥，再用会话密钥保护真正要传的消息。

真实部署常把两种密钥协商合在一起。以 TLS 1.3 的 `X25519MLKEM768` 为例，握手从 X25519 和 ML-KEM-768 各取得一份秘密，再把两份结果交给 TLS 的密钥派生流程。这样保留了传统方案的保护，也降低了以后用量子计算解开旧握手的风险。

## 平时怎么看有没有用上？

| 场景 | 要看的信息 |
| --- | --- |
| HTTPS | 看这一段 TLS 握手实际协商的组名。出现 `X25519MLKEM768`，说明使用了这套混合密钥协商。网站经 CDN 转发时，浏览器到 CDN 和 CDN 到源站要分开看。 |
| SSH | 连接自己的服务器时加上 `ssh -v`，在输出中找 `kex: algorithm:`。在 OpenSSH 里，`mlkem768x25519-sha256` 是一种后量子混合密钥协商。OpenSSH 10.1 起，协商结果没有使用后量子算法时默认会提醒。 |
| Tailscale | 两台设备均使用 1.106 或更新版本时，它们建立的隧道握手会在 WireGuard 基础上加入 ML-KEM-768。在 1.106.4 或更新版本上，用 `tailscale status --verbose` 查看对应设备的连接是否标有 `hybrid-pq`。 |
| 代理节点 | 先确认客户端内核、节点和支持的协议层。VLESS 自身的加密和外层 TLS 或 REALITY 各有配置。服务商官网的 HTTPS 测试只覆盖官网连接，节点要单独核对。|

两端都支持是协商成功的前提，判断一次连接用到了什么，以这次握手实际选定的算法为准。排查节点或发日志求助时，可附上客户端版本和协商算法名。订阅地址、二维码和配置内的凭据先按[订阅链接保护指南](/articles/subscription-privacy.html)遮好。
