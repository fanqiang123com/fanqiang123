---
layout: PortalLayout
title: "Gemini Notebook 可以关闭网页搜索了，怎么只查一份更新公告？"
articleId: gemini-notebook-web-search
author: 翻墙123
description: "关掉网页搜索，Gemini Notebook 仍能读你添加的网页。用 Tor Browser 16.0.4 公告试一试，分清桌面版和 Android 版各自更新了什么，再点开引用核对原文。"
---

2026 年 12 月 9 日，Google 宣布在 **Gemini Notebook**（原 NotebookLM）的对话中加入网页搜索开关。关掉搜索后，AI 仍能读你手动添加的网页。想知道某一版软件到底改了什么，可以只选那份更新公告，让它逐条标出依据。

**网页版的免费账号也能用这个开关**。个人用户需登录 Google 账号，满足当地年龄要求并完成年龄验证。网页版支持日本、新加坡等地，支持名单中未列出中国大陆。用单位或学校账号时，还需管理员开通 Gemini Notebook。

## 只让它查这一版

以 Tor Browser 16.0.4 为例。桌面版和 Android 版的更新日志里都写着 `153.9.0esr`，这个数字指的是同一个组件吗？

1. 在 Tor Project 博客找到 12 月 8 日发布的《New Release: Tor Browser 16.0.4》，复制这篇公告的网址。
2. 在电脑浏览器里打开 Gemini Notebook，新建笔记本。点左侧的「添加来源」，粘贴公告网址。若沿用旧笔记本，在「来源」里只勾选这篇公告。
3. 在「对话」面板点「配置对话」，在关联的应用中关闭 **Web**。这个设置只对当前笔记本生效。

**勾选来源决定用哪份资料，Web 开关决定能否另外搜索。** 即使开着 Web，Gemini Notebook 也只会在你明确要求时搜索网页。

## 点开引用，核对平台和组件

先打开导入的来源，看看 **Full changelog** 下有没有各平台的条目。按网址导入普通网页时，Gemini Notebook 只读取这一页的文字。如果缺了更新列表，可以把这段日志连同小标题复制出来，粘贴为新来源，单独勾选后再问。

> 只看选中的 Tor Browser 16.0.4 公告。请把 Firefox、GeckoView 和 Zstandard 按公告里的平台分组，列出各自的版本号，给每项附上原文引用。公告没写的标为「未列出」。

点击回答里的引用，回到原文看版本号上方的小标题。公告在 **Windows + macOS + Linux** 下列出的是 Firefox，在 **Android** 下列出的是 GeckoView，两者版本号都是 `153.9.0esr`。**Zstandard 1.6.0** 只列在 Android 下，单凭这篇公告，无法断定桌面版也做了同样的升级。

如果读到 `153.8.0esr`，先核对引用指向的版本。那是[上一版 Tor Browser 16.0.3 的组件版本](/articles/tor-browser-16-0-3.html)。16.0.4 公告在更新列表前写着「since Tor Browser 16.0.3」，这里的 16.0.3 是比较的起点。
