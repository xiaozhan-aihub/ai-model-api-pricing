# Google API 价格与调用：Gemini 对话、Nano Banana 生图、Veo 视频

> Google API pricing on XiaoZhan AIhub: 29 models (Gemini, Nano Banana image and Veo video). Updated 2026-12-25.

[小战AIhub](https://model.dflop.top) 上可调用的 Google 模型共 29 个（对话大模型 17 个，图像生成 12 个），一把 `sk-gpushare-` 密钥全都能调：对话模型用 OpenAI SDK 改个 `base_url` 即可，生图走 OpenAI Images 接口。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-25 · [全部厂商](../README.md) · [大模型 API 价格对比](../pricing/llm-api.md) · [AI 生图 API 价格对比](../pricing/image-generation-api.md) · [官网厂商页](https://model.dflop.top/vendors/google)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [Gemini 3 Flash Preview-gf](#gemini-3-flash-preview-gf) | `gemini-3-flash-preview-gf` | 对话大模型 | 输入 ¥3.37 / 输出 ¥20.22 每百万 token | 1M | — |
| [Gemini 3.1 Flash-Lite-gf](#gemini-3.1-flash-lite-gf) | `gemini-3.1-flash-lite-gf` | 对话大模型 | 输入 ¥1.685 / 输出 ¥10.11 每百万 token | 1M | — |
| [Gemini 3.1 Pro](#gemini-3.1-pro-low) | `gemini-3.1-pro-low` | 对话大模型 | 输入 ¥6.74 / 输出 ¥40.44 每百万 token | 2M | 5 折 |
| [Gemini 3.1 Pro Preview-gf](#gemini-3.1-pro-preview-gf) | `gemini-3.1-pro-preview-gf` | 对话大模型 | 输入 ¥13.48 / 输出 ¥80.88 每百万 token | 1M | — |
| [Gemini 3.5 Flash-gf](#gemini-3.5-flash-gf) | `gemini-3.5-flash-gf` | 对话大模型 | 输入 ¥10.11 / 输出 ¥60.66 每百万 token | 1M | — |
| [Gemini 3.5 Flash-Lite-gf](#gemini-3.5-flash-lite-gf) | `gemini-3.5-flash-lite-gf` | 对话大模型 | 输入 ¥2.022 / 输出 ¥16.85 每百万 token | 1M | — |
| [Gemini 3.6 Flash-gf](#gemini-3.6-flash-gf) | `gemini-3.6-flash-gf` | 对话大模型 | 输入 ¥5.055 / 输出 ¥25.27 每百万 token | 1M | — |
| [Gemini 3.7 Flash-gf](#gemini-3.7-flash-gf) | `gemini-3.7-flash-gf` | 对话大模型 | 输入 ¥5.055 / 输出 ¥25.27 每百万 token | 1M | — |
| [Gemini 3.8 Flash](#gemini-3.8-flash) | `gemini-3.8-flash` | 对话大模型 | 输入 ¥2.527 / 输出 ¥12.64 每百万 token | 1M | 5 折 |
| [Gemini 3.8 Flash-gf](#gemini-3.8-flash-gf) | `gemini-3.8-flash-gf` | 对话大模型 | 输入 ¥5.055 / 输出 ¥25.27 每百万 token | 1M | — |
| [Gemini 4 Carbon](#gemini-4-carbon) | `gemini-4-carbon` | 对话大模型 | 输入 ¥13.48 / 输出 ¥67.4 每百万 token | 1M | 5 折 |
| [Gemini 4 Carbon-gf](#gemini-4-carbon-gf) | `gemini-4-carbon-gf` | 对话大模型 | 输入 ¥26.96 / 输出 ¥134.8 每百万 token | 1M | — |
| [Gemini 4 Hydrogen](#gemini-4-hydrogen) | `gemini-4-hydrogen` | 对话大模型 | 输入 ¥5.055 / 输出 ¥25.27 每百万 token | 1M | 5 折 |
| [Gemini 4 Hydrogen-gf](#gemini-4-hydrogen-gf) | `gemini-4-hydrogen-gf` | 对话大模型 | 输入 ¥10.11 / 输出 ¥50.55 每百万 token | 1M | — |
| [Gemini 4 Neon](#gemini-4-neon) | `gemini-4-neon` | 对话大模型 | 输入 ¥10.11 / 输出 ¥50.55 每百万 token | 1M | 5 折 |
| [Gemini 4 Neon-gf](#gemini-4-neon-gf) | `gemini-4-neon-gf` | 对话大模型 | 输入 ¥20.22 / 输出 ¥101.1 每百万 token | 1M | — |
| [Gemini Helium](#gemini-helium) | `gemini-helium` | 对话大模型 | 输入 ¥10.11 / 输出 ¥50.55 每百万 token | 1M | — |
| [Gemini 2.5 Flash Image-gf](#gemini-2.5-flash-image-gf) | `gemini-2.5-flash-image-gf` | 图像生成 | 价格见模型页 | — | — |
| [Gemini 3 Pro Image-gf](#gemini-3-pro-image-gf) | `gemini-3-pro-image-gf` | 图像生成 | 价格见模型页 | — | — |
| [Gemini 3.1 Flash Image-gf](#gemini-3.1-flash-image-gf) | `gemini-3.1-flash-image-gf` | 图像生成 | 价格见模型页 | — | — |
| [Gemini 3.1 Flash-Lite Image-gf](#gemini-3.1-flash-lite-image-gf) | `gemini-3.1-flash-lite-image-gf` | 图像生成 | 价格见模型页 | — | — |
| [Gemini Nano Banana 2.1-gf](#gemini-nano-banana-2.1-gf) | `gemini-nano-banana-2.1-gf` | 图像生成 | 价格见模型页 | — | — |
| [Gemini Nano Banana 3-gf](#gemini-nano-banana-3-gf) | `gemini-nano-banana-3-gf` | 图像生成 | 价格见模型页 | — | — |
| [Nano Banana](#nano-banana) | `nano-banana` | 图像生成 | ¥0.3 / 张 | — | — |
| [Nano Banana 2](#nano-banana-2) | `nano-banana-2` | 图像生成 | ¥0.3 / 张 | — | — |
| [Nano Banana 2 Lite](#nano-banana-2-lite) | `nano-banana-2-lite` | 图像生成 | ¥0.3 / 张 | — | — |
| [Nano Banana 2.1](#nano-banana-2.1) | `nano-banana-2.1` | 图像生成 | ¥0.3 / 张 | — | — |
| [Nano Banana 3](#nano-banana-3) | `nano-banana-3` | 图像生成 | ¥0.3 / 张 | — | — |
| [Nano Banana Pro](#nano-banana-pro) | `nano-banana-pro` | 图像生成 | ¥0.3 / 张 | — | — |

## 各模型详情

<a id="gemini-3-flash-preview-gf"></a>

### Gemini 3 Flash Preview-gf

调用 ID `gemini-3-flash-preview-gf` · 对话大模型 · 上架 2025-11-01

Google Gemini 3 Flash Preview(官方线路),1M 上下文,Gemini 3 代高速思考模型,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 202.2 积分 ≈ ¥3.37 ≈ $0.5 |
| 输出 · 每百万 token | 1213.2 积分 ≈ ¥20.22 ≈ $3 |
| 缓存命中输入 · 每百万 token | 20.22 积分 ≈ ¥0.337 ≈ $0.05 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3-flash-preview-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3-flash-preview-gf](https://model.dflop.top/models/gemini-3-flash-preview-gf) · [English](https://model.dflop.top/en/models/gemini-3-flash-preview-gf) · [Markdown](https://model.dflop.top/models/gemini-3-flash-preview-gf.md)

> Google Gemini 3 Flash Preview (official line). 1M context, fast Gemini 3 thinking model with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.1-flash-lite-gf"></a>

### Gemini 3.1 Flash-Lite-gf

调用 ID `gemini-3.1-flash-lite-gf` · 对话大模型 · 上架 2026-02-01

Google Gemini 3.1 Flash-Lite(官方线路),1M 上下文,轻量高速档,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 101.1 积分 ≈ ¥1.685 ≈ $0.25 |
| 输出 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |
| 缓存命中输入 · 每百万 token | 10.11 积分 ≈ ¥0.1685 ≈ $0.025 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.1-flash-lite-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.1-flash-lite-gf](https://model.dflop.top/models/gemini-3.1-flash-lite-gf) · [English](https://model.dflop.top/en/models/gemini-3.1-flash-lite-gf) · [Markdown](https://model.dflop.top/models/gemini-3.1-flash-lite-gf.md)

> Google Gemini 3.1 Flash-Lite (official line). 1M context, lightweight high-speed tier with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.1-pro-low"></a>

### Gemini 3.1 Pro

调用 ID `gemini-3.1-pro-low` · 对话大模型 · 上架 2026-02-01

Google Gemini 3.1 Pro,2M 超长上下文,旗舰推理 + 多模态。以 OpenAI 兼容协议供给。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 404.4 积分 ≈ ¥6.74 ≈ $1 | 808.8 积分 ≈ ¥13.48 ≈ $2 |
| 输出 · 每百万 token | 2426.4 积分 ≈ ¥40.44 ≈ $6 | 4852.8 积分 ≈ ¥80.88 ≈ $12 |
| 缓存命中输入 · 每百万 token | 40.44 积分 ≈ ¥0.674 ≈ $0.1 | 80.88 积分 ≈ ¥1.348 ≈ $0.2 |

现在是限时 5 折。

- 上下文 2M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.1-pro-low:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.1-pro-low](https://model.dflop.top/models/gemini-3.1-pro-low) · [English](https://model.dflop.top/en/models/gemini-3.1-pro-low) · [Markdown](https://model.dflop.top/models/gemini-3.1-pro-low.md)

> Google Gemini 3.1 Pro. 2M context, flagship reasoning and multimodal. Served over the OpenAI-compatible protocol.

<a id="gemini-3.1-pro-preview-gf"></a>

### Gemini 3.1 Pro Preview-gf

调用 ID `gemini-3.1-pro-preview-gf` · 对话大模型 · 上架 2026-02-01

Google Gemini 3.1 Pro Preview(官方线路),1M 上下文,Gemini 3.1 旗舰推理档,支持 Google 搜索、工具调用、读图与结构化输出;输入超过 20 万 token 按长上下文档计费,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 808.8 积分 ≈ ¥13.48 ≈ $2 |
| 输出 · 每百万 token | 4852.8 积分 ≈ ¥80.88 ≈ $12 |
| 缓存命中输入 · 每百万 token | 80.88 积分 ≈ ¥1.348 ≈ $0.2 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.1-pro-preview-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.1-pro-preview-gf](https://model.dflop.top/models/gemini-3.1-pro-preview-gf) · [English](https://model.dflop.top/en/models/gemini-3.1-pro-preview-gf) · [Markdown](https://model.dflop.top/models/gemini-3.1-pro-preview-gf.md)

> Google Gemini 3.1 Pro Preview (official line). 1M context, Gemini 3.1 Pro reasoning tier with Google Search, tool calling, vision and structured output; prompts over 200K tokens use the long-context tier. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.5-flash-gf"></a>

### Gemini 3.5 Flash-gf

调用 ID `gemini-3.5-flash-gf` · 对话大模型 · 上架 2026-05-19

Google Gemini 3.5 Flash(官方线路),1M 上下文,Gemini 3.5 Flash 多模态推理模型,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |
| 输出 · 每百万 token | 3639.6 积分 ≈ ¥60.66 ≈ $9 |
| 缓存命中输入 · 每百万 token | 60.66 积分 ≈ ¥1.011 ≈ $0.15 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.5-flash-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.5-flash-gf](https://model.dflop.top/models/gemini-3.5-flash-gf) · [English](https://model.dflop.top/en/models/gemini-3.5-flash-gf) · [Markdown](https://model.dflop.top/models/gemini-3.5-flash-gf.md)

> Google Gemini 3.5 Flash (official line). 1M context, Gemini 3.5 Flash multimodal reasoning model with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.5-flash-lite-gf"></a>

### Gemini 3.5 Flash-Lite-gf

调用 ID `gemini-3.5-flash-lite-gf` · 对话大模型 · 上架 2026-07-21

Google Gemini 3.5 Flash-Lite(官方线路),1M 上下文,3.5 代高吞吐轻量档,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 121.32 积分 ≈ ¥2.022 ≈ $0.3 |
| 输出 · 每百万 token | 1011 积分 ≈ ¥16.85 ≈ $2.5 |
| 缓存命中输入 · 每百万 token | 12.13 积分 ≈ ¥0.2022 ≈ $0.03 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.5-flash-lite-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.5-flash-lite-gf](https://model.dflop.top/models/gemini-3.5-flash-lite-gf) · [English](https://model.dflop.top/en/models/gemini-3.5-flash-lite-gf) · [Markdown](https://model.dflop.top/models/gemini-3.5-flash-lite-gf.md)

> Google Gemini 3.5 Flash-Lite (official line). 1M context, high-throughput Gemini 3.5 Lite tier with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.6-flash-gf"></a>

### Gemini 3.6 Flash-gf

调用 ID `gemini-3.6-flash-gf` · 对话大模型 · 上架 2026-07-21

Google Gemini 3.6 Flash(官方线路),1M 上下文,Gemini 3.6 Flash 思考模型,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 303.3 积分 ≈ ¥5.055 ≈ $0.75 |
| 输出 · 每百万 token | 1516.5 积分 ≈ ¥25.27 ≈ $3.75 |
| 缓存命中输入 · 每百万 token | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.6-flash-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.6-flash-gf](https://model.dflop.top/models/gemini-3.6-flash-gf) · [English](https://model.dflop.top/en/models/gemini-3.6-flash-gf) · [Markdown](https://model.dflop.top/models/gemini-3.6-flash-gf.md)

> Google Gemini 3.6 Flash (official line). 1M context, Gemini 3.6 Flash thinking model with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.7-flash-gf"></a>

### Gemini 3.7 Flash-gf

调用 ID `gemini-3.7-flash-gf` · 对话大模型 · 上架 2026-08-13

Google Gemini 3.7 Flash(官方线路),1M 上下文,面向编码与智能体多步执行的 Gemini 3.7 Flash,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 303.3 积分 ≈ ¥5.055 ≈ $0.75 |
| 输出 · 每百万 token | 1516.5 积分 ≈ ¥25.27 ≈ $3.75 |
| 缓存命中输入 · 每百万 token | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.7-flash-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.7-flash-gf](https://model.dflop.top/models/gemini-3.7-flash-gf) · [English](https://model.dflop.top/en/models/gemini-3.7-flash-gf) · [Markdown](https://model.dflop.top/models/gemini-3.7-flash-gf.md)

> Google Gemini 3.7 Flash (official line). 1M context, Gemini 3.7 Flash for coding and multi-step agents with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.8-flash"></a>

### Gemini 3.8 Flash

调用 ID `gemini-3.8-flash` · 对话大模型 · 上架 2026-09-02

Google Gemini 3.8 Flash,1M 上下文,当前最强的 Flash 档,面向长程编码与自主智能体,默认带思考。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 151.65 积分 ≈ ¥2.527 ≈ $0.375 | 303.3 积分 ≈ ¥5.055 ≈ $0.75 |
| 输出 · 每百万 token | 758.25 积分 ≈ ¥12.64 ≈ $1.875 | 1516.5 积分 ≈ ¥25.27 ≈ $3.75 |
| 缓存命中输入 · 每百万 token | 15.16 积分 ≈ ¥0.2527 ≈ $0.0375 | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 |

现在是限时 5 折。

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.8-flash:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.8-flash](https://model.dflop.top/models/gemini-3.8-flash) · [English](https://model.dflop.top/en/models/gemini-3.8-flash) · [Markdown](https://model.dflop.top/models/gemini-3.8-flash.md)

> Google Gemini 3.8 Flash. 1M context, the strongest Flash tier to date, for long-horizon coding and autonomous agents, thinking on by default. OpenAI-compatible and native Gemini protocols.

<a id="gemini-3.8-flash-gf"></a>

### Gemini 3.8 Flash-gf

调用 ID `gemini-3.8-flash-gf` · 对话大模型 · 上架 2026-09-02

Google Gemini 3.8 Flash(官方线路),1M 上下文,当前最强的 Flash 档,面向长程编码与自主智能体,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 303.3 积分 ≈ ¥5.055 ≈ $0.75 |
| 输出 · 每百万 token | 1516.5 积分 ≈ ¥25.27 ≈ $3.75 |
| 缓存命中输入 · 每百万 token | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-3.8-flash-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-3.8-flash-gf](https://model.dflop.top/models/gemini-3.8-flash-gf) · [English](https://model.dflop.top/en/models/gemini-3.8-flash-gf) · [Markdown](https://model.dflop.top/models/gemini-3.8-flash-gf.md)

> Google Gemini 3.8 Flash (official line). 1M context, the strongest Flash tier for long-horizon coding and autonomous agents with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-4-carbon"></a>

### Gemini 4 Carbon

调用 ID `gemini-4-carbon` · 对话大模型 · 上架 2026-11-10

Google Gemini 4 Carbon,1M 上下文,Gemini 4 代模型,支持函数调用、图片输入与 responseSchema 结构化输出,思考档位 low / high。OpenAI 兼容 + Gemini 原生双协议;不支持联网搜索。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 808.8 积分 ≈ ¥13.48 ≈ $2 | 1617.6 积分 ≈ ¥26.96 ≈ $4 |
| 输出 · 每百万 token | 4044 积分 ≈ ¥67.4 ≈ $10 | 8088 积分 ≈ ¥134.8 ≈ $20 |
| 缓存命中输入 · 每百万 token | 40.44 积分 ≈ ¥0.674 ≈ $0.1 | 80.88 积分 ≈ ¥1.348 ≈ $0.2 |

现在是限时 5 折。

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-4-carbon:generateContent`
- 模型页：[model.dflop.top/models/gemini-4-carbon](https://model.dflop.top/models/gemini-4-carbon) · [English](https://model.dflop.top/en/models/gemini-4-carbon) · [Markdown](https://model.dflop.top/models/gemini-4-carbon.md)

> Google Gemini 4 Carbon. 1M context, a Gemini 4 model with function calling, image input and responseSchema structured output; thinking levels low and high. OpenAI-compatible and native Gemini protocols; no web search.

<a id="gemini-4-carbon-gf"></a>

### Gemini 4 Carbon-gf

调用 ID `gemini-4-carbon-gf` · 对话大模型 · 上架 2026-11-10

Google Gemini 4 Carbon(官方线路),1M 上下文,Gemini 4 代旗舰推理模型,面向复杂编码、智能体、数学与科学任务,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 1617.6 积分 ≈ ¥26.96 ≈ $4 |
| 输出 · 每百万 token | 8088 积分 ≈ ¥134.8 ≈ $20 |
| 缓存命中输入 · 每百万 token | 80.88 积分 ≈ ¥1.348 ≈ $0.2 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-4-carbon-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-4-carbon-gf](https://model.dflop.top/models/gemini-4-carbon-gf) · [English](https://model.dflop.top/en/models/gemini-4-carbon-gf) · [Markdown](https://model.dflop.top/models/gemini-4-carbon-gf.md)

> Google Gemini 4 Carbon (official line). 1M context, the Gemini 4 flagship reasoning model for complex coding, agents, maths and science with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-4-hydrogen"></a>

### Gemini 4 Hydrogen

调用 ID `gemini-4-hydrogen` · 对话大模型

Google Gemini 4 Hydrogen,1M 上下文,Gemini 4 代里单价最低的一档,支持函数调用、图片输入与 responseSchema 结构化输出,思考档位 low / high。OpenAI 兼容 + Gemini 原生双协议;不支持联网搜索。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 303.3 积分 ≈ ¥5.055 ≈ $0.75 | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |
| 输出 · 每百万 token | 1516.5 积分 ≈ ¥25.27 ≈ $3.75 | 3033 积分 ≈ ¥50.55 ≈ $7.5 |
| 缓存命中输入 · 每百万 token | 15.16 积分 ≈ ¥0.2527 ≈ $0.0375 | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 |

现在是限时 5 折。

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-4-hydrogen:generateContent`
- 模型页：[model.dflop.top/models/gemini-4-hydrogen](https://model.dflop.top/models/gemini-4-hydrogen) · [English](https://model.dflop.top/en/models/gemini-4-hydrogen) · [Markdown](https://model.dflop.top/models/gemini-4-hydrogen.md)

> Google Gemini 4 Hydrogen. 1M context, the lowest-priced Gemini 4 tier, with function calling, image input and responseSchema structured output; thinking levels low and high. OpenAI-compatible and native Gemini protocols; no web search.

<a id="gemini-4-hydrogen-gf"></a>

### Gemini 4 Hydrogen-gf

调用 ID `gemini-4-hydrogen-gf` · 对话大模型

Google Gemini 4 Hydrogen(官方线路),1M 上下文,Gemini 4 代高性价比档,支持联网搜索、工具调用、读图与结构化输出,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |
| 输出 · 每百万 token | 3033 积分 ≈ ¥50.55 ≈ $7.5 |
| 缓存命中输入 · 每百万 token | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-4-hydrogen-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-4-hydrogen-gf](https://model.dflop.top/models/gemini-4-hydrogen-gf) · [English](https://model.dflop.top/en/models/gemini-4-hydrogen-gf) · [Markdown](https://model.dflop.top/models/gemini-4-hydrogen-gf.md)

> Google Gemini 4 Hydrogen (official line). 1M context, the lowest-priced Gemini 4 tier with web search, tool calling, vision and structured output. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-4-neon"></a>

### Gemini 4 Neon

调用 ID `gemini-4-neon` · 对话大模型

Google Gemini 4 Neon,1M 上下文,Gemini 4 代模型,支持函数调用、图片输入与 responseSchema 结构化输出,思考档位 low / high。OpenAI 兼容 + Gemini 原生双协议;不支持联网搜索。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 | 1213.2 积分 ≈ ¥20.22 ≈ $3 |
| 输出 · 每百万 token | 3033 积分 ≈ ¥50.55 ≈ $7.5 | 6066 积分 ≈ ¥101.1 ≈ $15 |
| 缓存命中输入 · 每百万 token | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 | 60.66 积分 ≈ ¥1.011 ≈ $0.15 |

现在是限时 5 折。

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-4-neon:generateContent`
- 模型页：[model.dflop.top/models/gemini-4-neon](https://model.dflop.top/models/gemini-4-neon) · [English](https://model.dflop.top/en/models/gemini-4-neon) · [Markdown](https://model.dflop.top/models/gemini-4-neon.md)

> Google Gemini 4 Neon. 1M context, a Gemini 4 model with function calling, image input and responseSchema structured output; thinking levels low and high. OpenAI-compatible and native Gemini protocols; no web search.

<a id="gemini-4-neon-gf"></a>

### Gemini 4 Neon-gf

调用 ID `gemini-4-neon-gf` · 对话大模型

Google Gemini 4 Neon(官方线路),1M 上下文,Gemini 4 代均衡档,兼顾推理能力与成本,支持工具调用、读图与结构化输出,API 可用 Google 搜索(googleSearch),网页对话暂不联网,按 Google 官方价计费,不参与限时折扣。OpenAI 兼容 + Gemini 原生双协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 1213.2 积分 ≈ ¥20.22 ≈ $3 |
| 输出 · 每百万 token | 6066 积分 ≈ ¥101.1 ≈ $15 |
| 缓存命中输入 · 每百万 token | 60.66 积分 ≈ ¥1.011 ≈ $0.15 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-4-neon-gf:generateContent`
- 模型页：[model.dflop.top/models/gemini-4-neon-gf](https://model.dflop.top/models/gemini-4-neon-gf) · [English](https://model.dflop.top/en/models/gemini-4-neon-gf) · [Markdown](https://model.dflop.top/models/gemini-4-neon-gf.md)

> Google Gemini 4 Neon (official line). 1M context, the balanced Gemini 4 tier, between reasoning strength and cost, with tool calling, vision and structured output; Google Search (googleSearch) through the API, no web search in the web chat. Billed at Google's list price, no promotion. OpenAI-compatible and native Gemini protocols.

<a id="gemini-helium"></a>

### Gemini Helium

调用 ID `gemini-helium` · 对话大模型

Google Gemini Helium,1M 上下文,面向高并发任务、并行子智能体与日常复杂任务的高效模型,支持函数调用、图片输入与 responseSchema 结构化输出。OpenAI 兼容 + Gemini 原生双协议;不支持联网搜索。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |
| 输出 · 每百万 token | 3033 积分 ≈ ¥50.55 ≈ $7.5 |
| 缓存命中输入 · 每百万 token | 30.33 积分 ≈ ¥0.5055 ≈ $0.075 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Gemini generateContent `POST /v1beta/models/gemini-helium:generateContent`
- 模型页：[model.dflop.top/models/gemini-helium](https://model.dflop.top/models/gemini-helium) · [English](https://model.dflop.top/en/models/gemini-helium) · [Markdown](https://model.dflop.top/models/gemini-helium.md)

> Google Gemini Helium. 1M context, an efficient model for high-volume workloads, parallel subagents and complex everyday tasks, with function calling, image input and responseSchema structured output. OpenAI-compatible and native Gemini protocols; no web search.

<a id="gemini-2.5-flash-image-gf"></a>

### Gemini 2.5 Flash Image-gf

调用 ID `gemini-2.5-flash-image-gf` · 图像生成 · 上架 2025-08-26

Google Gemini 2.5 Flash Image(Nano Banana,官方线路),文生图 / 参考图改图。按 Google 官方 token 价计费:输入、文本与思考输出、图片输出分开计(单张约 1290 图片 token),不参与限时折扣。通过 Gemini 原生 generateContent 或 OpenAI 兼容 /v1/chat/completions(图片在 message.images)调用。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 121.32 积分 ≈ ¥2.022 ≈ $0.3 |
| 输出 · 每百万 token | 1011 积分 ≈ ¥16.85 ≈ $2.5 |

- 模型页：[model.dflop.top/models/gemini-2.5-flash-image-gf](https://model.dflop.top/models/gemini-2.5-flash-image-gf) · [English](https://model.dflop.top/en/models/gemini-2.5-flash-image-gf) · [Markdown](https://model.dflop.top/models/gemini-2.5-flash-image-gf.md)

> Google Gemini 2.5 Flash Image (Nano Banana, official line): text-to-image and reference-image editing. Billed at Google's official token prices with no promotion, counting input, text and thinking output, and image output separately (about 1,290 image tokens per image). Call via native Gemini generateContent or OpenAI-compatible /v1/chat/completions (images in message.images).

<a id="gemini-3-pro-image-gf"></a>

### Gemini 3 Pro Image-gf

调用 ID `gemini-3-pro-image-gf` · 图像生成 · 上架 2025-11-20

Google Gemini 3 Pro Image(Nano Banana Pro,官方线路),文生图 / 参考图改图。按 Google 官方 token 价计费:输入、文本与思考输出、图片输出分开计(1K/2K 一张约 1120 图片 token,4K 约 2000),不参与限时折扣。通过 Gemini 原生 generateContent 或 OpenAI 兼容 /v1/chat/completions(图片在 message.images)调用。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 808.8 积分 ≈ ¥13.48 ≈ $2 |
| 输出 · 每百万 token | 4852.8 积分 ≈ ¥80.88 ≈ $12 |

- 模型页：[model.dflop.top/models/gemini-3-pro-image-gf](https://model.dflop.top/models/gemini-3-pro-image-gf) · [English](https://model.dflop.top/en/models/gemini-3-pro-image-gf) · [Markdown](https://model.dflop.top/models/gemini-3-pro-image-gf.md)

> Google Gemini 3 Pro Image (Nano Banana Pro, official line): text-to-image and reference-image editing. Billed at Google's official token prices with no promotion, counting input, text and thinking output, and image output separately (about 1,120 image tokens at 1K/2K and 2,000 at 4K). Call via native Gemini generateContent or OpenAI-compatible /v1/chat/completions (images in message.images).

<a id="gemini-3.1-flash-image-gf"></a>

### Gemini 3.1 Flash Image-gf

调用 ID `gemini-3.1-flash-image-gf` · 图像生成 · 上架 2025-11-01

Google Gemini 3.1 Flash Image(Nano Banana 2,官方线路),文生图 / 参考图改图。按 Google 官方 token 价计费:输入、文本与思考输出、图片输出分开计(1K 约 1120 图片 token,2K 约 1680,4K 约 2520),不参与限时折扣。通过 Gemini 原生 generateContent 或 OpenAI 兼容 /v1/chat/completions(图片在 message.images)调用。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 202.2 积分 ≈ ¥3.37 ≈ $0.5 |
| 输出 · 每百万 token | 1213.2 积分 ≈ ¥20.22 ≈ $3 |

- 模型页：[model.dflop.top/models/gemini-3.1-flash-image-gf](https://model.dflop.top/models/gemini-3.1-flash-image-gf) · [English](https://model.dflop.top/en/models/gemini-3.1-flash-image-gf) · [Markdown](https://model.dflop.top/models/gemini-3.1-flash-image-gf.md)

> Google Gemini 3.1 Flash Image (Nano Banana 2, official line): text-to-image and reference-image editing. Billed at Google's official token prices with no promotion, counting input, text and thinking output, and image output separately (about 1,120 image tokens at 1K, 1,680 at 2K and 2,520 at 4K). Call via native Gemini generateContent or OpenAI-compatible /v1/chat/completions (images in message.images).

<a id="gemini-3.1-flash-lite-image-gf"></a>

### Gemini 3.1 Flash-Lite Image-gf

调用 ID `gemini-3.1-flash-lite-image-gf` · 图像生成

Google Gemini 3.1 Flash-Lite Image(Nano Banana 2 Lite,官方线路),文生图 / 参考图改图。按 Google 官方 token 价计费:输入、文本与思考输出、图片输出分开计(1K 一张约 1120 图片 token),不参与限时折扣。通过 Gemini 原生 generateContent 或 OpenAI 兼容 /v1/chat/completions(图片在 message.images)调用。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 101.1 积分 ≈ ¥1.685 ≈ $0.25 |
| 输出 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |

- 模型页：[model.dflop.top/models/gemini-3.1-flash-lite-image-gf](https://model.dflop.top/models/gemini-3.1-flash-lite-image-gf) · [English](https://model.dflop.top/en/models/gemini-3.1-flash-lite-image-gf) · [Markdown](https://model.dflop.top/models/gemini-3.1-flash-lite-image-gf.md)

> Google Gemini 3.1 Flash-Lite Image (Nano Banana 2 Lite, official line): text-to-image and reference-image editing. Billed at Google's official token prices with no promotion, counting input, text and thinking output, and image output separately (about 1,120 image tokens at 1K). Call via native Gemini generateContent or OpenAI-compatible /v1/chat/completions (images in message.images).

<a id="gemini-nano-banana-2.1-gf"></a>

### Gemini Nano Banana 2.1-gf

调用 ID `gemini-nano-banana-2.1-gf` · 图像生成

Google Gemini Nano Banana 2.1(Nano Banana 2.1,官方线路),文生图 / 参考图改图。按 Google 官方 token 价计费:输入、文本与思考输出、图片输出分开计(1K 约 1120 图片 token,支持 1K / 2K / 4K),不参与限时折扣。通过 Gemini 原生 generateContent 或 OpenAI 兼容 /v1/chat/completions(图片在 message.images)调用。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |
| 输出 · 每百万 token | 3033 积分 ≈ ¥50.55 ≈ $7.5 |

- 模型页：[model.dflop.top/models/gemini-nano-banana-2.1-gf](https://model.dflop.top/models/gemini-nano-banana-2.1-gf) · [English](https://model.dflop.top/en/models/gemini-nano-banana-2.1-gf) · [Markdown](https://model.dflop.top/models/gemini-nano-banana-2.1-gf.md)

> Google Gemini Nano Banana 2.1 (Nano Banana 2.1, official line): text-to-image and reference-image editing. Billed at Google's official token prices with no promotion, counting input, text and thinking output, and image output separately (about 1,120 image tokens at 1K, supporting 1K / 2K / 4K). Call via native Gemini generateContent or OpenAI-compatible /v1/chat/completions (images in message.images).

<a id="gemini-nano-banana-3-gf"></a>

### Gemini Nano Banana 3-gf

调用 ID `gemini-nano-banana-3-gf` · 图像生成

Google Gemini Nano Banana 3(Nano Banana 3,官方线路),文生图 / 参考图改图。按 Google 官方 token 价计费:输入、文本与思考输出、图片输出分开计(1K 约 1120 图片 token,支持 1K / 2K / 4K / 8K),不参与限时折扣。通过 Gemini 原生 generateContent 或 OpenAI 兼容 /v1/chat/completions(图片在 message.images)调用。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 606.6 积分 ≈ ¥10.11 ≈ $1.5 |
| 输出 · 每百万 token | 3033 积分 ≈ ¥50.55 ≈ $7.5 |

- 模型页：[model.dflop.top/models/gemini-nano-banana-3-gf](https://model.dflop.top/models/gemini-nano-banana-3-gf) · [English](https://model.dflop.top/en/models/gemini-nano-banana-3-gf) · [Markdown](https://model.dflop.top/models/gemini-nano-banana-3-gf.md)

> Google Gemini Nano Banana 3 (Nano Banana 3, official line): text-to-image and reference-image editing. Billed at Google's official token prices with no promotion, counting input, text and thinking output, and image output separately (about 1,120 image tokens at 1K, supporting 1K / 2K / 4K / 8K). Call via native Gemini generateContent or OpenAI-compatible /v1/chat/completions (images in message.images).

<a id="nano-banana"></a>

### Nano Banana

调用 ID `nano-banana` · 图像生成 · 上架 2026-06-26

Google Gemini 2.5 Flash Image(Nano Banana)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 18 积分 ≈ ¥0.3 ≈ $0.04451 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 3 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/nano-banana](https://model.dflop.top/models/nano-banana) · [English](https://model.dflop.top/en/models/nano-banana) · [Markdown](https://model.dflop.top/models/nano-banana.md)

> Google Gemini 2.5 Flash Image (Nano Banana).

<a id="nano-banana-2"></a>

### Nano Banana 2

调用 ID `nano-banana-2` · 图像生成 · 上架 2025-11-01

Google Gemini 3.1 Flash Image(Nano Banana 2)。文生图 / 图生图(参考图改图),支持 1K / 2K / 4K,各档同价。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 18 积分 ≈ ¥0.3 ≈ $0.04451 |

- 尺寸：尺寸档 1K / 2K / 4K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 14 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/nano-banana-2](https://model.dflop.top/models/nano-banana-2) · [English](https://model.dflop.top/en/models/nano-banana-2) · [Markdown](https://model.dflop.top/models/nano-banana-2.md)

> Google Gemini 3.1 Flash Image (Nano Banana 2). Text-to-image and image-to-image (reference-image editing) at 1K, 2K or 4K, all at one price.

<a id="nano-banana-2-lite"></a>

### Nano Banana 2 Lite

调用 ID `nano-banana-2-lite` · 图像生成

Google Gemini 3.1 Flash-Lite Image(Nano Banana 2 Lite),Nano Banana 系列里最快的一档。文生图 / 图生图(参考图改图),1K 出图。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 18 积分 ≈ ¥0.3 ≈ $0.04451 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 14 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/nano-banana-2-lite](https://model.dflop.top/models/nano-banana-2-lite) · [English](https://model.dflop.top/en/models/nano-banana-2-lite) · [Markdown](https://model.dflop.top/models/nano-banana-2-lite.md)

> Google Gemini 3.1 Flash-Lite Image (Nano Banana 2 Lite), the fastest Nano Banana. Text-to-image and image-to-image (reference-image editing) at 1K.

<a id="nano-banana-2.1"></a>

### Nano Banana 2.1

调用 ID `nano-banana-2.1` · 图像生成 · 上架 2026-10-06

Google Gemini Nano Banana 2.1(Nano Banana 2 的升级版)。文生图 / 图生图(参考图改图),支持 1K / 2K / 4K,各档同价。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 18 积分 ≈ ¥0.3 ≈ $0.04451 |

- 尺寸：尺寸档 1K / 2K / 4K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 14 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/nano-banana-2.1](https://model.dflop.top/models/nano-banana-2.1) · [English](https://model.dflop.top/en/models/nano-banana-2.1) · [Markdown](https://model.dflop.top/models/nano-banana-2.1.md)

> Google Gemini Nano Banana 2.1, the upgrade of Nano Banana 2. Text-to-image and image-to-image (reference-image editing) at 1K, 2K or 4K, all at one price.

<a id="nano-banana-3"></a>

### Nano Banana 3

调用 ID `nano-banana-3` · 图像生成 · 上架 2026-12-08

Google Gemini Nano Banana 3(2026-12 发布的最新版)。文生图 / 图生图(参考图改图),擅长只改画面里指定的局部、其余保持不变,支持 1K / 2K / 4K。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 18 积分 ≈ ¥0.3 ≈ $0.04451 |

- 尺寸：尺寸档 1K / 2K / 4K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 14 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/nano-banana-3](https://model.dflop.top/models/nano-banana-3) · [English](https://model.dflop.top/en/models/nano-banana-3) · [Markdown](https://model.dflop.top/models/nano-banana-3.md)

> Google Gemini Nano Banana 3, the latest version (December 2026). Text-to-image and image-to-image (reference-image editing); good at changing one part of a picture while leaving the rest untouched. 1K, 2K or 4K.

<a id="nano-banana-pro"></a>

### Nano Banana Pro

调用 ID `nano-banana-pro` · 图像生成 · 上架 2026-06-26

Google Gemini 3 Pro Image(Nano Banana Pro)。文生图 / 图生图(参考图改图),支持 1K / 2K / 4K,各档同价。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 18 积分 ≈ ¥0.3 ≈ $0.04451 |

- 尺寸：尺寸档 1K / 2K / 4K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 14 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/nano-banana-pro](https://model.dflop.top/models/nano-banana-pro) · [English](https://model.dflop.top/en/models/nano-banana-pro) · [Markdown](https://model.dflop.top/models/nano-banana-pro.md)

> Google Gemini 3 Pro Image (Nano Banana Pro). Text-to-image and image-to-image (reference-image editing) at 1K, 2K or 4K, all at one price.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

对话（Gemini 3.8 Flash）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"])

resp = client.chat.completions.create(
    model="gemini-3.8-flash",
    messages=[{"role": "user", "content": "用三句话介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

用 Google Gen AI SDK（Gemini 原生协议）：

```python
import os
from google import genai

client = genai.Client(
    api_key=os.environ["PLATFORM_API_KEY"],
    http_options={"base_url": "https://api.dflop.top", "api_version": "v1beta"},
)
resp = client.models.generate_content(model="gemini-3.8-flash", contents="你好")
print(resp.text)
```

生图（Nano Banana Pro）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"], timeout=300)

result = client.images.generate(
    model="nano-banana-pro",
    prompt="一只在竹林里喝茶的熊猫，水彩风格",
    size="2048x2048",
)
print(result.data[0].url)  # 临时链接（约 24 小时），请转存
```

## English

29 Google models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (Gemini, Nano Banana image and Veo video). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: chat models through the OpenAI SDK at `https://api.dflop.top/v1`; image models through the OpenAI Images API (`/v1/images/generations`).

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
