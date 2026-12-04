---
title: 视频没有字幕怎么提取文字：yt-dlp + whisper.cpp 本地 ASR 全链路
published: 2026-12-04T22:00:00+08:00
description: 一个禁用了字幕的 10 分钟中文视频，只下 19MB 音频轨、用 whisper.cpp 在 M1 上 125 秒转出带时间轴的 SRT。附实测准确度画像、whisper 的中文短板，以及 SenseVoice / WhisperKit 的体积与速度横向对比。
tags:
  - yt-dlp
  - whisper
  - 语音识别
series: 工具相关
---

想给一个 10 分钟的中文技术视频做文字稿。第一反应是抓字幕——结果 yt-dlp 直接报 `Transcripts disabled`。于是走了第二条路：**只下载音频轨道，本地跑 ASR**。

整个过程没有上传任何音频，磁盘峰值多占 19MB（临时音频），最终产物是一份 323 句、带时间轴的 SRT。

这篇把两条路线都拆开：什么时候能直接拿字幕、拿不到时本地 ASR 怎么搭、以及实测出来的准确度到底能用在哪。

## 一、先判断：这个视频能不能直接拿字幕

字幕能不能下，**不取决于工具，取决于视频本身**。四条路只有前两条通：

| 情况 | 能否直接下 | 判断方法 |
|---|---|---|
| 上传者手动上传了字幕 | 能 | `yt-dlp --list-subs` 能看到语言列表 |
| YouTube 自动语音识别生成 | 大部分能 | 列表里有带 `(auto-generated)` 的条目 |
| 上传者关闭了字幕权限 | 不能 | 报 `Transcripts disabled` |
| 无音轨 / 纯音乐 / 需登录 / 地区限制 | 不能 | 列表为空或请求被拒 |

判断只需一条命令：

```bash
yt-dlp --list-subs "https://www.youtube.com/watch?v=xxxxx"
```

输出为空，或者报 `Transcripts disabled`，就没有字幕可抓，**只能走 ASR**。

顺带说个坑：很多「字幕下载插件」在网页版会提示 `Transcript is not available for this video`，看着像插件坏了，其实是视频真的没有字幕。插件和 API 拿的是同一份数据，换工具没用。

## 二、本地 ASR 的三步链路

### Step 1：只下音频，不下视频

这一步是整条链路最省事也最省空间的地方。视频几百 MB，音频轨只有 19MB。

```bash
# 只取最佳音频流，不合并视频
yt-dlp -f bestaudio -o "/tmp/yt/%(id)s.%(ext)s" "https://www.youtube.com/watch?v=xxxxx"
```

`-f bestaudio` 是关键，它会跳过视频流。如果直接 `yt-dlp URL`，默认会下载合并后的 mp4，白白多占几百 MB 磁盘和带宽。

### Step 2：规整成 whisper 要的格式

whisper.cpp 对输入有硬要求：**16kHz、单声道、16-bit PCM WAV**。原始音频通常是 44.1kHz 立体声 m4a/webm，必须先转换：

```bash
ffmpeg -i input.m4a -ar 16000 -ac 1 -c:a pcm_s16le output.wav
```

| 参数 | 作用 |
|---|---|
| `-ar 16000` | 采样率降到 16k，whisper 训练就是 16k |
| `-ac 1` | 混成单声道 |
| `-c:a pcm_s16le` | 无压缩 PCM，避免解码差异 |

跳过这一步直接喂原始文件，会报采样率不匹配或识别质量下降。

### Step 3：whisper.cpp 推理

```bash
brew install whisper-cpp

# 模型只需下一次（1.5GB，缓存在 ~/.cache/whisper.cpp/）
whisper-cli -m ~/.cache/whisper.cpp/ggml-large-v3-turbo.bin \
  -f /tmp/yt/audio.wav \
  -l zh \
  -t 8 \
  -osrt \
  -of /tmp/yt/output
```

| 参数 | 含义 |
|---|---|
| `-m` | ggml 格式模型路径 |
| `-f` | 输入音频（16k WAV） |
| `-l zh` | 指定中文，别让它自动检测（检测错了整段崩） |
| `-t 8` | 线程数，M1 上 8 线程差不多打满 |
| `-osrt` | 同时输出 SRT 字幕 |
| `-of` | 输出文件名前缀 |

跑完得到 `.srt` + `.txt`。**10 分钟音频耗时 2 分 05 秒**（M1 / 8GB），约 4.9 倍实时。

## 三、实测结果：结构很干净，错在术语

转出来 323 句，我写脚本做了一次客观体检：

| 指标 | 实测 | 说明 |
|---|---|---|
| 时间覆盖 | 0 → 604.1s（视频 607s） | 尾段静音，无漏段 |
| >3s 静音空档 | 0 处 | 无吞句 |
| 整句连续重复 | 0 处 | 无循环幻觉 |
| 单字三连重复 | 0 处 | 无 |
| 平均语速 | 4.51 字/秒 | 落在正常口播区间 |
| 标点符号 | 0 个 | 需完全后处理 |

whisper 长音频最典型的毛病——无限重复、静音段编词——这次一次都没触发。

但错误集中在另一类：

| ASR 输出 | 实际内容 | 类型 |
|---|---|---|
| HB2 / H12 | HY2 | 英文缩写 |
| Quick | QUIC | 协议名 |
| 火系一 / 火系翼 | 火蜥蜴 | 同音 |
| 三叉UI | 3X-UI | 中英混排 |
| 端口条约 | 端口跳跃 | 同音 |
| IPTBOSS | iptables | 英文 |
| 视频眼界 | 视频链接 | 同音 |
| 无限知识 | 无限芝士 | 品牌名 |

普通中文几乎全对，数字全对（443、2083、1000兆、2万到3万）。**错的全是「中文语音模型不认识英文缩写」**——这是结构性问题，不是模型不够大。

## 四、技术拆解：whisper.cpp 快在哪

**1. ggml 量化**
原始 PyTorch 权重是 fp32，转成 ggml 后做量化（turbo 常见 Q5_0），体积压到 1/2 到 1/4，同时用 ARM NEON 指令直接跑矩阵乘。

**2. Metal / Core ML 加速**
macOS 上可以把 encoder 编成 Core ML 模型跑在 GPU/ANE 上。代价是首次要编译几分钟、临时磁盘占用大。

**3. large-v3-turbo 本身是减配版**
这是容易被忽略的一点：turbo 不是「large-v3 的加速版」，而是**砍掉模型的版本**——decoder 层数从 32 层削到 4 层，参数量 1.55B → 0.81B。

换来的是约 5 倍速度，代价是精度下降（英文 WER 4.3% → 4.8%）。中文只会更差，因为中文本来就不是 whisper 的强项。

**4. 时间戳粒度**
whisper 输出的是 **segment 级**时间戳（30 秒窗口内切出的句子），不是词级。SRT 里每句一个起止范围，做卡拉 OK 字幕不够用。要词级得另外开 token timestamp 或换引擎。

## 五、横向对比：还有更省的方案

如果目标只是「省磁盘 + 中文准」，whisper 不是最优解。三条路线的硬指标：

| 方案 | 模型体积 | 峰值内存 | 中文精度（AISHELL-1 CER） | 10 分钟音频耗时 |
|---|---|---|---|---|
| **whisper.cpp** large-v3-turbo | 1.5 GB | 1.9 GB | 5.14%（v3 基准，turbo 更差） | 125 秒 |
| **WhisperKit** turbo | 626 MB | **0.5 GB** | 同 whisper | 约 55 秒（M4） |
| **SenseVoice-Small** int8 | **229 MB** | 约 0.6 GB | **2.96%** | **约 10 秒** |

几个容易被评测误导的点：

- **faster-whisper 在 Apple Silicon 上没有优势**。它依赖的 CTranslate2 只支持 CPU / CUDA，没有 Metal 后端，据公开评测在 Mac 上反而比 whisper.cpp 慢。
- **mlx-whisper 吃内存**。公开实测 turbo 峰值 4.6GB，8GB 机器上和系统抢内存。
- **WhisperKit 内存最低**。0.5GB，因为 Core ML 把权重放进 ANE，不占主存。
- **SenseVoice 是另一条路线**：非自回归架构，一遍出整句，比 whisper 的自回归解码快一个数量级。234M 参数、自带标点和数字规范化（ITN）。

公开 benchmark 上 whisper 的中文已经被拉开距离：

| 模型 | 参数 | AISHELL-1 | WenetSpeech Meeting |
|---|---|---|---|
| Whisper large-v3 | 1.55B | 5.14% | 18.87% |
| SenseVoice-Small | 0.23B | 2.96% | — |
| Paraformer-Large | 0.22B | 1.68% | 6.97% |
| Qwen3-ASR-1.7B | 1.7B | 1.48% | 5.88% |
| FireRedASR2-LLM | — | 0.64% | 4.32% |

CER 是字错率，5% 意味着每 20 个字错 1 个。而且 whisper 从朗读场景（5.14%）到嘈杂会议（18.87%）会崩到近 4 倍——**它对噪声的鲁棒性远不如国产模型**。

## 六、什么时候用哪个

| 场景 | 推荐 | 理由 |
|---|---|---|
| 英文内容、要成熟生态 | whisper.cpp | 英文稳健，工具链最全 |
| 8GB 内存、要开别的 App | WhisperKit | 峰值 0.5GB，ANE 加速 |
| 中文为主、要省磁盘 | SenseVoice int8 | 229MB，自带标点，快 12 倍 |
| 要词级时间戳做卡拉 OK | WhisperKit `--word-timestamps` | whisper.cpp 没有字级 |
| 粤语/日语/韩语混排 | SenseVoice | 语种原生支持 |
| 完全不想碰命令行 | SmartSub / Buzz | GUI 里选引擎即可 |

## 七、踩坑清单

**1. 不要下载整个视频**
`-f bestaudio` 省几百 MB。只是转文字，视频流是纯浪费。

**2. 一定要 `-l zh`**
不指定语言时 whisper 会自动检测，中文视频经常被判成日语或粤语，整段输出就废了。

**3. 标点要单独处理**
whisper 输出零标点。最简单的办法是把全文丢给 LLM 加标点，或者直接换 SenseVoice 这类自带标点的引擎。

**4. 术语错误换大模型解决不了**
`HB2 → HY2` 这种错，模型再大也会犯，因为它的发音词典里没有这个词。真正有效的是**术语表**——whisper.cpp 支持初始 prompt：

```bash
whisper-cli -m model.bin -f audio.wav -l zh -osrt \
  --prompt "以下内容涉及：HY2、QUIC、TUIC、火蜥蜴、3X-UI、iptables、端口跳跃"
```

零成本、零磁盘，能压掉大半专名错误。这个比换引擎收益更快。

**5. 临时文件记得清**
19MB 音频 + 16k 转换中间文件，跑完就删。模型文件（1.5GB）留着复用就行，不要每次都重新下。

**6. ASR 稿必须人工过一遍**
不是「校对错别字」那种过，是**核对专有名词**。错得最像真的地方就在这里——`HB2` 是个真实存在的协议名，你会直接信它。

## 八、小结

- 字幕能不能下，先看视频本身，别急着换工具
- 拿不到就只下音频：`-f bestaudio` + `ffmpeg 16k mono`
- whisper.cpp 结构可靠（无漏段、无幻觉循环），短板在中文术语和标点
- 中文场景里，SenseVoice 用 1/6 的体积做到接近一倍的精度优势，值得并存而不是替换
- 最后一道防线永远是人工核对专名，任何模型都替不了