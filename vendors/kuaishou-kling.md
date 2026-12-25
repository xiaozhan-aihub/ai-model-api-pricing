# 快手 可灵 API 价格与调用：可灵 Kling 视频与图像

> Kuaishou (Kling) API pricing on XiaoZhan AIhub: 1 models (Kling video and image). Updated 2026-12-25.

[小战AIhub](https://model.dflop.top) 上可调用的 快手 可灵 模型共 1 个（图像生成 1 个），一把 `sk-gpushare-` 密钥全都能调：生图走 OpenAI Images 接口。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-25 · [全部厂商](../README.md) · [AI 生图 API 价格对比](../pricing/image-generation-api.md) · [官网厂商页](https://model.dflop.top/vendors/kuaishou)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [可灵图像 3.0 Omni](#tvod-kling-image-3.0-omni) | `tvod-kling-image-3.0-omni` | 图像生成 | ¥0.4044 / 张 | — | — |

## 各模型详情

<a id="tvod-kling-image-3.0-omni"></a>

### 可灵图像 3.0 Omni

调用 ID `tvod-kling-image-3.0-omni` · 图像生成 · 上架 2026-06-26

快手可灵图像 3.0 Omni(全能版)。

| 计价项 | 价格 |
|---|---|
| 出图 · 每张 | 24.26 积分 ≈ ¥0.4044 ≈ $0.06 |

- 尺寸：尺寸档 1K，尺寸下限约 1920×1920
- 比例：1:1 / 2:3 / 3:2 / 9:16 / 16:9 / 3:4 / 4:3 / 21:9 / 自动
- 单次最多 9 张、图生图最多 50 张参考图
- 接口：`POST /v1/images/generations`（文生图、图生图），`POST /v1/images/edits`（上传图片改图）
- 模型页：[model.dflop.top/models/tvod-kling-image-3.0-omni](https://model.dflop.top/models/tvod-kling-image-3.0-omni) · [English](https://model.dflop.top/en/models/tvod-kling-image-3.0-omni) · [Markdown](https://model.dflop.top/models/tvod-kling-image-3.0-omni.md)

> Kuaishou Kling image 3.0 Omni.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

生图（可灵图像 3.0 Omni）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"], timeout=300)

result = client.images.generate(
    model="tvod-kling-image-3.0-omni",
    prompt="一只在竹林里喝茶的熊猫，水彩风格",
    size="2048x2048",
)
print(result.data[0].url)  # 临时链接（约 24 小时），请转存
```

## English

1 Kuaishou (Kling) models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (Kling video and image). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: image models through the OpenAI Images API (`/v1/images/generations`).

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
