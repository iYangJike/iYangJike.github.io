---
title: MiSans 小米字体：10 字重全可变、10 万字符、全球免费商用
published: 2026-12-16T19:00:00+08:00
description: 小米 MiSans Global 实用速查：20+ 书写系统 / 600+ 语言 / 10 万字符，10 个字重全部可变，全球免费商用。附 macOS 安装、网页 @font-face、字体子集化命令，以及 VF 字重轴偏移、L3 生僻字库两个坑。
tags:
  - 字体
series: 工具相关
---

官网在这儿，方便以后直接翻：**[hyperos.mi.com/font/zh](https://hyperos.mi.com/font/zh/)**（下载页：[/font/zh/download](https://hyperos.mi.com/font/zh/download)）。

MiSans 是 Xiaomi HyperOS 的系统默认字体，也是目前免费字体里少见的「全家族可变 + 覆盖 20 多种书写系统」的选手。做界面、写文档、出图都能用，商用也不收钱。

## 关键数字

| 指标 | 数值 |
| --- | --- |
| 书写系统 | 20+ |
| 支持语言 | 600+ |
| 字符总量 | 100,000+ |
| 字重 | 10 个（Thin → Heavy） |
| 格式 | VF / OTF / TTF / WOFF / WOFF2 |
| 授权 | 全球免费商用 |

设计原则写在官网上就三个词：简约 / 清晰、人文 / 易读、视觉统一。它是小米主导，联合**蒙纳字库（Monotype）**和**汉仪字库**一起做的：蒙纳包了泰语、老挝语和印度语系，汉仪包了繁体中文、阿拉伯语、藏文、缅甸语、高棉语。

## 家族成员

不是单个字体，是一整套。挑之前先看要覆盖哪种语言：

| 子字体 | 字符数 | 字重 | 语言数 |
| --- | --- | --- | --- |
| MiSans（简中为主） | 29,608 | 10 + 可变 | 11 |
| MiSans Latin | 1,350 | 10 + 可变 | 311 |
| MiSans TC（繁中） | 15,116 | 10 + 可变 | 5 |
| MiSans L3（生僻字） | 60,340 | 1（仅 Regular） | 1 |
| MiSans Tibetan（藏文） | 1,944 | 10 + 可变 | 4 |
| MiSans Arabic（阿拉伯） | 876 | 10 + 可变 | 71 |
| MiSans Devanagari（天城文） | 989 | 10 + 可变 | 90 |
| MiSans Gurmukhi（古木基文） | 693 | 10 + 可变 | 1 |
| MiSans Thai（泰文） | 153 | 10 + 可变 | 7 |
| MiSans Lao（老挝文） | 135 | 10 + 可变 | 3 |
| MiSans Myanmar（缅甸文） | 171 | 10 + 可变 | 6 |
| MiSans Khmer（高棉文） | 339 | 10 + 可变 | 1 |

只有 MiSans L3 不支持可变——它专门补 GB18030-2022 级别 3 的生僻字，一个字重就够用了。

## 授权：免费商用，但有三条边界

FAQ 原话是「MiSans Global 所有的字体都是供全球免费商用，您可以在任何平台、任何商业项目中使用」。但有三个条件别忽略：

1. **用了要标注**：软件里要注明使用了 MiSans 字体。
2. **不能改字形**：可以自由调粗细、间距，但不得对字体做外观上的改编或二次开发。
3. **不能再分发字体文件**：不能单独把字体包租赁、转授、出借给别人，也不能重新分发或售卖字体软件本身。

第 3 条有个明确的例外：**用 MiSans 创作出来的作品**（Logo、App、宣传物料、图片）可以随便分发和售卖。受限的只是字体文件本身。

Web 字体算不算「再分发」，协议没细说。保守做法是子集化后随站点资源一起提供、不做独立下载入口；对授权敏感的商用项目，建议自己过一遍[许可协议原文](https://hyperos.mi.com/font/zh/download)再上。

## 用法一：本地安装

下载解压后，把需要的字重拖进系统字体库就行。命令行更快：

```bash
# macOS：用户级字体库，不用 sudo
cp ~/Downloads/MiSans/*.ttf ~/Library/Fonts/

# 验证是否装上了
fc-list 2>/dev/null | grep -i misans
```

Windows 直接右键 `.ttf` → 安装，或者批量拷进用户字体目录：

```powershell
Copy-Item "C:\Downloads\MiSans\*.ttf" "$env:LOCALAPPDATA\Microsoft\Windows\Fonts"
```

设计稿里用的话，Figma / Sketch / PS 重启后就能选到 `MiSans`。想确认某个字重叫什么，字重名就是那 10 个：Thin、ExtraLight、Light、Normal、Regular、Medium、Demibold、Semibold、Bold、Heavy。

## 用法二：网页引入（自己托管）

官方给的是 OTF/TTF，网页端优先转成 WOFF2 再上。静态字重按文件引：

```css
@font-face {
  font-family: "MiSans";
  src: url("/fonts/MiSans-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "MiSans";
  src: url("/fonts/MiSans-Semibold.woff2") format("woff2");
  font-weight: 600;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "MiSans", system-ui, -apple-system, "PingFang SC", sans-serif;
}
```

如果用可变字体（MiSansVF），一个文件顶十个，但要把字重声明成区间：

```css
@font-face {
  font-family: "MiSans VF";
  src: url("/fonts/MiSansVF.woff2") format("woff2-variations");
  font-weight: 100 900;
  font-display: swap;
}
```

## 用法三：CDN 快速试玩

只想先看看效果，可以用社区做的分包版（[misans-webfont](https://github.com/mobeicanyue/misans-webfont)，把字体按 unicode-range 切成 188 份，浏览器只拉用到的字）：

```html
<link rel="stylesheet" href="https://cdn.bootcdn.net/ajax/libs/misans-webfont/4.3.1/misans-style.css" />
<style>
  body { font-family: "MiSans", sans-serif; }
</style>
```

两个坑先说在前面：

- 这个 `misans-style.css` 会把 **10 个字重全部 @import**，而每个字重的 `font-weight` 都写死成 `400`。同字体族、同字重、同 unicode-range 的多个 `@font-face`，后声明的会覆盖前面的——所以想指定字重，就别引总入口，单独引一个：

  ```html
  <link rel="stylesheet" href="https://cdn.bootcdn.net/ajax/libs/misans-webfont/4.3.1/misans/misans-regular/result.css" />
  ```

- 它是第三方对字体的再打包，字体版权仍归小米，商用前按上面第 3 条边界自己判断。

## 中文字体上网页的前提：子集化

MiSans 简中字库 29,608 个字符，整包 WOFF2 传到网页上至少几 MB，首屏直接废掉。正确做法是只打包页面实际用到的字：

```bash
pip install fonttools brotli

# 把页面里的所有字符抽成一行（或直接喂一个 txt）
pyftsubset MiSans-Regular.ttf \
  --text="$(cat chars.txt)" \
  --flavor=woff2 \
  --layout-features='*' \
  --output-file=MiSans-subset.woff2
```

`chars.txt` 里放页面出现的全部字符，产物体积通常能压到几十 KB。要自动化按页分包，用[中文网字计划](https://chinese-font.netlify.app/)的 [cn-font-split](https://github.com/KonghaYao/cn-font-split)，就是上面那个 CDN 库用的工具。

## 两个真实的坑

**坑一：VF 的 wght 轴不是标准的 100–900。**

标准字体里 400 是 Regular、700 是 Bold。MiSans VF 的实际轴值是 Thin 150 / ExtraLight 200 / Light 250 / Normal 305 / **Regular 330** / Medium 380 / Demibold 450 / Semibold 520 / **Bold 630** / Heavy 700（社区实测，见[这篇修正笔记](https://zhuanlan.zhihu.com/p/1938296293849035201)）。

也就是说写 `font-weight: 400` 实际落在 Medium 附近，`font-weight: 700` 会跑到 Bold 和 Heavy 之间，看起来比设计稿更粗。用可变字体时想精确控制，直接指定轴值：

```css
.title {
  font-family: "MiSans VF", sans-serif;
  font-variation-settings: "wght" 330; /* 真正的 Regular */
}
```

**坑二：MiSans L3 不能当正文用。**

它只有 Regular 一个字重，字量 60,340，专门补生僻字（人名、地名、古文）。正确用法是放在后备字体链里做兜底，而不是整个引进来：

```css
body {
  font-family: "MiSans", "MiSans L3", sans-serif;
}
```

## 选型对比

| 维度 | MiSans | 思源黑体 | 苹方 PingFang SC |
| --- | --- | --- | --- |
| 授权 | 免费商用（有标注/不可改/不可再分发三条限制） | SIL OFL，可自由修改与再分发 | 仅限 Apple 设备显示，不可分发 |
| 字重 | 10 个，全部可变 | 7 个，官方有 VF | 6 个，仅系统内可变 |
| 字符量 | 29,608（简中） | 约 4 万（简中） | 约 3 万 |
| 生僻字 | L3 补到 GB18030-2022 三级 | 较好 | 一般 |
| 中英混排 | Latin 子字体专门调过，混排干净 | 英文偏「思源味」，需搭配 | 极佳 |
| 适合 | 现代 UI、App、多语言产品 | 开源项目、需要改字形 | 仅 Apple 平台界面 |

一句话选型：**做产品界面、要多语言、要可变字重 → MiSans；要改字形或二次开发 → 思源黑体；只在苹果生态里出图 → 苹方最省事。**

## 链接速查

| 用途 | 地址 |
| --- | --- |
| 官网首页 | https://hyperos.mi.com/font/zh/ |
| 下载（分字体/一键全下） | https://hyperos.mi.com/font/zh/download |
| 常见问题 | https://hyperos.mi.com/font/faq |
| 许可协议原文 | https://hyperos.mi.com/font/zh/download |
| Web 分包版 | https://github.com/mobeicanyue/misans-webfont |
| 中文字体分包工具 | https://github.com/KonghaYao/cn-font-split |

装一次就不用再找了，下次直接从上面那张表翻。