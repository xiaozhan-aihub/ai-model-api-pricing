# midjourney API 价格与调用：

> midjourney API pricing on XiaoZhan AIhub: 6 models (). Updated 2026-12-28.

[小战AIhub](https://model.dflop.top) 上可调用的 midjourney 模型共 6 个（图像生成 6 个），一把 `sk-gpushare-` 密钥全都能调：生图走 OpenAI Images 接口。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-28 · [全部厂商](../README.md) · [AI 生图 API 价格对比](../pricing/image-generation-api.md)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [Midjourney V7](#midjourney-v7) | `midjourney-v7` | 图像生成 | ¥0.6 / 张 | — | — |
| [Midjourney V8](#midjourney-v8) | `midjourney-v8` | 图像生成 | ¥0.6 / 张 | — | — |
| [Midjourney V8.1](#midjourney-v8.1) | `midjourney-v8.1` | 图像生成 | ¥0.6 / 张 | — | — |
| [Midjourney V8.2](#midjourney-v8.2) | `midjourney-v8.2` | 图像生成 | ¥0.225 / 张 | — | — |
| [Midjourney V9](#midjourney-v9) | `midjourney-v9` | 图像生成 | ¥0.225 / 张 | — | — |
| [Niji 7](#midjourney-niji-7) | `midjourney-niji-7` | 图像生成 | ¥0.6 / 张 | — | — |

## 各模型详情

<a id="midjourney-v7"></a>

### Midjourney V7

调用 ID `midjourney-v7` · 图像生成 · 上架 2025-04-03

Midjourney V7。一次请求固定返回 4 张单图(n 不控制张数),size / aspect_ratio 只取宽高比;支持中文提示词、参考图(垫图或 --sref 风格参考,最多 5 张)和提示词里的 MJ 参数(--s / --c / --no 等,版本由卡决定);对 4 张中任一张可做变体(V1–V4,每次同价)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 36 积分 ≈ ¥0.6 ≈ $0.08902 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 4 张、图生图最多 5 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/midjourney-v7](https://model.dflop.top/models/midjourney-v7) · [English](https://model.dflop.top/en/models/midjourney-v7) · [Markdown](https://model.dflop.top/models/midjourney-v7.md)

> Midjourney V7. Each request returns 4 single images (n does not set the count); size / aspect_ratio only set the aspect ratio. Takes Chinese or English prompts, reference images (image prompts or --sref style reference, up to 5) and Midjourney flags in the prompt (--s / --c / --no and so on; the card sets the version). Any of the 4 images can be varied (V1–V4, same price per run).

<a id="midjourney-v8"></a>

### Midjourney V8

调用 ID `midjourney-v8` · 图像生成 · 上架 2026-03-17

Midjourney V8。一次请求固定返回 4 张单图(n 不控制张数),size / aspect_ratio 只取宽高比;支持中文提示词、参考图(垫图或 --sref 风格参考,最多 5 张)和提示词里的 MJ 参数(--s / --c / --no 等,版本由卡决定);对 4 张中任一张可做变体(V1–V4,每次同价)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 36 积分 ≈ ¥0.6 ≈ $0.08902 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 4 张、图生图最多 5 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/midjourney-v8](https://model.dflop.top/models/midjourney-v8) · [English](https://model.dflop.top/en/models/midjourney-v8) · [Markdown](https://model.dflop.top/models/midjourney-v8.md)

> Midjourney V8. Each request returns 4 single images (n does not set the count); size / aspect_ratio only set the aspect ratio. Takes Chinese or English prompts, reference images (image prompts or --sref style reference, up to 5) and Midjourney flags in the prompt (--s / --c / --no and so on; the card sets the version). Any of the 4 images can be varied (V1–V4, same price per run).

<a id="midjourney-v8.1"></a>

### Midjourney V8.1

调用 ID `midjourney-v8.1` · 图像生成 · 上架 2026-04-14

Midjourney V8.1。一次请求固定返回 4 张单图(n 不控制张数),size / aspect_ratio 只取宽高比;支持中文提示词、参考图(垫图或 --sref 风格参考,最多 5 张)和提示词里的 MJ 参数(--s / --c / --no 等,版本由卡决定);对 4 张中任一张可做变体(V1–V4,每次同价)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 36 积分 ≈ ¥0.6 ≈ $0.08902 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 4 张、图生图最多 5 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/midjourney-v8.1](https://model.dflop.top/models/midjourney-v8.1) · [English](https://model.dflop.top/en/models/midjourney-v8.1) · [Markdown](https://model.dflop.top/models/midjourney-v8.1.md)

> Midjourney V8.1. Each request returns 4 single images (n does not set the count); size / aspect_ratio only set the aspect ratio. Takes Chinese or English prompts, reference images (image prompts or --sref style reference, up to 5) and Midjourney flags in the prompt (--s / --c / --no and so on; the card sets the version). Any of the 4 images can be varied (V1–V4, same price per run).

<a id="midjourney-v8.2"></a>

### Midjourney V8.2

调用 ID `midjourney-v8.2` · 图像生成 · 上架 2026-07-24

Midjourney V8.2。一次请求固定返回 4 张单图(n 不控制张数),size / aspect_ratio 只取宽高比;支持中文提示词、参考图(垫图或 --sref 风格参考,最多 5 张)和提示词里的 MJ 参数(--s / --c / --no 等,版本由卡决定);对 4 张中任一张可做变体(V1–V4,每次同价)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 13.5 积分 ≈ ¥0.225 ≈ $0.03338 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 4 张、图生图最多 5 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/midjourney-v8.2](https://model.dflop.top/models/midjourney-v8.2) · [English](https://model.dflop.top/en/models/midjourney-v8.2) · [Markdown](https://model.dflop.top/models/midjourney-v8.2.md)

> Midjourney V8.2. Each request returns 4 single images (n does not set the count); size / aspect_ratio only set the aspect ratio. Takes Chinese or English prompts, reference images (image prompts or --sref style reference, up to 5) and Midjourney flags in the prompt (--s / --c / --no and so on; the card sets the version). Any of the 4 images can be varied (V1–V4, same price per run).

<a id="midjourney-v9"></a>

### Midjourney V9

调用 ID `midjourney-v9` · 图像生成 · 上架 2026-12-09

Midjourney V9(目前最新主力版)。一次请求固定返回 4 张单图(n 不控制张数),size / aspect_ratio 只取宽高比;支持中文提示词、参考图(垫图或 --sref 风格参考,最多 5 张)和提示词里的 MJ 参数(--s / --c / --no 等,版本由卡决定);对 4 张中任一张可做变体(V1–V4,每次同价)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 13.5 积分 ≈ ¥0.225 ≈ $0.03338 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 4 张、图生图最多 5 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/midjourney-v9](https://model.dflop.top/models/midjourney-v9) · [English](https://model.dflop.top/en/models/midjourney-v9) · [Markdown](https://model.dflop.top/models/midjourney-v9.md)

> Midjourney V9 (the newest flagship version). Each request returns 4 single images (n does not set the count); size / aspect_ratio only set the aspect ratio. Takes Chinese or English prompts, reference images (image prompts or --sref style reference, up to 5) and Midjourney flags in the prompt (--s / --c / --no and so on; the card sets the version). Any of the 4 images can be varied (V1–V4, same price per run).

<a id="midjourney-niji-7"></a>

### Niji 7

调用 ID `midjourney-niji-7` · 图像生成 · 上架 2026-01-09

Niji 7(Midjourney 的动漫 / 二次元模型)。一次请求固定返回 4 张单图(n 不控制张数),size / aspect_ratio 只取宽高比;支持中文提示词、参考图(垫图或 --sref 风格参考,最多 5 张)和提示词里的 MJ 参数(--s / --c / --no 等,版本由卡决定);对 4 张中任一张可做变体(V1–V4,每次同价)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 36 积分 ≈ ¥0.6 ≈ $0.08902 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 4 张、图生图最多 5 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/midjourney-niji-7](https://model.dflop.top/models/midjourney-niji-7) · [English](https://model.dflop.top/en/models/midjourney-niji-7) · [Markdown](https://model.dflop.top/models/midjourney-niji-7.md)

> Niji 7, Midjourney's anime model. Each request returns 4 single images (n does not set the count); size / aspect_ratio only set the aspect ratio. Takes Chinese or English prompts, reference images (image prompts or --sref style reference, up to 5) and Midjourney flags in the prompt (--s / --c / --no and so on; the card sets the version). Any of the 4 images can be varied (V1–V4, same price per run).

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

生图（Midjourney V7）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"], timeout=300)

result = client.images.generate(
    model="midjourney-v7",
    prompt="一只在竹林里喝茶的熊猫，水彩风格",
    size="2048x2048",
)
print(result.data[0].url)  # 临时链接（约 24 小时），请转存
```

## English

6 midjourney models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: image models through the OpenAI Images API (`/v1/images/generations`).

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
