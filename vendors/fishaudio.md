# fishaudio API 价格与调用：

> fishaudio API pricing on XiaoZhan AIhub: 1 models (). Updated 2026-12-28.

[小战AIhub](https://model.dflop.top) 上可调用的 fishaudio 模型共 1 个（音乐与语音 1 个），一把 `sk-gpushare-` 密钥全都能调：音乐和语音各有专门的接口。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-28 · [全部厂商](../README.md) · [AI 音乐生成与语音合成 API](../pricing/music-and-speech-api.md)

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [Fish Audio S3 Pro](#fish-s3-pro) | `fish-s3-pro` | 音乐与语音 | 按字符计费 | — | — |

## 各模型详情

<a id="fish-s3-pro"></a>

### Fish Audio S3 Pro

调用 ID `fish-s3-pro` · 音乐与语音 · 上架 2026-12-02

Fish Audio 的语音合成模型:随请求附上一段录音,即以该声音朗读文案,无需先克隆;也可使用已克隆的音色。支持 68 种语言,文案中可用 [小声地说] 这样的方括号控制语气。

计费：按字符计费，价格见模型页。

- 文本转语音（MP3），可用平台公共音色或自己克隆的音色
- 接口：`POST /v1/audio/speech`（OpenAI SDK 的 `audio.speech.create` 可直接用）
- 模型页：[model.dflop.top/models/fish-s3-pro](https://model.dflop.top/models/fish-s3-pro) · [English](https://model.dflop.top/en/models/fish-s3-pro) · [Markdown](https://model.dflop.top/models/fish-s3-pro.md)

> Fish Audio's speech model: send a recording along with the text and it is read in that voice, with no cloning first; your cloned voices work too. 68 languages, and directions in square brackets, such as [whispers softly], steer the delivery.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

语音合成（Fish Audio S3 Pro）：

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.dflop.top/v1", api_key=os.environ["PLATFORM_API_KEY"])

speech = client.audio.speech.create(model="fish-s3-pro", voice="alloy", input="你好，欢迎使用语音合成。")
speech.write_to_file("hello.mp3")  # voice 可换成 GET /v1/audio/voices 里的音色 id
```

## English

1 fishaudio models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: music and speech through `/v1/music/generations` and `/v1/audio/speech`.

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
