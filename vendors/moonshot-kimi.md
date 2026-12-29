# 月之暗面 Kimi API 价格与调用：Kimi K2、K3

> Moonshot AI (Kimi) API pricing on XiaoZhan AIhub: 3 models (Kimi K2 and K3). Updated 2026-12-29.

[小战AIhub](https://model.dflop.top) 上可调用的 月之暗面 Kimi 模型共 3 个（对话大模型 3 个），一把 `sk-gpushare-` 密钥全都能调：对话模型用 OpenAI SDK 改个 `base_url` 即可。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-29 · [全部厂商](../README.md) · [大模型 API 价格对比](../pricing/llm-api.md) · [官网厂商页](https://model.dflop.top/vendors/moonshot)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [Kimi K3](#kimi-k3) | `kimi-k3` | 对话大模型 | 输入 ¥15 / 输出 ¥75 每百万 token | 256K | 7.5 折 |
| [Kimi K3.1 Pro](#kimi-k3.1-pro) | `kimi-k3.1-pro` | 对话大模型 | 输入 ¥9.75 / 输出 ¥51 每百万 token | 1.05M | 7.5 折 |
| [Kimi K3.2 Flash](#kimi-k3.2-flash) | `kimi-k3.2-flash` | 对话大模型 | 输入 ¥2 / 输出 ¥8 每百万 token | 1M | — |

## 各模型详情

<a id="kimi-k3"></a>

### Kimi K3

调用 ID `kimi-k3` · 对话大模型 · 上架 2026-07-16

Moonshot Kimi K3,256K 上下文,带 prompt cache。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 900 积分 ≈ ¥15 ≈ $2.226 | 1200 积分 ≈ ¥20 ≈ $2.967 |
| 输出 · 每百万 token | 4500 积分 ≈ ¥75 ≈ $11.13 | 6000 积分 ≈ ¥100 ≈ $14.84 |
| 缓存命中输入 · 每百万 token | 90 积分 ≈ ¥1.5 ≈ $0.2226 | 120 积分 ≈ ¥2 ≈ $0.2967 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

现在是限时 7.5 折。

- 上下文 256K token，最大输出 256K token
- 能力：工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式、开源权重
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · Anthropic Messages `POST /v1/messages`
- 模型页：[model.dflop.top/models/kimi-k3](https://model.dflop.top/models/kimi-k3) · [English](https://model.dflop.top/en/models/kimi-k3) · [Markdown](https://model.dflop.top/models/kimi-k3.md)

> Moonshot Kimi K3. 256K context, with prompt caching.

<a id="kimi-k3.1-pro"></a>

### Kimi K3.1 Pro

调用 ID `kimi-k3.1-pro` · 对话大模型 · 上架 2026-10-24

Moonshot Kimi K3.1 Pro,Kimi 面向长程编程与端到端知识工作的旗舰模型,1M 上下文,支持读图、工具调用、JSON 输出与 prompt cache,推理强度可调。

| 计价项 | 现价（实际扣费） | 原价 |
|---|---|---|
| 输入 · 每百万 token | 585 积分 ≈ ¥9.75 ≈ $1.447 | 780 积分 ≈ ¥13 ≈ $1.929 |
| 输出 · 每百万 token | 3060 积分 ≈ ¥51 ≈ $7.567 | 4080 积分 ≈ ¥68 ≈ $10.09 |
| 缓存命中输入 · 每百万 token | 58.5 积分 ≈ ¥0.975 ≈ $0.1447 | 78 积分 ≈ ¥1.3 ≈ $0.1929 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

现在是限时 7.5 折。

- 上下文 1.05M token，最大输出 128K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式、开源权重
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · OpenAI Responses `POST /v1/responses` · Anthropic Messages `POST /v1/messages`
- 模型页：[model.dflop.top/models/kimi-k3.1-pro](https://model.dflop.top/models/kimi-k3.1-pro) · [English](https://model.dflop.top/en/models/kimi-k3.1-pro) · [Markdown](https://model.dflop.top/models/kimi-k3.1-pro.md)

> Moonshot Kimi K3.1 Pro, Kimi's flagship for long-horizon coding and end-to-end knowledge work. 1M context, image input, tool calling, JSON output and prompt caching, with adjustable reasoning effort.

<a id="kimi-k3.2-flash"></a>

### Kimi K3.2 Flash

调用 ID `kimi-k3.2-flash` · 对话大模型 · 上架 2026-12-22

Moonshot Kimi K3.2 Flash,Kimi 首个 Flash 模型,主打速度与成本,面向日常高频任务,1M 上下文,始终开启思考且推理强度可调,支持读图、工具调用与 prompt cache。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 120 积分 ≈ ¥2 ≈ $0.2967 |
| 输出 · 每百万 token | 480 积分 ≈ ¥8 ≈ $1.187 |
| 缓存命中输入 · 每百万 token | 2.4 积分 ≈ ¥0.04 ≈ $0.005935 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

- 上下文 1M token，最大输出 128K token
- 能力：读图、工具调用、思考模式（推理强度 low / medium / high / xhigh / max）、联网搜索
- 接口：OpenAI Chat Completions `POST /v1/chat/completions` · OpenAI Responses `POST /v1/responses` · Anthropic Messages `POST /v1/messages`
- 模型页：[model.dflop.top/models/kimi-k3.2-flash](https://model.dflop.top/models/kimi-k3.2-flash) · [English](https://model.dflop.top/en/models/kimi-k3.2-flash) · [Markdown](https://model.dflop.top/models/kimi-k3.2-flash.md)

> Moonshot Kimi K3.2 Flash, Kimi's first Flash model, built for speed and cost in everyday work. 1M context, always-on thinking with adjustable reasoning effort, image input, tool calling and prompt caching.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

对话（Kimi K3）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"])

resp = client.chat.completions.create(
    model="kimi-k3",
    messages=[{"role": "user", "content": "用三句话介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

## English

3 Moonshot AI (Kimi) models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (Kimi K2 and K3). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: chat models through the OpenAI SDK at `https://api.dflop.top/v1`.

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
