---
title: "风景 / 氛围 / 旅拍：本地 AI 视频管线（P1）"
summary: "不靠情节靠情绪线：用场景锚点板、四类空镜、分层环境声和柔和组接，把地点、时辰与天气做成 30–90 秒可呼吸的风景短片；含 LTX、Wan、LongCat、Hunyuan 的适用边界。"
lang: zh
slug: pipeline-scenery-atmosphere
section: pipelines
type: pipeline
pipeline_id: P1
pipeline_order: 1
pipeline_slug: scenery-atmosphere
pipeline_group: visual
pipeline_status: evidence
premium_stack: "LTX-2.5（A 档，<US$10M）+ Qwen-Image 2512 场景锚点 + MOSS-SoundEffect/自制环境声 + ACE-Step 1.5（可选）。"
zero_stack: "Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect/自制环境声 + ACE-Step 1.5，全程零附加条件。"
budget_stack: "B 档用 Wan 2.2 5B 720p 或 HunyuanVideo 1.5（仅非欧美发布）；C 档用授权实拍/图库 + FFmpeg 运镜与环境声混音。"
license_note: "LTX 需 <US$10M 并做 AI 披露；HunyuanVideo 1.5 排除 EU/UK/韩国且禁止用输出训练其他模型；Stable Audio 3 仅 <US$1M 且需注册；MOSS-SoundEffect 与 ACE-Step 1.5 为零条件首选。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P1 · 风景 / 氛围 / 旅拍"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-narrative-short","ai.pipeline-brand-corporate"]
---
## 先看结论（含适用与不适用）：风景 / 氛围 / 旅拍怎么从立项走到交付

风景片没有“主角说台词”来兜底，任何光线跳变、天气冲突或地平线歪斜都会让观众立刻出戏。核心做法是先锁地点与时段，再用少量长镜与呼吸感建立空间，声音承担一半叙事。

- **A 档主选（满足条件）**：LTX-2.5（A 档，<US$10M）+ Qwen-Image 2512 场景锚点 + MOSS-SoundEffect/自制环境声 + ACE-Step 1.5（可选）。
- **零条件降级**：Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect/自制环境声 + ACE-Step 1.5，全程零附加条件。
- **B / C 档路线**：B 档用 Wan 2.2 5B 720p 或 HunyuanVideo 1.5（仅非欧美发布）；C 档用授权实拍/图库 + FFmpeg 运镜与环境声混音。
- **许可与市场提醒**：LTX 需 <US$10M 并做 AI 披露；HunyuanVideo 1.5 排除 EU/UK/韩国且禁止用输出训练其他模型；Stable Audio 3 仅 <US$1M 且需注册；MOSS-SoundEffect 与 ACE-Step 1.5 为零条件首选。

**适合**：旅行目的地、城市印象、四季/日夜氛围、品牌风光空镜。**不适合**：必须交代真实地理证据的纪录报道（转 P10，且 AI 画面须标示意）；必须出现真人出镜讲解的游记（转 P4）。**前提**：不得把生成画面包装成某景区的真实宣传图；涉及真实地标时标“概念示意”。

## 开工顺序：5 步走到第一条可审片

1. 写一句情绪线“在哪里、什么时辰、为什么美”，定画幅、时长和目标发布地域，不写旅游宣传口号。
2. 为每个地点做 3–5 张场景锚点板，锁地形、植被、光线方向与色温；真实地标只做概念示意。
3. 把 shot list 分成远景定场、中景空间、细节特写、纯空镜四类，标清运动方向，避免连续同向旋转。
4. 先铺三层环境声（底噪、近景、点声），音乐只在必要时进入；生成镜头按天气与光线逐条抽帧。
5. 用运动方向与形状匹配组接，镜头给足 3–8 秒呼吸，统一 LUT 与颗粒后输出横竖双版。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（风景 / 氛围 / 旅拍）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做风景 / 氛围 / 旅拍时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；硬件检测；许可表 | 手工路线/光线板 + 目标画幅/时长 | Qwen3 8B 查漏 | 先定“情绪线”与地点/季节/时段；确认 LTX <$10M 或走零条件栈；不用人像/口型模型 |
| 01 故事 | 人工情绪线；Qwen3 14B/8B；Qwen2.5 | 人工：引子→空间/时间推进→情绪高点→回落 | Qwen3 8B 生成 3 条支线 | 风景片是情绪线不是情节线；先写“在哪里/什么时辰/为什么美” |
| 02 剧本 | 解说词模板；Qwen3；TTS 试读；可无旁白 | 多数场景不写解说词；需要时人工写 2–3 句散文旁白 | Qwen3 8B 润色；Qwen3-TTS 0.6B 试读 | 保留风声/水声呼吸感，避免旅游宣传腔；每句≤镜头时长 |
| 03 分镜 | 手工机位表；Qwen3 提示词；Qwen2.5-VL 参考分析可选 | 路线板 + 远景/中景/细节/空镜四类 shotlist | Qwen3 8B 润色 | 相邻镜保证同地点/同天气/同色温；为每镜写运动方向，避免连续同方向旋转 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；Z-Image Turbo/Base；MOSS-Image；FLUX 3 Klein（<$5M）；LongCat 仅视频 | Qwen-Image 2512 场景锚点板（地点 A/B/C，各 3 张） | Z-Image Turbo 批量试构图；Qwen-Image-Edit 2511 统一光线 | 写实细节/自然纹理最佳且 Apache-2.0；同一场景保留 3–5 张锚点；禁止 AI 画面伪造真实地标/景区（如标“概念”） |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3；ACE-Step 1.5/XL；Stable Audio 3（<$1M）；MOSS-SoundEffect；自制；faster-whisper | 以环境声为主：MOSS-SoundEffect + 自制/CC0（风/水/鸟/叶）；可选 ACE-Step 1.5 配乐 | Stable Audio 3（<$1M 且注册）或 ACE-Step XL；Qwen3-TTS 0.6B 旁白 | 环境声必须分层（底噪/近景/点声）；音乐不盖环境；旁白少而留白 |
| 06 镜头生成 | LTX-2.5；Wan 2.2 5B；Kandinsky 6.0；Hunyuan 1.5；LongCat-Video；Ovi | LTX-2.5（A 档，<$10M；4K/光影） | Wan 2.2 5B（零条件/B）；LongCat-Video（MIT 长镜，高配）；Hunyuan 1.5（非欧美 B）；Kandinsky 6.0（MIT） | 风景看光影/运动/空间连贯；LTX 第一梯队；长镜/航拍感加 LongCat 备选；有水/火/人群的场景逐条抽帧 |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Blender（可选） | FFmpeg 按节奏组接 + 匹配剪辑 | Kdenlive 手工微调 | 镜头 3–8 秒，给呼吸；以运动方向/形状匹配剪辑；不频繁闪切 |
| 08 导出 | faster-whisper；FFmpeg loudnorm；SeedVR2/SeedVR2；RIFE 可选；OFL 字体 | FFmpeg 调色 LUT + 环境声混音 + 可选旁白字幕；1080p/4K | SeedVR2 修复（A）；RIFE 补帧可选 | 统一 LUT/颗粒；地平线/色温/季节一致；片尾留 2 秒余韵 |
| 09 交付 | 归档脚本；许可台账；decision-log；SHA-256 | 六件套 + 场景锚点/提示词包 + 环境声分层表 | 横竖双版 | 记录 LTX/Hunyuan/Stable 条件；实拍/生成素材分别标注；可复用模板生成系列集 |

## 真实样例与案例复盘：怎样判断这条管线做对了

比如做一条 45 秒的“山谷入夜”：3 个地点锚点、4 类镜头共 9 镜，平均 5 秒；环境声分底噪（溪流 50 秒）、近景（风穿树叶 8 处）、点声（3 次鸟鸣）。A 档主选 LTX-2.5 做 4K 光影；B 档用 Wan 2.2 5B 720p，每镜 2 条 take；成片混音控制在 −16 LUFS，音乐只在第 30 秒后轻入。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 相邻镜头季节或光线打架 | 每个镜头独立写提示词，没有场景锚点 | 先做地点锚点板并写死色温与太阳方向 | 把锚点图作为每镜参考图再生成 |
| 水面/树叶/人群出现明显液化 | 给视频模型过大动作或复杂交互 | 降低运动幅度，改成长镜缓推 | 抽三帧核对纹理，仍崩就换静态图 + FFmpeg 运镜 |
| 音乐一起，风景变成旅游广告 | 配乐太满或节奏太快，盖住环境声 | 先混环境声定基调，音乐降 6–10 dB | 删掉旁白，让画面与风声自己说话 |

## 验收清单

- [ ] 每个地点都有锚点板，色温与天气前后一致
- [ ] 相邻镜头运动方向不重复、不眩晕
- [ ] 环境声至少三层，音乐不盖环境
- [ ] 地平线水平、无闪烁变形
- [ ] 实拍/生成素材逐镜标注，真实地标已标概念
- [ ] 输出横竖双版并记录许可条件

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做风景 / 氛围 / 旅拍时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：风景 / 氛围 / 旅拍：本地 AI 视频管线（P1）。
- **参考与素材**：风景 / 氛围 / 旅拍要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect/自制环境声 + ACE-Step 1.5，全程零附加条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；风景 / 氛围 / 旅拍先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`scenery-atmosphere/brief.md`、`scenery-atmosphere/prompts.csv`、`scenery-atmosphere/audio/`、`scenery-atmosphere/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 风景 / 氛围 / 旅拍的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | LTX-2.5（A 档，<US$10M）+ Qwen-Image 2512 场景锚点 + MOSS-SoundEffect/自制环境声 + ACE-Step 1.5（可选）。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect/自制环境声 + ACE-Step 1.5，全程零附加条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档用 Wan 2.2 5B 720p 或 HunyuanVideo 1.5（仅非欧美发布）；C 档用授权实拍/图库 + FFmpeg 运镜与环境声混音。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：LTX 需 <US$10M 并做 AI 披露；HunyuanVideo 1.5 排除 EU/UK/韩国且禁止用输出训练其他模型；Stable Audio 3 仅 <US$1M 且需注册；MOSS-SoundEffect 与 ACE-Step 1.5 为零条件首选。

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P1-scenery-atmosphere-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 风景 / 氛围 / 旅拍复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P1-scenery-atmosphere/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- LTX-2.5 许可说明：https://ltx.io/model/license
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- HunyuanVideo 1.5 模型页：https://huggingface.co/tencent/HunyuanVideo-1.5
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（风景 / 氛围 / 旅拍）
> 状态说明：本页已附本地实跑记录与可公开样片/分支（主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 LTX-2.5 vs Wan 2.2 5B A/B 与图像模型分镜对照，P8 另有原创歌曲；2027-01-01 起公开样片不含 H3 镜头）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
