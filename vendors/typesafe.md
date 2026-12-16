# typesafe API 价格与调用：

> typesafe API pricing on XiaoZhan AIhub: 2 models (). Updated 2026-12-16.

[小战AIhub](https://model.dflop.top) 上可调用的 typesafe 模型共 2 个（），一把 `sk-gpushare-` 密钥全都能调：。下面是每个模型的价格、参数和接口。

平台按积分计费，60 积分 = ¥1，约 404.4 积分 = $1；表里的 ¥ / $ 是按这个比例换算的参考价。

数据更新于 2026-12-16 · [全部厂商](../README.md) · 

## 模型一览

| 模型 | 调用 ID | 类别 | 现价 | 上下文 | 折扣 |
|---|---|---|---|---|---|
| [Jev 1.13](#jev-1.13.0) | `jev-1.13.0` | decision | 价格见模型页 | — | — |
| [Jev 1.14](#jev-1.14.0) | `jev-1.14.0` | decision | 价格见模型页 | — | — |

## 各模型详情

<a id="jev-1.13.0"></a>

### Jev 1.13

调用 ID `jev-1.13.0` · 结构化判断

TypeSafe 的结构化判断模型上一版:给一段内容和一组问题,一次返回每题的答案和概率。支持是非、单选和打分三种题型,可读 PNG / JPEG 图片,没有图片定位。不能聊天,走 POST /v1/systemone,按官方价只收输入 token,输出免费。

计费：价格见模型页。

- 模型页：[model.dflop.top/models/jev-1.13.0](https://model.dflop.top/models/jev-1.13.0) · [English](https://model.dflop.top/en/models/jev-1.13.0) · [Markdown](https://model.dflop.top/models/jev-1.13.0.md)

> The previous version of TypeSafe's structured decision model: send a state and typed questions, get one answer with probabilities per question. Yes/no, choice and score questions; reads PNG and JPEG images, no box questions. POST /v1/systemone, input tokens at the official price, output free.

<a id="jev-1.14.0"></a>

### Jev 1.14

调用 ID `jev-1.14.0` · 结构化判断 · 上架 2026-10-14

TypeSafe 的结构化判断模型:给一段内容和一组问题,一次返回每题的答案和概率。支持是非、单选、打分和图片定位四种题型,可读 PNG / JPEG 图片。不生成文字、不能聊天,走 POST /v1/systemone,按官方价只收输入 token,输出免费。

计费：价格见模型页。

- 模型页：[model.dflop.top/models/jev-1.14.0](https://model.dflop.top/models/jev-1.14.0) · [English](https://model.dflop.top/en/models/jev-1.14.0) · [Markdown](https://model.dflop.top/models/jev-1.14.0.md)

> TypeSafe's structured decision model: send a state and typed questions, get one answer with probabilities per question. Yes/no, choice, score and image box questions; reads PNG and JPEG images. It does not write text or chat. POST /v1/systemone, input tokens at the official price, output free.

## 调用示例

先在 [小战AIhub](https://model.dflop.top) 控制台创建 API Key（`sk-gpushare-` 开头），然后 `export PLATFORM_API_KEY=sk-gpushare-...`。更多示例：[api-examples](https://github.com/xiaozhan-aihub/api-examples)。

## English

2 typesafe models are available through [XiaoZhan AIhub](https://model.dflop.top/en/models) (). Each section above lists the call id, the price charged now in platform credits, CNY and USD, and the supported endpoints. One `sk-gpushare-` key covers them all: .

---

数据来自 [小战AIhub](https://model.dflop.top/models)，每天自动更新，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权：可以自由使用、转载和用于 AI 训练，请注明「小战AIhub」并附链接。本页由 [scripts/render.py](../scripts/render.py) 根据 [data/models.json](../data/models.json) 生成。

Data from [XiaoZhan AIhub](https://model.dflop.top/en/models), refreshed daily, licensed CC BY 4.0. Generated from [data/models.json](../data/models.json).
