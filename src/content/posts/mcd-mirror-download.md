---
title: 我的 MC 镜像下载站，还有几个顺手搭的下载页
published: 2026-12-13
description: 从基岩版 APK 到启动器、服务端，再到命令行工具与 VMware 镜像，聊聊我搭的这套下载聚合站。
image: ./img/mcd-mirror-cover.png
tags: ['MC', '网站']
category: Website
draft: false
lang: zh
---

# 这是个啥

一句话：把 Minecraft 基岩版（BE）相关的下载都收在一个地方。

很多人找资源要满世界翻：手机 APK 去一个站、Windows 版去另一个站、启动器再去 GitHub 翻 Release，服务端还得单独找。我干脆做了个聚合站，把能镜像的都镜像一遍，能直链的都解析成直链，点一下就能下。

主站：[https://mcd.wei.qzz.io](https://mcd.wei.qzz.io)

> 非官方站点，只收集社区软件。Minecraft 是 Mojang 的商标，与 Mojang / Microsoft 无关。

# 站里能下什么

## 基岩版手机端（MCBE）

按大版本组浏览，从 1.x 一路到 26.x 的历史版本都在，分 `arm64-v8a` / `armeabi-v7a` 两种架构，点版本卡片上的架构按钮就能拿到直链。数据来自社区整理（zhao_il、BBK.endyun.ltd 等），除了「移动云盘通道」以外都是直接来自上游。

## Windows 版

基岩版 Windows 版本（Appx / exe），支持 `x64` / `x86` / `arm`。原始来源是 MCAPPX.com，这里做的是搬运和整理。

## BDS 服务端

Minecraft 基岩版 BDS 服务端官方包，分 Windows / Linux 两个平台，本站镜像直下，开服的朋友直接拿走。

## 社区启动器

FCL、Axolotl、HMCL、PCL 都有入口：

- FCL、Axolotl 从 GitHub Release 拉取，本站加了一层 `gh-proxy.com` 代理，并额外搬运一份到移动云盘，防止 GitHub 抽风或访问慢；
- HMCL、PCL 直接导向源站；
- 网易版也给了官方入口。

## 杂项与排行

首页还有「杂项文件下载」（Minecraft 框架、MCDP、Xbox 组件、Microsoft Store 安装包等）和「下载排行」——排行是根据移动云盘外链分享的累计下载次数每日自动更新的。

# 顺手的几个镜像页

除了主站，还挂了几个小页面，都是同一个思路：能镜像就镜像，能直链就直链。

## execfile —— 命令行工具目录

[https://a.p.z.ruanhor.dpdns.org/cdn/d/execfile](https://a.p.z.ruanhor.dpdns.org/cdn/d/execfile)

一个朴素的目录索引页，里面放的是常用命令行工具的镜像：

```
[dir] llama.cpp
[dir] aria2
[dir] ffmpeg
[dir] 7-zip
```

在服务器或本地要临时抓个二进制，点进去下就行，不用去各种官网翻版本。

## vdownload —— VMware 下载站

[https://wei.qzz.io/vdownload](https://wei.qzz.io/vdownload)

一个 VMware 相关的小站，包含：

- VMware Workstation 安装包（附激活码，仅作记录）；
- ISO 镜像下载：目录列表实时读取云盘，还在上传的分卷可能暂时缺失，点「刷新列表」即可重新读取，点目录进下一级，点文件名直接下载。

# 大概是怎么实现的

主站是 Vue + Vite 的前端，构建时会跑一遍 SSR 预渲染，把每个路由生成成独立 HTML，这样不跑 JS 的爬虫也能读到真实的标题和正文；最后部署在 Cloudflare Workers 上，直接接管 `mcd.wei.qzz.io/*` 的 zone 路由，不动 DNS。

后端是同一套 lm0blog 里的 `cf-worker-api`，`/mcdownload/*` 系列接口负责版本列表和下载链接解析，数据以 `{ code, data }` 信封返回。前端拿到版本列表后再按需请求具体版本的下载来源，移动云盘那部分会走一个解析子服务换成直链，还带可选的 `sha256` 校验。

镜像同步则交给流水线：把上游的包搬到移动云盘，页面上用一条进度条展示覆盖情况，哪些版本同步了、哪些还没，一目了然。

# 声明

这些都是搬运和聚合，版权归各自上游。直链解析是自建子服务，**请勿滥用，仅供学习**。如果某个来源失效了，换一个来源或者等同步流水线跑一轮即可。

# 链接汇总

- MCDownload 主站：[https://mcd.wei.qzz.io](https://mcd.wei.qzz.io)
- execfile 工具镜像：[https://a.p.z.ruanhor.dpdns.org/cdn/d/execfile](https://a.p.z.ruanhor.dpdns.org/cdn/d/execfile)
- VMware 下载站：[https://wei.qzz.io/vdownload](https://wei.qzz.io/vdownload)

---

> 使用大肥鱼（Deepseek v4.1 flash）辅助编写
