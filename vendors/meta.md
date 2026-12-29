# meta API 价格与调用：

> meta API pricing on XiaoZhan AIhub: 1 models (). Updated 2026-12-29.

[小战AIhub](https://model.dflop.top) 上可调用的 meta 模型共 1 个（视频生成 1 个），一把 `sk-gpushare-` 密钥全都能调：视频是提交任务再轮询结果。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-29 · [全部厂商](../README.md) · [AI 视频生成 API 价格对比](../pricing/video-generation-api.md)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [Muse Video](#muse-video) | `muse-video` | 视频生成 | ¥0.1 / 秒 | — | — |

## 各模型详情

<a id="muse-video"></a>

### Muse Video

调用 ID `muse-video` · 视频生成 · 上架 2026-12-16

Meta Muse 原生音画同步视频生成 (720p, 10/20/30 秒, 文生 / 图生 / 最多 20 张参考图)。

| 计价项 | 价格 |
|---|---|
| 视频 · 每秒 | 6 积分 ≈ ¥0.1 ≈ $0.01484 |

- 生成方式：文生视频、图生视频、参考图/视频生视频
- 分辨率：720p（默认）
- 时长：10 / 20 / 30 秒
- 画幅：16:9 / 9:16
- 参考素材：图片最多 20 张
- 成片带声音
- 接口：`POST /v1/videos/generations`（异步任务，轮询 `GET /v1/videos/generations/{id}`）
- 模型页：[model.dflop.top/models/muse-video](https://model.dflop.top/models/muse-video) · [English](https://model.dflop.top/en/models/muse-video) · [Markdown](https://model.dflop.top/models/muse-video.md)

> Meta Muse video generation with native audio-video sync (720p, 10/20/30s clips; text-to-video, image-to-video and up to 20 reference images).

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

视频（Muse Video）：

```python
import os, time, uuid
import requests

BASE = "https://api.dflop.top/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['PLATFORM_API_KEY']}"}

r = requests.post(
    f"{BASE}/videos/generations",
    headers={**HEADERS, "Idempotency-Key": str(uuid.uuid4())},  # 重试用同一把键，不会重复扣费
    json={
        "model": "muse-video",
        "content": [{"type": "text", "text": "海边日落，无人机航拍视角"}],
        "duration": 10,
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

1 meta models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: video models as asynchronous tasks (`/v1/videos/generations`).

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
