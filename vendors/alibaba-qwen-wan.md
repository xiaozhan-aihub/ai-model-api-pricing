# 阿里巴巴 通义 API 价格与调用：通义千问 Qwen、Qwen Image、通义万相 Wan 视频、快乐马视频

> Alibaba (Qwen, Wan) API pricing on XiaoZhan AIhub: 14 models (Qwen, Qwen Image, Wan video and HappyHorse video). Updated 2026-12-26.

[小战AIhub](https://model.dflop.top) 上可调用的 阿里巴巴 通义 模型共 14 个（对话大模型 3 个，图像生成 2 个，视频生成 6 个），一把 `sk-gpushare-` 密钥全都能调：对话模型用 OpenAI SDK 改个 `base_url` 即可，生图走 OpenAI Images 接口，视频是提交任务再轮询结果。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-26 · [全部厂商](../README.md) · [大模型 API 价格对比](../pricing/llm-api.md) · [AI 生图 API 价格对比](../pricing/image-generation-api.md) · [AI 视频生成 API 价格对比](../pricing/video-generation-api.md) · [官网厂商页](https://model.dflop.top/vendors/alibaba)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [Qwen3.8-Max](#qwen3.8-max) | `qwen3.8-max` | 对话大模型 | 输入 ¥8.4 / 输出 ¥25.2 每百万 token | 1M | 7 折 |
| [Qwen3.8-Omni-Flash](#qwen3.8-omni-flash) | `qwen3.8-omni-flash` | 对话大模型 | 输入 ¥0.8 / 输出 ¥2.7 每百万 token | 1M | — |
| [Qwen4-Max](#qwen4-max) | `qwen4-max` | 对话大模型 | 输入 ¥10 / 输出 ¥30 每百万 token | 1M | — |
| [Qwen Image 3.0](#qwen-image-3.0) | `qwen-image-3.0` | 图像生成 | ¥0.18 / 张 | — | — |
| [Qwen Image 3.0 Pro](#qwen-image-3.0-pro) | `qwen-image-3.0-pro` | 图像生成 | ¥0.25 / 张 | — | — |
| [HappyWan 视频生成](#happywan) | `happywan` | 视频生成 | ¥1.02 / 秒 | — | 8.5 折 |
| [HappyWan 视频生成 Lite](#happywan-lite) | `happywan-lite` | 视频生成 | ¥0.96 / 秒 | — | 8 折 |
| [HappyWan 视频生成 Prime](#happywan-prime) | `happywan-prime` | 视频生成 | ¥1.53 / 秒 | — | 8.5 折 |
| [HappyWan 视频生成 Prime Lite](#happywan-prime-lite) | `happywan-prime-lite` | 视频生成 | ¥1.44 / 秒 | — | 8 折 |
| [万相 3.0 视频生成](#wan3.0-video) | `wan3.0-video` | 视频生成 | ¥1.08 / 秒 | — | 9 折 |
| [万相 3.0 视频生成 Prime](#wan3.0-video-prime) | `wan3.0-video-prime` | 视频生成 | ¥1.62 / 秒 | — | 9 折 |
| [Qwen3.7 Text Embedding](#qwen3.7-text-embedding) | `qwen3.7-text-embedding` | embedding | 价格见模型页 | — | — |
| [Qwen3.7 Text Embedding Flash](#qwen3.7-text-embedding-flash) | `qwen3.7-text-embedding-flash` | embedding | 价格见模型页 | — | — |
| [Qwen3.7 Text Rerank](#qwen3.7-text-rerank) | `qwen3.7-text-rerank` | embedding | 价格见模型页 | — | — |

## 各模型详情

<a id="qwen3.8-max"></a>

### Qwen3.8-Max

调用 ID `qwen3.8-max` · 对话大模型 · 上架 2026-08-02

通义千问 Qwen3.8-Max—— 1M 上下文,默认思考,支持读图与工具调用,按阿里云百炼官方价计费。OpenAI Chat / Responses 双协议。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 504 积分 ≈ ¥8.4 ≈ $1.246 | 720 积分 ≈ ¥12 ≈ $1.78 |
| 输出 · 每百万 token | 1512 积分 ≈ ¥25.2 ≈ $3.739 | 2160 积分 ≈ ¥36 ≈ $5.341 |
| 缓存命中输入 · 每百万 token | 63 积分 ≈ ¥1.05 ≈ $0.1558 | 90 积分 ≈ ¥1.5 ≈ $0.2226 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

现在是限时 7 折。

- 上下文 1M token，最大输出 128K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · OpenAI Responses `POST /v1/responses`
- 模型页：[model.dflop.top/models/qwen3.8-max](https://model.dflop.top/models/qwen3.8-max) · [English](https://model.dflop.top/en/models/qwen3.8-max) · [Markdown](https://model.dflop.top/models/qwen3.8-max.md)

> Alibaba Qwen3.8-Max. 1M context, thinking on by default, image input and tool calling, billed at Alibaba Cloud Model Studio's list price. OpenAI Chat and Responses protocols.

<a id="qwen3.8-omni-flash"></a>

### Qwen3.8-Omni-Flash

调用 ID `qwen3.8-omni-flash` · 对话大模型 · 上架 2026-09-17

通义千问 Qwen3.8-Omni-Flash —— 原生全模态 Flash 档,1M 上下文,可直接输入文本/图像/音频/视频并按统一的一口价计费,带思考链路。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 48 积分 ≈ ¥0.8 ≈ $0.1187 |
| 输出 · 每百万 token | 162 积分 ≈ ¥2.7 ≈ $0.4006 |
| 缓存命中输入 · 每百万 token | 6 积分 ≈ ¥0.1 ≈ $0.01484 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

- 上下文 1M token，最大输出 32K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式、前缀续写
- 接口：OpenAI Chat Completions `POST /v1/chat/completions`
- 模型页：[model.dflop.top/models/qwen3.8-omni-flash](https://model.dflop.top/models/qwen3.8-omni-flash) · [English](https://model.dflop.top/en/models/qwen3.8-omni-flash) · [Markdown](https://model.dflop.top/models/qwen3.8-omni-flash.md)

> Alibaba Qwen3.8-Omni-Flash: the natively omni-modal Flash tier with 1M context. Takes text, images, audio and video directly at one flat price, with a thinking chain.

<a id="qwen4-max"></a>

### Qwen4-Max

调用 ID `qwen4-max` · 对话大模型 · 上架 2026-11-16

通义千问 Qwen4-Max—— 1M 上下文,默认思考,支持读图与工具调用,按阿里云百炼官方价计费。OpenAI Chat / Responses 双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 600 积分 ≈ ¥10 ≈ $1.484 |
| 输出 · 每百万 token | 1800 积分 ≈ ¥30 ≈ $4.451 |
| 缓存命中输入 · 每百万 token | 30 积分 ≈ ¥0.5 ≈ $0.07418 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

- 上下文 1M token，最大输出 128K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · OpenAI Responses `POST /v1/responses`
- 模型页：[model.dflop.top/models/qwen4-max](https://model.dflop.top/models/qwen4-max) · [English](https://model.dflop.top/en/models/qwen4-max) · [Markdown](https://model.dflop.top/models/qwen4-max.md)

> Alibaba Qwen4-Max. 1M context, thinking on by default, image input and tool calling, billed at Alibaba Cloud Model Studio's list price. OpenAI Chat and Responses protocols.

<a id="qwen-image-3.0"></a>

### Qwen Image 3.0

调用 ID `qwen-image-3.0` · 图像生成 · 上架 2026-08-04

阿里通义千问 Qwen Image 3.0 图像生成(同步)。文生图 / 图生图(参考图改图),尺寸 512×512 ~ 2560×2560 任意长宽,单次最多 6 张。1K/2K 同价。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 10.8 积分 ≈ ¥0.18 ≈ $0.02671 |

- 尺寸：尺寸档 1K / 2K，尺寸下限约 512×512
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 50 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/qwen-image-3.0](https://model.dflop.top/models/qwen-image-3.0) · [English](https://model.dflop.top/en/models/qwen-image-3.0) · [Markdown](https://model.dflop.top/models/qwen-image-3.0.md)

> Alibaba Qwen Image 3.0 image generation (synchronous). Text-to-image and image-to-image (reference-image editing), any size from 512×512 to 2560×2560, up to 6 images per request. 1K and 2K cost the same.

<a id="qwen-image-3.0-pro"></a>

### Qwen Image 3.0 Pro

调用 ID `qwen-image-3.0-pro` · 图像生成 · 上架 2026-07-20

阿里通义千问 Qwen Image 3.0 Pro 图像生成(同步),复杂版式与文字渲染更强。文生图 / 图生图,单次最多 6 张。按输出总像素分 1K / 2K 两档计价。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 15 积分 ≈ ¥0.25 ≈ $0.03709 |

- 尺寸：尺寸档 1K / 2K，尺寸下限约 512×512
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 50 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/qwen-image-3.0-pro](https://model.dflop.top/models/qwen-image-3.0-pro) · [English](https://model.dflop.top/en/models/qwen-image-3.0-pro) · [Markdown](https://model.dflop.top/models/qwen-image-3.0-pro.md)

> Alibaba Qwen Image 3.0 Pro image generation (synchronous), stronger at complex layouts and text rendering. Text-to-image and image-to-image, up to 6 images per request, priced in two tiers (1K / 2K) by total output pixels.

<a id="happywan"></a>

### HappyWan 视频生成

调用 ID `happywan` · 视频生成 · 上架 2026-12-07

阿里通义 HappyWan 全能视频生成(异步任务),单次最长 45 秒,480P/720P/1080P,支持 16:9/9:16/1:1/4:3/3:4/21:9/adaptive。文生视频、首帧 / 首尾帧图生视频、多模态参考生视频(最多 70 个参考素材:50 张图、10 段视频、10 段音频),可选是否带声音(同价)。参考视频的秒数与成片同价计费。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 视频 · 每秒 | 61.2 积分 ≈ ¥1.02 ≈ $0.1513 | 72 积分 ≈ ¥1.2 ≈ $0.178 |

现在是限时 8.5 折。

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：480p / 720p（默认） / 1080p
- 时长：2–45 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 自适应
- 参考素材：图片最多 50 张、视频 10 段、音频 10 段
- 可生成带声音的视频（可开关）
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/happywan](https://model.dflop.top/models/happywan) · [English](https://model.dflop.top/en/models/happywan) · [Markdown](https://model.dflop.top/models/happywan.md)

> Alibaba HappyWan all-in-one video generation (asynchronous task). Up to 45 seconds in one pass, 480P / 720P / 1080P, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / adaptive; text-to-video, first-frame and first/last-frame image-to-video, and multimodal reference-to-video (up to 70 references: 50 images, 10 videos, 10 audio clips), with or without sound at the same price. Reference video seconds are billed at the same rate as output seconds.

<a id="happywan-lite"></a>

### HappyWan 视频生成 Lite

调用 ID `happywan-lite` · 视频生成 · 上架 2026-12-07

阿里通义 HappyWan 轻量档,高性价比出片(异步任务)。单次最长 45 秒,720P/1080P,支持 16:9/9:16/1:1/4:3/3:4/21:9/adaptive;文生视频、首帧 / 首尾帧图生视频、多模态参考生视频(最多 70 个参考素材:50 张图、10 段视频、10 段音频),可选是否带声音(同价)。参考视频的秒数与成片同价计费。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 视频 · 每秒 | 57.6 积分 ≈ ¥0.96 ≈ $0.1424 | 72 积分 ≈ ¥1.2 ≈ $0.178 |

现在是限时 8 折。

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：720p（默认） / 1080p
- 时长：2–45 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 自适应
- 参考素材：图片最多 50 张、视频 10 段、音频 10 段
- 可生成带声音的视频（可开关）
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/happywan-lite](https://model.dflop.top/models/happywan-lite) · [English](https://model.dflop.top/en/models/happywan-lite) · [Markdown](https://model.dflop.top/models/happywan-lite.md)

> Alibaba HappyWan lite tier, high-value output (asynchronous task). Up to 45 seconds in one pass, 720P / 1080P, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / adaptive; text-to-video, first-frame and first/last-frame image-to-video, and multimodal reference-to-video (up to 70 references: 50 images, 10 videos, 10 audio clips), with or without sound at the same price. Reference video seconds are billed at the same rate as output seconds.

<a id="happywan-prime"></a>

### HappyWan 视频生成 Prime

调用 ID `happywan-prime` · 视频生成 · 上架 2026-12-07

HappyWan Prime 加速版(异步任务):与标准版同能力,出片明显更快。单次最长 45 秒,480P/720P/1080P,支持 16:9/9:16/1:1/4:3/3:4/21:9/adaptive;文生、首帧 / 首尾帧图生、多模态参考生视频(最多 70 个参考素材),可选是否带声音(同价)。参考视频按输入单价计费(成片单价的 0.6 倍)。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 视频 · 每秒 | 91.8 积分 ≈ ¥1.53 ≈ $0.227 | 108 积分 ≈ ¥1.8 ≈ $0.2671 |

现在是限时 8.5 折。

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：480p / 720p（默认） / 1080p
- 时长：2–45 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 自适应
- 参考素材：图片最多 50 张、视频 10 段、音频 10 段
- 可生成带声音的视频（可开关）
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/happywan-prime](https://model.dflop.top/models/happywan-prime) · [English](https://model.dflop.top/en/models/happywan-prime) · [Markdown](https://model.dflop.top/models/happywan-prime.md)

> Alibaba HappyWan Prime, the faster version of HappyWan (asynchronous task): the same capabilities with noticeably faster output. Up to 45 seconds in one pass, 480P / 720P / 1080P, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / adaptive; text-to-video, first-frame and first/last-frame image-to-video, and multimodal reference-to-video (up to 70 references: 50 images, 10 videos, 10 audio clips), with or without sound at the same price. Reference video seconds are billed at the input rate, 0.6 of the output rate.

<a id="happywan-prime-lite"></a>

### HappyWan 视频生成 Prime Lite

调用 ID `happywan-prime-lite` · 视频生成 · 上架 2026-12-07

HappyWan Prime 轻量档(异步任务):与 Prime 同能力,高性价比出片。单次最长 45 秒,720P/1080P,支持 16:9/9:16/1:1/4:3/3:4/21:9/adaptive;文生、首帧 / 首尾帧图生、多模态参考生视频(最多 70 个参考素材),可选是否带声音(同价)。参考视频按输入单价计费(成片单价的 0.6 倍)。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 视频 · 每秒 | 86.4 积分 ≈ ¥1.44 ≈ $0.2137 | 108 积分 ≈ ¥1.8 ≈ $0.2671 |

现在是限时 8 折。

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：720p（默认） / 1080p
- 时长：2–45 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 自适应
- 参考素材：图片最多 50 张、视频 10 段、音频 10 段
- 可生成带声音的视频（可开关）
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/happywan-prime-lite](https://model.dflop.top/models/happywan-prime-lite) · [English](https://model.dflop.top/en/models/happywan-prime-lite) · [Markdown](https://model.dflop.top/models/happywan-prime-lite.md)

> Alibaba HappyWan Prime lite tier, high-value output (asynchronous task): the same capabilities as Prime. Up to 45 seconds in one pass, 720P / 1080P, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / adaptive; text-to-video, first-frame and first/last-frame image-to-video, and multimodal reference-to-video (up to 70 references), with or without sound at the same price. Reference video seconds are billed at the input rate, 0.6 of the output rate.

<a id="wan3.0-video"></a>

### 万相 3.0 视频生成

调用 ID `wan3.0-video` · 视频生成 · 上架 2026-08-06

通义万相 3.0 视频生成(异步任务),2-30 秒,480P/720P/1080P,30fps,支持 16:9/9:16/1:1/4:3/3:4/adaptive。单卡双态:带首帧参考图时自动转为图生视频(同价)。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 视频 · 每秒 | 64.8 积分 ≈ ¥1.08 ≈ $0.1602 | 72 积分 ≈ ¥1.2 ≈ $0.178 |

现在是限时 9 折。

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：480p / 720p（默认） / 1080p
- 时长：2–30 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 自适应
- 参考素材：图片最多 10 张、视频 5 段、音频 5 段
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/wan3.0-video](https://model.dflop.top/models/wan3.0-video) · [English](https://model.dflop.top/en/models/wan3.0-video) · [Markdown](https://model.dflop.top/models/wan3.0-video.md)

> Alibaba Wan 3.0 video generation (asynchronous task): 2-30 seconds, 480P / 720P / 1080P, 30 fps, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / adaptive. One card, two modes: with a first-frame reference image it becomes image-to-video automatically (same price).

<a id="wan3.0-video-prime"></a>

### 万相 3.0 视频生成 Prime

调用 ID `wan3.0-video-prime` · 视频生成 · 上架 2026-08-20

通义万相 3.0 视频生成 Prime 加速版(异步任务),与标准版同能力但出片显著更快。2-30 秒,480P/720P/1080P,30fps,支持 16:9/9:16/1:1/4:3/3:4/adaptive。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 视频 · 每秒 | 97.2 积分 ≈ ¥1.62 ≈ $0.2404 | 108 积分 ≈ ¥1.8 ≈ $0.2671 |

现在是限时 9 折。

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：480p / 720p（默认） / 1080p
- 时长：2–30 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 自适应
- 参考素材：图片最多 10 张、视频 5 段、音频 5 段
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/wan3.0-video-prime](https://model.dflop.top/models/wan3.0-video-prime) · [English](https://model.dflop.top/en/models/wan3.0-video-prime) · [Markdown](https://model.dflop.top/models/wan3.0-video-prime.md)

> Alibaba Wan 3.0 video generation, Prime accelerated version (asynchronous task): the same capabilities as the standard version with noticeably faster output. 2-30 seconds, 480P / 720P / 1080P, 30 fps, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / adaptive.

<a id="qwen3.7-text-embedding"></a>

### Qwen3.7 Text Embedding

调用 ID `qwen3.7-text-embedding` · 向量嵌入 · 上架 2026-07-14

通义千问的文本向量模型,把文字变成向量,用来做语义搜索、知识库检索、聚类和去重。支持 201 种语言,单条最长约 128K token;向量默认 1024 维,可选 256、512、768、1536、2048、2560 维。走 POST /v1/embeddings,只收输入 token。

计费：价格见模型页。

- 模型页：[model.dflop.top/models/qwen3.7-text-embedding](https://model.dflop.top/models/qwen3.7-text-embedding) · [English](https://model.dflop.top/en/models/qwen3.7-text-embedding) · [Markdown](https://model.dflop.top/models/qwen3.7-text-embedding.md)

> Qwen's text embedding model: turns text into vectors for semantic search, knowledge-base retrieval, clustering and deduplication. 201 languages, about 128K tokens per text; 1024 dimensions by default, or 256, 512, 768, 1536, 2048 or 2560. POST /v1/embeddings, billed by input tokens only.

<a id="qwen3.7-text-embedding-flash"></a>

### Qwen3.7 Text Embedding Flash

调用 ID `qwen3.7-text-embedding-flash` · 向量嵌入 · 上架 2026-09-01

通义千问的轻量文本向量模型,价格是标准版的四分之一,适合大批量、对成本敏感的场景。支持 201 种语言,单条最长约 128K token;向量默认 1024 维,可选 256、512、768 维。走 POST /v1/embeddings,只收输入 token。

计费：价格见模型页。

- 模型页：[model.dflop.top/models/qwen3.7-text-embedding-flash](https://model.dflop.top/models/qwen3.7-text-embedding-flash) · [English](https://model.dflop.top/en/models/qwen3.7-text-embedding-flash) · [Markdown](https://model.dflop.top/models/qwen3.7-text-embedding-flash.md)

> Qwen's light text embedding model at a quarter of the standard price, for large volumes. 201 languages, about 128K tokens per text; 1024 dimensions by default, or 256, 512 or 768. POST /v1/embeddings, billed by input tokens only.

<a id="qwen3.7-text-rerank"></a>

### Qwen3.7 Text Rerank

调用 ID `qwen3.7-text-rerank` · 向量嵌入 · 上架 2026-09-01

通义千问的文本重排模型:给一个问题和一批候选文字,按相关程度逐条打分、重新排序,接在向量检索或关键词检索后面,把真正有用的排到最前。支持 201 种语言,一次最多 500 条候选。走 POST /v1/rerank,只收输入 token。

计费：价格见模型页。

- 模型页：[model.dflop.top/models/qwen3.7-text-rerank](https://model.dflop.top/models/qwen3.7-text-rerank) · [English](https://model.dflop.top/en/models/qwen3.7-text-rerank) · [Markdown](https://model.dflop.top/models/qwen3.7-text-rerank.md)

> Qwen's text reranking model: send a query and candidate texts, get a relevance score for each and a new order. Put it after vector or keyword search to bring the useful results to the top. 201 languages, up to 500 candidates per call. POST /v1/rerank, billed by input tokens only.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

对话（Qwen3.8-Omni-Flash）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"])

resp = client.chat.completions.create(
    model="qwen3.8-omni-flash",
    messages=[{"role": "user", "content": "用三句话介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

生图（Qwen Image 3.0）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"], timeout=300)

result = client.images.generate(
    model="qwen-image-3.0",
    prompt="一只在竹林里喝茶的熊猫，水彩风格",
    size="1024x1024",
)
print(result.data[0].url)  # 临时链接（约 24 小时），请转存
```

视频（万相 3.0 视频生成）：

```python
import os, time, uuid
import requests

BASE = "https://api.dflop.top/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['PLATFORM_API_KEY']}"}

r = requests.post(
    f"{BASE}/videos/generations",
    headers={**HEADERS, "Idempotency-Key": str(uuid.uuid4())},  # 重试用同一把键，不会重复扣费
    json={
        "model": "wan3.0-video",
        "content": [{"type": "text", "text": "海边日落，无人机航拍视角"}],
        "duration": 5,
        "resolution": "720p",
        "ratio": "16:9",
    },
    timeout=60,
)
r.raise_for_status()
task = r.json()

while task["status"] not in ("succeeded", "failed", "expired", "cancelled"):
    time.sleep(10)  # 一般 1–5 分钟
    task = requests.get(f"{BASE}/videos/generations/{task['id']}", headers=HEADERS, timeout=30).json()

print(task.get("video_url") or task.get("error"))  # video_url 7 天有效，请转存
```

## English

14 Alibaba (Qwen, Wan) models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (Qwen, Qwen Image, Wan video and HappyHorse video). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: chat models through the OpenAI SDK at `https://api.dflop.top/v1`; image models through the OpenAI Images API (`/v1/images/generations`); video models as asynchronous tasks (`/v1/videos/generations`).

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
