---
related: [ai.start-route, ai.models, ai.deliver-export]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "关于与编辑标准：我们怎样写 AI 视频教程"
summary: "AI 做视频站的编辑原则：先过免费商用门槛，再比质量；实跑、规划与示意分开标注；每个数字尽量可复核；英语页面经 AI 辅助编辑但不是母语人工终审。本页公开我们的结构、来源与纠错方式。"
lang: zh
slug: "about"
section: "about"
formats: [narrative-short, brand-corporate, product-ecommerce, talking-head-ugc, vertical-drama, kids-storybook, animation-comic, music-video, explainer-tutorial, documentary-archive, photo-memoir, motion-graphics-loop, game-tech-trailer, public-service]
stages: [initiation, story, script, storyboard, keyframes, sound, generation, editing, finish, delivery]
type: "ai"
level: "beginner"
deep_minutes: 5
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/about/"
legacy_path: "/about/"
translation_key: "ai.about"
hero_eyebrow: "关于本站 / 编辑标准"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"产出":"了解本站的内容结构、证据口径与纠错方式。","时间":"5 分钟","花费":"免费","难度":"入门","不适合":"寻找即刻可交片的成品模板；直接进 /pipelines/ 或 /films/。"}
meta: ["站务页","TVCN AI Desk","编辑 2026-12-29"]
---
## 本站是什么

AI 做视频（ai.tvcn.org）是 TVCN 旗下的开源 AI 视频教程与实测站。它不卖模型、不替任何厂商写软文，目标只有一个：把“本地能跑、能交付、许可清楚”的 AI 视频做法写成可照做的中文和英文页面。

站内所有正文 Markdown 存在独立内容仓，页面上的生成事实（模型、seed、时长、失败与回退）尽量对应本机真实运行记录；不能实跑的部分会明确写成“规划”或“示意”，不冒充实拍、自产或母语审校。

## 四层内容结构

| 层 | 入口 | 你在这里得到什么 |
| --- | --- | --- |
| 第一层：管线 | [/pipelines/](https://ai.tvcn.org/pipelines/) | 按 23 种片型选本地管线，每条 10 个工位给候选、主选、零条件降级与验收门槛 |
| 第二层：实战片场 | [/studio/](https://ai.tvcn.org/studio/) | 用固定 50 秒主片《渡口的灯》手把手走完 10 个工位，附资料包与档位选择器 |
| 第三层：完整成片 | [/films/](https://ai.tvcn.org/films/) | 6 支 36–64 秒本地真实成片、模型清单、双语字幕与实测说明 |
| 第四层：栏目深读 | [/articles/](https://ai.tvcn.org/articles/) | 旧栏目课程负责词典、排障、案例拆解和边界讨论，按片型/工位标签回挂到管线与专题页 |

新读者建议按“选路线 → 看管线 → 跑一条样镜 → 回栏目排障”的顺序；不要先囤工具，先确定片型和声音。

## 编辑标准：四条硬规矩

1. **许可第一门槛**：候选模型先看能不能免费商用；允许附条件商用（如营收上限、地域排除、署名、AI 披露）的模型必须逐项登记，未满足条件时给出零条件降级方案。许可不明或禁止商用的模型不进入主选。
2. **证据分级**：本机真实生成并记录日志的写“实跑”；只有方案和选型依据的写“规划”；用于讲原理的图标“示意”。每篇涉模型/价格的内容保留最后核对日期与复核日期，过期前重查官方页。
3. **可复核**：关键参数写清模型、版本、分辨率、帧率、时长、seed 或算法；命令给完整片段；平台规格与价格标明核对日期，避免把一次观察写成永久事实。
4. **不冒充**：AI 生成画面标注 AI 生成；不使用外部 MV、外部镜头或第三方成片冒充自产；不把语音对齐结果套在演唱歌曲上冒充逐句同步；不把 AI 辅助翻译说成母语人工终审。

## 双语与英文审校现状

中文页为源稿，英文页按英文编辑规范重写并做术语对照，不是逐字机翻。**如实说明**：英文页经过 AI 辅助编辑与一致性/链接/残留检查，但截至 2026-12-29 没有完成外部英语母语编辑的人工签署；站内 [英文终审记录](https://ai.tvcn.org/) 会随项目文档更新，若你发现英语表达、术语或链接问题，欢迎在内容仓提 issue。

## 模型许可与 AI 生成披露

模型与许可以 [模型全景](https://ai.tvcn.org/models/) 和本地模型许可登记表为唯一真源。当前主选栈包括 Qwen-Image 2512（Apache-2.0）、Qwen3-TTS 0.6B（Apache-2.0）、Qwen3-ForcedAligner 0.6B（Apache-2.0）、ACE-Step 1.5（MIT）以及附条件商用的 LTX-2.5（主体年营收 < US$10M、非竞争、AI 披露）与 MiniMax H3（年营收 < US$20M、排除美欧英韩运营主体、Powered by MiniMax H3 署名）。所有附条件模型的适用范围由发布主体自行核对，本页只做条款披露，不构成法律意见。

## 如何纠错与更新

1. 发现事实错误、过期价格或算错的时长：在开源内容仓对相应 Markdown 提交 issue 或 PR。
2. 涉及生成结果争议：请附页内文件名与时间点，方便回查生成日志与原始素材。
3. 重大问题会更新页面 `updated` 与 `last_verified` 字段，并在更新日志说明改动。
4. 站内不要求登录、不设付费墙；外链官方文档与仓库优先于二手转述。

## 参考来源与原则依据

- [Qwen-Image 官方仓库（Apache-2.0）](https://github.com/QwenLM/Qwen-Image)
- [LTX 模型许可](https://ltx.io/model/license)
- [MiniMax H3 开放平台条款](https://platform.minimaxi.com/docs/guides/pricing-paygo)
- [ACE-Step 官方仓库（MIT）](https://github.com/ace-step/ACE-Step)
- [Qwen3-TTS / Qwen3-ASR 官方仓库](https://github.com/QwenLM/Qwen3-TTS)

更新说明：2026-12-29 将四层结构、6 支完整成片与 Qwen3-ForcedAligner 实测边界写入本站编辑标准；模型条件与平台价格以官方页现行条款为准。