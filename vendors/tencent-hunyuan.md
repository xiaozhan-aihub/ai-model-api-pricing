# 腾讯混元 API 价格与调用：混元 Hy 对话模型

> Tencent Hunyuan API pricing on XiaoZhan AIhub: 2 models (Hunyuan Hy chat models). Updated 2026-12-29.

[小战AIhub](https://model.dflop.top) 上可调用的 腾讯混元 模型共 2 个（对话大模型 2 个），一把 `sk-gpushare-` 密钥全都能调：对话模型用 OpenAI SDK 改个 `base_url` 即可。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-29 · [全部厂商](../README.md) · [大模型 API 价格对比](../pricing/llm-api.md) · [官网厂商页](https://model.dflop.top/vendors/tencent)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [混元 Hy4](#hy4) | `hy4` | 对话大模型 | 输入 ¥6 / 输出 ¥18 每百万 token | 1M | — |
| [混元 Hy4.1 Flash](#hy4-flash) | `hy4-flash` | 对话大模型 | 输入 ¥0.5 / 输出 ¥2 每百万 token | 1M | — |

## 各模型详情

<a id="hy4"></a>

### 混元 Hy4

调用 ID `hy4` · 对话大模型 · 上架 2026-11-04

腾讯混元 Hy4,1M 上下文 / 64K 最大输出,默认思考,支持图片输入、工具调用与 JSON 输出,按腾讯云官方价计费。OpenAI Chat / Responses / Anthropic Messages 三协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 360 积分 ≈ ¥6 ≈ $0.8902 |
| 输出 · 每百万 token | 1080 积分 ≈ ¥18 ≈ $2.671 |
| 缓存命中输入 · 每百万 token | 18 积分 ≈ ¥0.3 ≈ $0.04451 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · OpenAI Responses `POST /v1/responses` · Anthropic Messages `POST /v1/messages`
- 模型页：[model.dflop.top/models/hy4](https://model.dflop.top/models/hy4) · [English](https://model.dflop.top/en/models/hy4) · [Markdown](https://model.dflop.top/models/hy4.md)

> Tencent Hunyuan Hy4: 1M context, 64K max output, thinking, image input, function calling and JSON output, billed at Tencent Cloud's list price. OpenAI Chat, Responses and Anthropic Messages protocols.

<a id="hy4-flash"></a>

### 混元 Hy4.1 Flash

调用 ID `hy4-flash` · 对话大模型 · 上架 2026-12-24

腾讯混元 Hy4.1 Flash,1M 上下文 / 64K 最大输出,默认思考,支持图片输入、工具调用与 JSON 输出,按腾讯云官方价计费。OpenAI Chat / Responses / Anthropic Messages 三协议。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 30 积分 ≈ ¥0.5 ≈ $0.07418 |
| 输出 · 每百万 token | 120 积分 ≈ ¥2 ≈ $0.2967 |
| 缓存命中输入 · 每百万 token | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

- 上下文 1M token，最大输出 64K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · OpenAI Responses `POST /v1/responses` · Anthropic Messages `POST /v1/messages`
- 模型页：[model.dflop.top/models/hy4-flash](https://model.dflop.top/models/hy4-flash) · [English](https://model.dflop.top/en/models/hy4-flash) · [Markdown](https://model.dflop.top/models/hy4-flash.md)

> Tencent Hunyuan Hy4.1 Flash: 1M context, 64K max output, thinking, image input, function calling and JSON output, billed at Tencent Cloud's list price. OpenAI Chat, Responses and Anthropic Messages protocols.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

对话（混元 Hy4）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"])

resp = client.chat.completions.create(
    model="hy4",
    messages=[{"role": "user", "content": "用三句话介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

## English

2 Tencent Hunyuan models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (Hunyuan Hy chat models). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: chat models through the OpenAI SDK at `https://api.dflop.top/v1`.

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
