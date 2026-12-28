# AI 生图 API 价格对比：GPT-Image、Seedream、Nano Banana、可灵、Qwen Image、Grok Imagine（29 个模型）

> Image generation API pricing comparison: 29 models (GPT-Image, Seedream, Nano Banana, Kling, Qwen Image, Grok Imagine) through one API. Updated 2026-12-28.

[小战AIhub](https://model.dflop.top) 上全部 29 个图像生成模型的 API 价格，按每张价格从低到高排列。文生图和图生图（参考图改图）都走 OpenAI Images 形状的接口 `POST /v1/images/generations`，按张计费。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-28 · [全部类别](../README.md) · [`models.json`](../data/models.json)

## 价格表（每张从低到高）

| # | 模型 | 调用 ID | 厂商 | ¥ / 张 | $ / 张 | 尺寸档 | 单次最多 | 参考图 | 备注 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [Qwen Image 3.0](../vendors/alibaba-qwen-wan.md#qwen-image-3.0) | `qwen-image-3.0` | 阿里巴巴 通义 | ¥0.18 | $0.02671 | 1K / 2K | 9 | 50 | — |
| 2 | [图片超分](../vendors/xiaozhan-platform.md#image-upscale-4k) | `image-upscale-4k` | 小战AIhub 自有能力 | ¥0.2 | $0.02967 | 2K / 4K / 8K | 1 | 1 | — |
| 3 | [Midjourney V8.2](../vendors/midjourney.md#midjourney-v8.2) | `midjourney-v8.2` | midjourney | ¥0.225 | $0.03338 | 1K | 4 | 5 | 最小约 1920² |
| 4 | [Midjourney V9](../vendors/midjourney.md#midjourney-v9) | `midjourney-v9` | midjourney | ¥0.225 | $0.03338 | 1K | 4 | 5 | 最小约 1920² |
| 5 | [Qwen Image 3.0 Pro](../vendors/alibaba-qwen-wan.md#qwen-image-3.0-pro) | `qwen-image-3.0-pro` | 阿里巴巴 通义 | ¥0.25 | $0.03709 | 1K / 2K | 9 | 50 | — |
| 6 | [GPT-Image 2](../vendors/openai.md#gpt-image-2) | `gpt-image-2` | OpenAI | ¥0.3 | $0.04451 | 1K / 2K / 4K | 1 | 16 | 比例写进提示词 |
| 7 | [GPT-Image 2.5 Flare](../vendors/openai.md#gpt-image-2.5-flare) | `gpt-image-2.5-flare` | OpenAI | ¥0.3 | $0.04451 | 1K / 2K / 4K | 1 | 16 | 比例写进提示词 |
| 8 | [GPT-Image 2.5 Sunburst](../vendors/openai.md#gpt-image-2.5-sunburst) | `gpt-image-2.5-sunburst` | OpenAI | ¥0.3 | $0.04451 | 1K / 2K / 4K | 1 | 16 | 比例写进提示词 |
| 9 | [GPT-Image 2.6 Flare](../vendors/openai.md#gpt-image-2.6-flare) | `gpt-image-2.6-flare` | OpenAI | ¥0.3 | $0.04451 | 1K / 2K / 4K | 1 | 9 | 比例写进提示词，GIF 动图 |
| 10 | [GPT-Image 2.6 Sunburst](../vendors/openai.md#gpt-image-2.6-sunburst) | `gpt-image-2.6-sunburst` | OpenAI | ¥0.3 | $0.04451 | 1K / 2K / 4K | 1 | 9 | 比例写进提示词，GIF 动图 |
| 11 | [Nano Banana](../vendors/google-gemini-veo-nano-banana.md#nano-banana) | `nano-banana` | Google | ¥0.3 | $0.04451 | 1K | 9 | 3 | 最小约 1920² |
| 12 | [Nano Banana 2](../vendors/google-gemini-veo-nano-banana.md#nano-banana-2) | `nano-banana-2` | Google | ¥0.3 | $0.04451 | 1K / 2K / 4K | 9 | 14 | 最小约 1920² |
| 13 | [Nano Banana 2 Lite](../vendors/google-gemini-veo-nano-banana.md#nano-banana-2-lite) | `nano-banana-2-lite` | Google | ¥0.3 | $0.04451 | 1K | 9 | 14 | 最小约 1920² |
| 14 | [Nano Banana 2.1](../vendors/google-gemini-veo-nano-banana.md#nano-banana-2.1) | `nano-banana-2.1` | Google | ¥0.3 | $0.04451 | 1K / 2K / 4K | 9 | 14 | 最小约 1920² |
| 15 | [Nano Banana 3](../vendors/google-gemini-veo-nano-banana.md#nano-banana-3) | `nano-banana-3` | Google | ¥0.3 | $0.04451 | 1K / 2K / 4K | 9 | 14 | 最小约 1920² |
| 16 | [Nano Banana Pro](../vendors/google-gemini-veo-nano-banana.md#nano-banana-pro) | `nano-banana-pro` | Google | ¥0.3 | $0.04451 | 1K / 2K / 4K | 9 | 14 | 最小约 1920² |
| 17 | [Seedream 5.0 Pro](../vendors/bytedance-seedance-seedream.md#doubao-seedream-5-0-pro-260628) | `doubao-seedream-5-0-pro-260628` | 字节跳动 豆包 | ¥0.3 | $0.04451 | 1K / 2K | 1 | 10 | — |
| 18 | [可灵图像 3.0 Omni](../vendors/kuaishou-kling.md#tvod-kling-image-3.0-omni) | `tvod-kling-image-3.0-omni` | 快手 可灵 | ¥0.4044 | $0.06 | 1K | 9 | 50 | 最小约 1920² |
| 19 | [xiaozhanimage](../vendors/xiaozhan-platform.md#xiaozhanimage) | `xiaozhanimage` | 小战AIhub 自有能力 | ¥0.5 | $0.07418 | 1K | 1 | 9 | — |
| 20 | [Midjourney V7](../vendors/midjourney.md#midjourney-v7) | `midjourney-v7` | midjourney | ¥0.6 | $0.08902 | 1K | 4 | 5 | 最小约 1920² |
| 21 | [Midjourney V8](../vendors/midjourney.md#midjourney-v8) | `midjourney-v8` | midjourney | ¥0.6 | $0.08902 | 1K | 4 | 5 | 最小约 1920² |
| 22 | [Midjourney V8.1](../vendors/midjourney.md#midjourney-v8.1) | `midjourney-v8.1` | midjourney | ¥0.6 | $0.08902 | 1K | 4 | 5 | 最小约 1920² |
| 23 | [Niji 7](../vendors/midjourney.md#midjourney-niji-7) | `midjourney-niji-7` | midjourney | ¥0.6 | $0.08902 | 1K | 4 | 5 | 最小约 1920² |
| 24 | [Gemini 2.5 Flash Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-2.5-flash-image-gf) | `gemini-2.5-flash-image-gf` | Google | — | — | — | — | — | — |
| 25 | [Gemini 3 Pro Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-3-pro-image-gf) | `gemini-3-pro-image-gf` | Google | — | — | — | — | — | — |
| 26 | [Gemini 3.1 Flash Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-3.1-flash-image-gf) | `gemini-3.1-flash-image-gf` | Google | — | — | — | — | — | — |
| 27 | [Gemini 3.1 Flash-Lite Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-3.1-flash-lite-image-gf) | `gemini-3.1-flash-lite-image-gf` | Google | — | — | — | — | — | — |
| 28 | [Gemini Nano Banana 2.1-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-nano-banana-2.1-gf) | `gemini-nano-banana-2.1-gf` | Google | — | — | — | — | — | — |
| 29 | [Gemini Nano Banana 3-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-nano-banana-3-gf) | `gemini-nano-banana-3-gf` | Google | — | — | — | — | — | — |

部分模型按 token 计费（如 GPT-Image 2.6），表里是平台目录上的每张参考价，实际按尺寸和画质结算。

## 怎么调用

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

文生图：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"], timeout=300)

result = client.images.generate(
    model="gpt-image-2",
    prompt="一只在竹林里喝茶的熊猫，水彩风格，画面比例 1:1",  # 这个模型不读 size，比例写在提示词里
)
print(result.data[0].url)  # 临时链接（约 24 小时），请转存
```

图生图（参考图改图）：同一个接口加 `image`（公网 URL 或 `data:` URI），或用 `client.images.edit` 直接上传本地文件：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"], timeout=300)

result = client.images.edit(
    model="gpt-image-2",
    image=open("original.png", "rb"),
    prompt="把沙发改成蓝色，其余保持不变",
)
print(result.data[0].url)
```

GIF 动图（GPT-Image 2.6 Flare、GPT-Image 2.6 Sunburst）：`output_format` 传 `gif`：

```bash
curl https://api.dflop.top/v1/images/generations \
  -H "Authorization: Bearer $PLATFORM_API_KEY" \
  -H "Content-Type: application/json" \
  --max-time 300 \
  -d '{"model": "gpt-image-2.6-flare", "prompt": "一只卡通小猫挥手打招呼，循环动画，纯色背景", "output_format": "gif", "size": "512x512", "frame_count": 9, "frame_duration_ms": 200}'
```

## 常见问题

**哪个生图 API 最便宜？** 按每张价格，这份目录里最便宜的三个：[Qwen Image 3.0](../vendors/alibaba-qwen-wan.md#qwen-image-3.0)，¥0.18 / 张；[图片超分](../vendors/xiaozhan-platform.md#image-upscale-4k)，¥0.2 / 张；[Midjourney V8.2](../vendors/midjourney.md#midjourney-v8.2)，¥0.225 / 张。

**都能出 4K 吗？** 29 个里有 10 个支持 4K；不支持的是 [Gemini 2.5 Flash Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-2.5-flash-image-gf)、[Gemini 3 Pro Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-3-pro-image-gf)、[Gemini 3.1 Flash Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-3.1-flash-image-gf)、[Gemini 3.1 Flash-Lite Image-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-3.1-flash-lite-image-gf)、[Gemini Nano Banana 2.1-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-nano-banana-2.1-gf)、[Gemini Nano Banana 3-gf](../vendors/google-gemini-veo-nano-banana.md#gemini-nano-banana-3-gf)、[Nano Banana](../vendors/google-gemini-veo-nano-banana.md#nano-banana)、[Nano Banana 2 Lite](../vendors/google-gemini-veo-nano-banana.md#nano-banana-2-lite)、[Qwen Image 3.0](../vendors/alibaba-qwen-wan.md#qwen-image-3.0)、[Qwen Image 3.0 Pro](../vendors/alibaba-qwen-wan.md#qwen-image-3.0-pro)、[Seedream 5.0 Pro](../vendors/bytedance-seedance-seedream.md#doubao-seedream-5-0-pro-260628)、[可灵图像 3.0 Omni](../vendors/kuaishou-kling.md#tvod-kling-image-3.0-omni)、[xiaozhanimage](../vendors/xiaozhan-platform.md#xiaozhanimage)、[Midjourney V7](../vendors/midjourney.md#midjourney-v7)、[Midjourney V8](../vendors/midjourney.md#midjourney-v8)、[Midjourney V8.1](../vendors/midjourney.md#midjourney-v8.1)、[Midjourney V8.2](../vendors/midjourney.md#midjourney-v8.2)、[Midjourney V9](../vendors/midjourney.md#midjourney-v9)、[Niji 7](../vendors/midjourney.md#midjourney-niji-7)。

**能生成 GIF 动图吗？** 能，[GPT-Image 2.6 Flare](../vendors/openai.md#gpt-image-2.6-flare)、[GPT-Image 2.6 Sunburst](../vendors/openai.md#gpt-image-2.6-sunburst) 支持，见上面的示例。

**返回的图片链接能用多久？** 是临时链接（约 24 小时），拿到后请下载转存。

**为什么要把超时设长？** 部分模型（如 GPT-Image）一张图要 30 秒到 3 分钟，客户端超时请设 300 秒以上，或者在请求里加 `"async": true` 改成提交 + 轮询。

完整参数见 [图像 API 文档](https://model.dflop.top/docs/reference/media-apis) 和 [图生图指南](https://model.dflop.top/docs/guides/image-editing)。

## English

Per-image API prices of all 29 image generation models on [XiaoZhan AIhub](https://model.dflop.top/en/models), cheapest first. Text-to-image and image editing use the OpenAI Images API shape (`POST https://api.dflop.top/v1/images/generations`, or `/v1/images/edits` for file uploads), billed per image. Cheapest: Qwen Image 3.0, 图片超分 and Midjourney V8.2. Animated GIF output: GPT-Image 2.6 Flare and GPT-Image 2.6 Sunburst.

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
