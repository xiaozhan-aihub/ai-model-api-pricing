# 腾讯混元 API 价格与调用：混元 Hy 对话模型

> Tencent Hunyuan API pricing on XiaoZhan AIhub: 1 models (Hunyuan Hy chat models). Updated 2026-12-10.

[小战AIhub](https://model.dflop.top) 上可调用的 腾讯混元 模型共 1 个（对话大模型 1 个），一把 `sk-gpushare-` 密钥全都能调：对话模型用 OpenAI SDK 改个 `base_url` 即可。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-10 · [全部厂商](../README.md) · [大模型 API 价格对比](../pricing/llm-api.md) · [官网厂商页](https://model.dflop.top/vendors/tencent)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [腾讯混元 Hy3](#hy3) | `hy3` | 对话大模型 | 输入 ¥1.2 / 输出 ¥4 每百万 token | 256K | — |

## 各模型详情

<a id="hy3"></a>

### 腾讯混元 Hy3

调用 ID `hy3` · 对话大模型 · 上架 2026-08-23

腾讯混元 Hy3 —— 295B / 21B 激活的 MoE,256K 上下文,面向推理、代码与 Agent 场景。

| 计价项 | 价格 |
|---|---|
| 输入 · 每百万 token | 72 积分 ≈ ¥1.2 ≈ $0.178 |
| 输出 · 每百万 token | 240 积分 ≈ ¥4 ≈ $0.5935 |
| 缓存命中输入 · 每百万 token | 24 积分 ≈ ¥0.4 ≈ $0.05935 |

- 上下文 256K token，最大输出 32K token
- 能力：工具调用、JSON 模式、开源权重
- 接口：OpenAI Chat Completions `POST /v1/chat/completions`
- 模型页：[model.dflop.top/models/hy3](https://model.dflop.top/models/hy3) · [English](https://model.dflop.top/en/models/hy3) · [Markdown](https://model.dflop.top/models/hy3.md)

> Tencent Hunyuan Hy3: a 295B MoE with 21B active parameters and 256K context, for reasoning, code and agent scenarios.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

对话（腾讯混元 Hy3）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"])

resp = client.chat.completions.create(
    model="hy3",
    messages=[{"role": "user", "content": "用三句话介绍一下你自己"}],
)
print(resp.choices[0].message.content)
```

## English

1 Tencent Hunyuan models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (Hunyuan Hy chat models). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: chat models through the OpenAI SDK at `https://api.dflop.top/v1`.

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
