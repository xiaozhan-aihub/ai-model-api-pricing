# pixverse API 价格与调用：

> pixverse API pricing on XiaoZhan AIhub: 3 models (). Updated 2026-12-22.

[小战AIhub](https://model.dflop.top) 上可调用的 pixverse 模型共 3 个（视频生成 3 个），一把 `sk-gpushare-` 密钥全都能调：视频是提交任务再轮询结果。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-22 · [全部厂商](../README.md) · [AI 视频生成 API 价格对比](../pricing/video-generation-api.md)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [PixVerse C1 视频](#pixverse-c1) | `pixverse-c1` | 视频生成 | ¥0.5062 / 秒 | — | — |
| [PixVerse V6 Max 视频](#pixverse-v6-max) | `pixverse-v6-max` | 视频生成 | ¥0.5842 / 秒 | — | — |
| [PixVerse V6 视频](#pixverse-v6) | `pixverse-v6` | 视频生成 | ¥0.4673 / 秒 | — | — |

## 各模型详情

<a id="pixverse-c1"></a>

### PixVerse C1 视频

调用 ID `pixverse-c1` · 视频生成 · 上架 2026-04-07

爱诗 PixVerse C1 视频生成(异步任务)。1-15 秒,360P / 540P / 720P / 1080P,画幅 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3;文生视频、首帧与首尾帧图生视频、最多 7 张参考图生视频,可选是否带声音(无声更便宜)。

| 计价项 | 价格 |
|---|---|
| 视频 · 每秒 | 30.37 积分 ≈ ¥0.5062 ≈ $0.0751 |

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：360p / 540p / 720p（默认） / 1080p
- 时长：1–15 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3
- 参考素材：图片最多 7 张
- 可生成带声音的视频（可开关）
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/pixverse-c1](https://model.dflop.top/models/pixverse-c1) · [English](https://model.dflop.top/en/models/pixverse-c1) · [Markdown](https://model.dflop.top/models/pixverse-c1.md)

> PixVerse C1 video generation (asynchronous task). 1-15 seconds, 360P / 540P / 720P / 1080P, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3; text-to-video, first-frame and first/last-frame image-to-video, and up to 7 reference images. Sound is optional, and a clip without sound costs less.

<a id="pixverse-v6-max"></a>

### PixVerse V6 Max 视频

调用 ID `pixverse-v6-max` · 视频生成 · 上架 2026-10-22

爱诗 PixVerse V6 Max 视频生成(异步任务)。1-15 秒,360P / 540P / 720P / 1080P,画幅 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3;文生视频与首帧图生视频,可选是否带声音(无声更便宜)。

| 计价项 | 价格 |
|---|---|
| 视频 · 每秒 | 35.05 积分 ≈ ¥0.5842 ≈ $0.08667 |

- 生成方式：文生视频、图生视频
- 分辨率：360p / 540p / 720p（默认） / 1080p
- 时长：1–15 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3
- 可生成带声音的视频（可开关）
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/pixverse-v6-max](https://model.dflop.top/models/pixverse-v6-max) · [English](https://model.dflop.top/en/models/pixverse-v6-max) · [Markdown](https://model.dflop.top/models/pixverse-v6-max.md)

> PixVerse V6 Max video generation (asynchronous task). 1-15 seconds, 360P / 540P / 720P / 1080P, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3; text-to-video and first-frame image-to-video. Sound is optional, and a clip without sound costs less.

<a id="pixverse-v6"></a>

### PixVerse V6 视频

调用 ID `pixverse-v6` · 视频生成 · 上架 2026-03-31

爱诗 PixVerse V6 视频生成(异步任务)。1-15 秒,360P / 540P / 720P / 1080P,画幅 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3;文生视频、首帧与首尾帧图生视频、最多 7 张参考图生视频,可选是否带声音(无声更便宜)。

| 计价项 | 价格 |
|---|---|
| 视频 · 每秒 | 28.04 积分 ≈ ¥0.4673 ≈ $0.06934 |

- 生成方式：文生视频、图生视频、首尾帧、参考图/视频生视频
- 分辨率：360p / 540p / 720p（默认） / 1080p
- 时长：1–15 秒
- 画幅：16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3
- 参考素材：图片最多 7 张
- 可生成带声音的视频（可开关）
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/pixverse-v6](https://model.dflop.top/models/pixverse-v6) · [English](https://model.dflop.top/en/models/pixverse-v6) · [Markdown](https://model.dflop.top/models/pixverse-v6.md)

> PixVerse V6 video generation (asynchronous task). 1-15 seconds, 360P / 540P / 720P / 1080P, 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 / 3:2 / 2:3; text-to-video, first-frame and first/last-frame image-to-video, and up to 7 reference images. Sound is optional, and a clip without sound costs less.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

视频（PixVerse C1 视频）：

```python
import os, time, uuid
import requests

BASE = "https://api.dflop.top/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['PLATFORM_API_KEY']}"}

r = requests.post(
    f"{BASE}/videos/generations",
    headers={**HEADERS, "Idempotency-Key": str(uuid.uuid4())},  # 重试用同一把键，不会重复扣费
    json={
        "model": "pixverse-c1",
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

3 pixverse models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: video models as asynchronous tasks (`/v1/videos/generations`).

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
