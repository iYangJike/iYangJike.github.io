---
title: 得意黑 Smiley Sans：6° 斜切的中文标题字，OFL 开源可改可商用
published: 2026-12-16T19:37:00+08:00
description: 得意黑实测速查：8335 汉字、单字重 6° 斜切窄体、OFL 开源且允许二次开发（须改名）。附真实体积（woff2 1.1MB）、brew 安装、59 片 unicode-range 分包 CDN、6 个坑，以及和 MiSans、思源黑体的选型对比。
tags:
  - 字体
series: 工具相关
---

项目地址：**[github.com/atelier-anchor/smiley-sans](https://github.com/atelier-anchor/smiley-sans)**（15,012 star，v2.0.1 单包下载 35 万+）。官网：[atelier-anchor.com/typefaces/smiley-sans](https://atelier-anchor.com/typefaces/smiley-sans/)。

一句话定位：**这是一款标题字，不要拿它当正文用。** 6° 斜切、字宽压窄 20%、取法 80 年代手绘美术字，个性极强——这既是它最大的价值，也是它唯一的限制。

## 关键数字

| 指标 | 数值 |
| --- | --- |
| 汉字 | 8,335 |
| 拉丁字母 | 415（覆盖 100+ 种语言） |
| 字重 | **1 个**（Regular，自带斜切，无可变轴） |
| 倾斜角度 | 6° |
| 字宽 | 较同等黑体压窄 20% |
| 格式 | OTF / TTF / WOFF2 |
| 授权 | SIL Open Font License 1.1（保留字体名） |
| 最新版 | v2.0.1（2024-02-07） |

## 它是谁做的

B 站 UP 主 **oooooohmygosh** 主导设计，联合字体事务所 **atelierAnchor 锚坞**共同开发，2022 年 11 月发布。

- 设计：oooooohmygosh、陈渚（Nagisa Chen）、佳宁（Janine Sui）、史贺达（Heda Shi）、李健
- 中文设计顾问：陶帝
- 字体工程：曾祥东

官方自己的描述是「在人文观感和几何特征中寻找视觉平衡的现代窄斜体」。落到字形上有三个动作：

1. **整体倾斜 6°**：不是真正的斜体（italic），而是把正体统一斜置（oblique），所以整套字的倾角完全一致，比思源黑体的 Italic 更硬、更齐。
2. **字宽压窄 20%**：同样的字号，它比普通黑体紧凑得多，一屏能塞更多字，视觉节奏更紧。
3. **手绘美术字细节**：弯钩、顿笔、圆角收梢，笔画末梢带一点手写的「活气」——这是它和其他几何黑体拉开差距的地方。

代价写在 README 里：**部分笔画和结构不严格遵循中国大陆规范汉字写法**。因为它是美术字，不是印刷正文字。

## 字符集

| 类别 | 数量 | 说明 |
| --- | --- | --- |
| 汉字 | **8,335** | GB2312 全部 6,763 字 + 《通用规范汉字表》全部 8,105 字 + 额外补充 |
| 拉丁字母 | 415 | 除基础拉丁外，覆盖欧洲、美洲、南亚各种语言所需字符，另含变体与本地化字形，可支持 100+ 种语言 |
| 西里尔字母 | 80 | v1.1.0 加入 |
| 希腊字母 | 71 | v1.1.0 加入 |
| 日文假名 | 174 | 平假名 + 片假名 |
| 数字 | — | 阿拉伯数字、大小写罗马数字，以及 `㈠`、`②`、`⑶`、`⒋` 四种样式序数字 |
| 标点符号 | 200+ | 含竖排标点 |

「8,335」这个数字要看清：**它不含 GB18030-2022 的三级生僻字**。人名地名里那些罕见字（比如 `𠖜`、`龘`）会掉回系统字体，一行标题里突然出现另一种字形风格，很难看。想补生僻字可以看[小米 MiSans](/posts/2026-12-16-misans-xiaomi-font/)——它的 L3 子字体补了 6 万个生僻字，但两者风格差异太大，混排会很违和，只能当兜底。

## OpenType 特性

这块做得比很多商业字体细：

| 特性 | 作用 |
| --- | --- |
| `calt`（默认开） | 上下文替换：`1+2`、`9:41`、`fi`、`tj` 等连字 |
| `ccmp`（默认开） | 字符拼合：破折号 `⸺` |
| `locl`（默认开） | 地区变体：罗马尼亚语 `Ş` → `Ș`、荷兰语 `íj` → `íȷ́` |
| `ss01` | 变体造型：`J`、`K`、`Q`、`a`、`f`、`l`、`r`、`&`、`№` |
| `ss02` | 变体造型：`f` |
| `ordn` | 序数词形式：`1ª`、`2º` |
| `frac` | 分数：`½`、`¼`、`¾` |
| `sups` | 上标：`¹`、`²`、`³` |
| `pnum` / `tnum` | 比例数字（默认）/ 等宽数字 |
| `fwid` / `case` | 全宽数字符号 / 与大写字母匹配的数字 |
| `vert` / `vrt2` | 竖排标点 |

做视频字幕（`9:41` 会替换成设计过的形态）、价格标签（`½` 分数）、竖排标题时，这些特性是直接能用的。

## 授权：OFL 1.1，比 MiSans 宽松

| 能不能 | 说明 |
| --- | --- |
| 免费商用 | 无需付费、无需申请、不限曝光量和印刷量 |
| 改字形、做衍生字体 | 允许——这是 OFL 和 MiSans 最大的区别 |
| **但衍生版必须改名** | 有 **Reserved Font Name**：`Smiley` 和 `得意黑`，改完不能再用这两个名字 |
| 随产品分发 | 可以打包进 App、游戏、设计稿 |
| 嵌入 | 可嵌入 PDF、App、游戏 |
| 单独售卖字体文件 | 不行 |
| 保留声明 | 附上版权与许可文本（LICENSE 文件）即可 |

对比 [MiSans](/posts/2026-12-16-misans-xiaomi-font/)：MiSans 是「免费商用但不得改编字形」，得意黑是「可以改编但改完必须换名」。

所以如果你嫌它没有粗体，**自己做一个加粗版是合法的**——只要不叫「得意黑」就行。这是开源字体的实际价值，也是它比多数「免费商用但禁止修改」的国产字体更有用的地方。

## 安装

```bash
# macOS（Homebrew）
brew install font-smiley-sans

# Arch Linux（AUR）
yay -S ttf-smiley-sans-bin   # 二进制发行版
yay -S ttf-smiley-sans       # 源码编译
yay -S ttf-smiley-sans-git   # 开发版
```

Windows / 其他系统去 [Releases](https://github.com/atelier-anchor/smiley-sans/releases) 下 `smiley-sans-v2.0.1.zip`（5.5 MB），解压后双击 `.otf` 或 `.ttf` 安装。

## 实测体积

我下了 v2.0.1 的包，四个文件的实际大小：

| 文件 | 体积 | 用途 |
| --- | --- | --- |
| `SmileySans-Oblique.ttf` | 2.5 MB | 桌面安装（Windows 友好） |
| `SmileySans-Oblique.otf` | 1.9 MB | 桌面安装（Adobe 系友好） |
| `SmileySans-Oblique.ttf.woff2` | **1.1 MB** | 网页 |
| `SmileySans-Oblique.otf.woff2` | 1.3 MB | 网页 |

1.1 MB 是个尴尬的数字：比图片小、比 JS 大，整包引会让首屏加载明显变慢。中文站该分包就分包。

## 网页用法一：自托管整包

适合内网系统、活动落地页、只在一个页面用标题的场景：

```css
@font-face {
  font-family: "Smiley Sans";
  src: url("/fonts/SmileySans-Oblique.ttf.woff2") format("woff2");
  font-style: normal;   /* 关键：字体本身已倾斜，不要再让浏览器合成一次 */
  font-weight: 400;
  font-display: swap;
}

.hero-title {
  font-family: "Smiley Sans", sans-serif;
  font-size: 64px;
  letter-spacing: 0.02em;
}
```

`font-style: normal` 这一行别省。字体文件名叫 Oblique、内部家族名是 `Smiley Sans Oblique`，如果你 CSS 里再写 `font-style: italic`，一旦字形没加载成功，fallback 字体（比如苹方）会被浏览器强行斜切一遍，混排效果直接崩。

## 网页用法二：分包 CDN（推荐）

官方没做网页分包，但[中文网字计划](https://chinese-font.netlify.app/)做了：

- npm 包：`@chinese-fonts/dyh@3.0.0`
- 结构：**59 个 woff2 分片**（合计 1.6 MB）+ 72 KB 的 `result.css`，每条 `@font-face` 都带 `unicode-range`，浏览器只下载页面真正用到的分片
- 用 `cn-font-split@7.6.6` 生成，`font-family` 声明为 `"Smiley Sans Oblique"`

国内可访问的 CDN（我实测返回 200）：

```html
<link rel="stylesheet"
      href="https://registry.npmmirror.com/@chinese-fonts/dyh/latest/files/dist/SmileySans-Oblique/result.css" />
<style>
  .title { font-family: "Smiley Sans Oblique", sans-serif; }
</style>
```

注意 `font-family` 名字是 `"Smiley Sans Oblique"`，不是 `"Smiley Sans"`——写错就静默失效，浏览器不会报错。

另一个选择是 `@fontsource/smiley-sans@5.2.2`（2026-12 更新，走 npm 自托管），但它只是把整包 1.1 MB 包了一层，**没有 unicode-range 分包**，中文页面上意义不大。

## 网页用法三：子集化

只用一个标题页的话，把用到的字挑出来最省：

```bash
pip install fonttools brotli

pyftsubset SmileySans-Oblique.ttf \
  --text="$(cat chars.txt)" \
  --flavor=woff2 \
  --layout-features='*' \
  --output-file=SmileySans-subset.woff2
```

`--layout-features='*'` 要带上，否则 `calt`、`ss01` 这些特性会被砍掉，那些设计过的数字和连字就失效了。

## 六个真坑

**坑一：只有一个字重，没有粗体。**
需要强调时加字号、换颜色、加描边，别用 `font-weight: bold` 让浏览器合成假粗体——在 64px 的标题上，合成粗体笔画会糊成一团，一眼假。

**坑二：字体名里带 Oblique。**
家族名是 `Smiley Sans Oblique`，CSS 里 `font-style` 建议写 `normal`，别写 `italic`。引用社区分包版时 `font-family` 也要带 `Oblique`。

**坑三：不覆盖生僻字。**
只到 GB2312 + 通用规范汉字表。写人名（比如带 `𠖜`）、古籍、地名时会掉字形，混排破功。

**坑四：美术字不严格规范。**
README 自己写明「部分笔画和结构并未严格遵循中国大陆规范汉字写法」。公文、教材、儿童读物、需要字形准确性的场景别用。

**坑五：整包 1.1 MB。**
中文站直接引会拖慢首屏，用分包或子集化。

**坑六：官方明确不推荐三个场景。**
正文排版、编程代码、手机界面。6° 倾斜 + 窄体 = 长文阅读很累，代码里的括号引号也会失真。

## 和 MiSans、思源黑体怎么选

| 维度 | 得意黑 | MiSans | 思源黑体 |
| --- | --- | --- | --- |
| 定位 | 展示 / 标题 | UI / 正文 | 通用开源 |
| 字重 | 1（仅 Regular） | 10，全部可变 | 7，官方有 VF |
| 汉字 | 8,335 | 29,608（+ L3 补 6 万） | 约 4 万 |
| 风格 | 6° 斜切、压窄、手绘感，个性极强 | 中性、现代 UI | 中性、传统黑体 |
| 授权 | OFL（可改，须改名） | 免费商用（不得改编字形） | OFL（可改） |
| 网页分包 | 社区 59 片 | 社区 188 片 | 生态完善 |
| 中英混排 | 有个性，但英文也一起斜 | 专门调过，最干净 | 英文偏「思源味」 |
| 一句话 | 标题要有态度，用它 | 产品界面整套用它 | 要改字形或最保险，用它 |

## 选型决策

| 你的场景 | 选它？ |
| --- | --- |
| 视频封面、小红书标题、B 站字幕花字 | ✅ 主场，这是它的设计初衷 |
| 电商大促 Banner、潮流海报 | ✅ 窄体一屏塞得下更多文案 |
| 游戏 UI 标题、综艺花字 | ✅ 合适 |
| 书报、杂志标题 | ✅ 合适（正文换别的） |
| App / 网站正文 | ❌ 倾斜 + 窄体，长文读起来累 |
| 代码字体 | ❌ 官方明确不推荐 |
| 公文、教材、儿童读物 | ❌ 笔画不严格规范 |
| 需要多字重体系的设计系统 | ❌ 只有 1 个字重 |

## 链接速查

| 用途 | 地址 |
| --- | --- |
| GitHub 仓库 | https://github.com/atelier-anchor/smiley-sans |
| 下载（v2.0.1 zip） | https://github.com/atelier-anchor/smiley-sans/releases |
| 官网 / 样张 | https://atelier-anchor.com/typefaces/smiley-sans/ |
| 许可协议 OFL 1.1 | https://scripts.sil.org/OFL |
| 社区分包版（npm） | https://www.npmjs.com/package/@chinese-fonts/dyh |
| 国内 CDN（实测可用） | https://registry.npmmirror.com/@chinese-fonts/dyh/latest/files/dist/SmileySans-Oblique/result.css |
| 中文字体分包工具 | https://chinese-font.netlify.app/ |

它已经两年多没更新了（v2.0.1 是最后一版），但字体本来就是做完就定型的产物——不更新不代表不能用，OFL 也保证了它会一直能免费用下去。