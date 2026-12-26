# ERNIE API 价格与调用：ERNIE 对话模型

> ERNIE API pricing on XiaoZhan AIhub: 1 models (ERNIE chat models). Updated 2026-12-26.

[小战AIhub](https://model.dflop.top) 上可调用的 ERNIE 模型共 1 个（对话大模型 1 个），一把 `sk-gpushare-` 密钥全都能调：对话模型用 OpenAI SDK 改个 `base_url` 即可。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-26 · [全部厂商](../README.md) · [大模型 API 价格对比](../pricing/llm-api.md)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [ERNIE 5.5 Flash Preview](#ernie-5.5-flash-preview) | `ernie-5.5-flash-preview` | 对话大模型 | 输入 ¥2 / 输出 ¥8 每百万 token | 1.05M | — |

## 各模型详情

<a id="ernie-5.5-flash-preview"></a>

### ERNIE 5.5 Flash Preview

调用 ID `ernie-5.5-flash-preview` · 对话大模型 · 上架 2026-11-11

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 120 积分 ≈ ¥2 ≈ $0.2967 |
| 输出 · 每百万 token | 480 积分 ≈ ¥8 ≈ $1.187 |
| 缓存命中输入 · 每百万 token | 12 积分 ≈ ¥0.2 ≈ $0.02967 |
| per_web_search | 1.2 积分 ≈ ¥0.02 ≈ $0.002967 |

- 上下文 1.05M token，最大输出 64K token
- 能力：工具调用、思考模式（推理强度 low / medium / high / xhigh）、联网搜索、JSON 模式
- 接口：OpenAI Chat Completions `POST /v1/chat/completions`
- 模型页：[model.dflop.top/models/ernie-5.5-flash-preview](https://model.dflop.top/models/ernie-5.5-flash-preview) · [English](https://model.dflop.top/en/models/ernie-5.5-flash-preview) · [Markdown](https://model.dflop.top/models/ernie-5.5-flash-preview.md)

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

对话（ERNIE 5.5 Flash Preview）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"])

resp = client.chat.completions.create(
    model="ernie-5.5-flash-preview",
    messages=[{"role": "user", "content": "用三句话介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

## English

1 ERNIE models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (ERNIE chat models). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: chat models through the OpenAI SDK at `https://api.dflop.top/v1`.

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
