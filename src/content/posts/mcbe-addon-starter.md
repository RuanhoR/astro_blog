---
title: 开始你的MC Addon创作与应用！
published: 2026-09-08
description: Minecraft 是著名游戏，那么 MC Addon...如何开发呢
tags: ['MC', 'MCX']
category: 'MC'
draft: false
lang: zh
---

注：本文档更多在于Be端，Je端为补充，并不详细

# 一. 认识

## 1. 认识MC Addon分类

MC分为很多版本，模组也是

- Java： 社区更开放，社区国内外更大
- Bedrock： 相对国内玩的人更少，API封闭
- Bedrock - 网易：国内代理版，相对接口开放
- Bedrock - 第三方客户端：如[Levi](https://lamina.levimc.org/zh/)，接口更丰富，并且MCBE的特性近乎保留

## 2. 如何分辨一个文件是什么

- Java：.jar结尾
- Bedrock & 网易：.mcpack，.mcaddon，有些分享用蓝奏云会改成.zip后缀，尝试改成.mcaddon/.mcpack
- Bedrock (Levi): .zip，为不同平台单独构建，需要看准平台

## 3. 使用

### 3.1 安装游戏本体

本站也有下载聚合，在[这](https://mcd.wei.qzz.io)，也可以

- [PCL Java端启动器](https://ifdian.net/p/0164034c016c11ebafcb52540025c377)
- [Be Android](https://mcarc.top/)
- [Be Windows](https://mcappx.com)

### 3.2 安装模组

#### (1 找资源

可以在以下网站找到模组分享：

- [B站](https://bilibili.com)
- [MCPEDL](https://mcpedl.com)
- [CurseForge](https://www.curseforge.com/)
- [McMod](https://mcmod.cn)
- [MineBBS](https://www.minebbs.com/)
- [Klpbbs](https://klpbbs.com)

## 注：网易端通常在资源商店下/买，国际版市场下载的包有加密，启动器下的通常更方便（但是一些新的个人的没有，如需要要手动拖到mods里）

#### (2 安装到游戏

- Be端

1. 手机端可看以下教程
<iframe src="https://player.bilibili.com/player.html?bvid=BV1vu411h7ZH&autoplay=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" style="width: 100%;height:100%"></iframe>

2. 电脑端可看以下教程
<iframe src="https://player.bilibili.com/player.html?bvid=BV18u4m1A7ME&autoplay=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" style="width: 100%;height:100%"></iframe>

3. 网易端直接官方工具即可，看[Netease MC](https://mc.163.com)的相关文档

4. Levi 等端，见其官方文档，如[Levi User Guide](https://lamina.levimc.org/zh/user_guides/install/)

- Je 端
可以看以下视频
 <iframe src="https://player.bilibili.com/player.html?bvid=BV14e4y1z7sb&autoplay=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" style="width: 100%;height:100%"></iframe>

# 二. 开发

## 1. MCBE Vanilla

Be 原版写起来其实很折磨...这里列出一些开发资源

- [Wiki 中关于附加包的介绍](https://zh.minecraft.wiki/w/%E9%99%84%E5%8A%A0%E5%8C%85)
- [Bedrock Wiki](https://wiki.bedrock.dev)
- [官方文档（中文不全，建议读英文）](https://learn.microsoft.com/en-us/minecraft/creator/?view=minecraft-bedrock-stable)

### 直接写包

要先认识游戏目录（新版：`C:\Users\Administrator\AppData\Roaming\Minecraft Bedrock\Users\Shared\games\com.mojang`，详细见[Wiki 相关介绍](https://zh.minecraft.wiki/w/Com.mojang)）里的文件

我们需要用到 `behavior_packs` 和 `development_behavior_packs` 去放 [行为包](https://zh.minecraft.wiki/w/%E8%A1%8C%E4%B8%BA%E5%8C%85)；用到 `development_resource_packs` 和 `resource_packs` 去放 [资源包](https://zh.minecraft.wiki/w/%E8%B5%84%E6%BA%90%E5%8C%85)

直接写包呢，首先要新建文件夹在上述游戏目录（`development_`开头的是用于开发的，不会在世界中复制），名称随意，下面都创建一个[Manifest](https://zh.minecraft.wiki/w/%E6%B8%85%E5%8D%95%E6%96%87%E4%BB%B6)，格式看wiki。

然后在里面写mcfunction，动态控制器...

### 使用我的框架 MBLER & MCX

下载 [Nodejs](https://nodejs.org) （要求： >= 22，会附带`npm`），建议先装个[pnpm](https://pnpm.io)

```bash
npm i -g pnpm
```

然后：

```bash
pnpm create mbler
# 不能使用 pnpm，npm也行
npm create mbler
```

根据提示完成，然后在`mbler.config.js`把默认关闭的`outGameOnDev`改为 `true`
![默认配置](./img/3c24bbad-3270-4c75-97b3-a3bb87134792.png)

> 默认配置

## 然后，用 mcx & mbler 工具链开发原版模组！支持dev-ws（使用`pnpm dev --enable-dev-ws`），manifest自动生成等等

网易看[163](https://mc.163.com/newdev)
