---
title: "动态图形 / 抽象概念 / LOOP：本地 AI 视频管线（P12）"
summary: "最省算力也最可控的管线：SVG/Inkscape + Blender + FFmpeg 做骨架，文字、数字、Logo 永不被模型改形；AI 只提供纹理、RGBA 设计元素与氛围底图。"
lang: zh
slug: pipeline-motion-graphics-loop
section: pipelines
type: pipeline
pipeline_id: P12
pipeline_order: 12
pipeline_slug: motion-graphics-loop
pipeline_group: music
pipeline_status: evidence
premium_stack: "Inkscape/SVG + Blender + FFmpeg + Qwen-Image 2512（MIT RGBA 元素）+ Qwen-Image 2512 纹理 + ACE-Step 1.5（MIT）节奏配乐。"
zero_stack: "Inkscape/SVG + Blender + FFmpeg + Qwen-Image 2512 纹理 + ACE-Step 1.5；全程零附加条件，C 档可完成。"
budget_stack: "B/C 档就是主路线：Blender EEVEE 渲染 + FFmpeg 合成；可选 Z-Image Turbo 草图或 MOSS-Image 版式探索，不进入最终文字。"
license_note: "Qwen-Image 2512（MIT）、Qwen-Image 2512（Apache-2.0）、ACE-Step 1.5（MIT）、Inkscape（GPL 工具）、Blender（GPL 工具）都可商用；Stable Audio 3 仅 <US$1M 且需注册；品牌字体必须 OFL 或已购授权。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P12 · 动态图形 / 抽象概念 / LOOP"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-photo-memoir","ai.pipeline-game-tech-trailer"]
---
## 先看结论（含适用与不适用）：动态图形 / 抽象概念 / LOOP怎么从立项走到交付

动态图形的价值在精确：字要对、线要直、品牌色要准、LOOP 首尾要无缝。这里不依赖视频扩散模型，Inkscape/SVG + Blender + FFmpeg 就能在 C 档电脑上做出出版级图形片；AI 只负责生成 2D 纹理、透明元素或背景氛围。

- **A 档主选（满足条件）**：Inkscape/SVG + Blender + FFmpeg + Qwen-Image 2512（MIT RGBA 元素）+ Qwen-Image 2512 纹理 + ACE-Step 1.5（MIT）节奏配乐。
- **零条件降级**：Inkscape/SVG + Blender + FFmpeg + Qwen-Image 2512 纹理 + ACE-Step 1.5；全程零附加条件，C 档可完成。
- **B / C 档路线**：B/C 档就是主路线：Blender EEVEE 渲染 + FFmpeg 合成；可选 Z-Image Turbo 草图或 MOSS-Image 版式探索，不进入最终文字。
- **许可与市场提醒**：Qwen-Image 2512（MIT）、Qwen-Image 2512（Apache-2.0）、ACE-Step 1.5（MIT）、Inkscape（GPL 工具）、Blender（GPL 工具）都可商用；Stable Audio 3 仅 <US$1M 且需注册；品牌字体必须 OFL 或已购授权。

**适合**：品牌 LOOP 背景、数据/概念解释动画、片头包装、活动大屏、网页 Hero 循环背景、抽象概念片。**不适合**：需要真实人物表演或实景叙事的内容（转 P0/P4）；必须由 AI 生成复杂 3D 角色动画的片子（转 P7）。**前提**：文字、数字、Logo、图表必须矢量或后期排版；片头/品牌字体须有授权（优先 OFL）。

## 开工顺序：5 步走到第一条可审片

1. 先定用途与屏幕：舞台/LED/手机/网页、比例、帧率、时长、是否无缝循环、安全区、品牌色值与授权字体。
2. 写一个视觉母题与三段节奏（入场/展开/收束）；LOOP 片先画首尾同帧，再做中间变化。
3. 用 SVG/Inkscape 和 Blender 搭骨架，先做黑白构图与关键帧视觉板；AI 只生成纹理、RGBA 元素与背景。
4. Blender 动画渲染 + FFmpeg 合成；循环片对比首帧/尾帧像素差，检查闪烁、掉帧、安全区与各比例重排。
5. 文字/数字/单位/Logo 逐字校对，品牌色值取样核验；输出多比例与透明通道版本，保留 SVG/Blender 源文件。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（动态图形 / 抽象概念 / LOOP）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做动态图形 / 抽象概念 / LOOP时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；屏幕/比例/循环/品牌规范表；许可表 | 手工：用途/屏幕比例/循环时长/安全区/品牌色与字体 | Qwen3 8B 查漏 | 先确认播放屏（舞台/LED/手机/网页）与安全区/帧率/是否无缝循环；定色板与字体授权 |
| 01 故事 | 人工概念母题；Qwen3 14B/8B；Qwen2.5 | 人工：一个视觉母题 + 3 段节奏（入场/展开/收束） | Qwen3 14B 提供概念备选 | 抽象片也要有“起承转合”；先画最强一帧（key visual）；循环片首尾同帧 |
| 02 剧本 | 图形节奏脚本；Qwen3；Qwen2.5 | 手工：时间码→图形动作/文字/声音提示 | Qwen3 8B 润色 | 用时间码写动作；字/数字/公式必须列出准确文本，不让模型代写 |
| 03 分镜 | 关键帧视觉板；Qwen3；Qwen2.5 | 手工 3–5 张关键帧 + 节奏条 | Qwen3 8B 补说明 | 图形/字号/安全区先在 SVG/Blender 画；先做黑白构图再上色；循环片做首尾对照 |
| 04 关键帧 | Inkscape/SVG；Blender；Qwen-Image 2512-0.2-Design（MIT，RGBA）；MOSS-Image（Apache，版式）；Qwen-Image 2512（纹理/背景）；Z-Image Turbo（草图） | Inkscape/SVG 矢量 + Blender 3D 为骨架；Qwen-Image 2512 做 RGBA 设计元素/纹理 | MOSS-Image 版式草图；Qwen-Image 2512 生成背景纹理；不用生成模型出最终文字 | 图形/文字精确可控是第一位；AI 只做纹理/透明素材/背景；字体用 OFL 或已授权；矢量源文件保留 |
| 05 声音 | ACE-Step 1.5；Stable Audio 3（<$1M）；MOSS-SoundEffect；自制/FFmpeg 合成 | ACE-Step 1.5 节奏配乐（MIT）或 MOSS-SoundEffect 点声；精确到帧用自制/FFmpeg | Stable Audio 3（<$1M 且注册）氛围 | 循环片音效也要首尾对齐；节奏点与图形脉冲一致；不堆噪 |
| 06 镜头生成 | 不依赖视频扩散模型；Blender；FFmpeg；SVG/CSS/WebGL（可选）；Qwen-Image 仅纹理/背景 | Blender + FFmpeg + SVG 精确合成 | 可选 Qwen-Image/Z-Image 生成 2D 纹理再合成 | 这条管线最省算力、C 档可做；文字/线条/Logo 永不被模型改形；循环接缝用首尾同帧+音频对齐 |
| 07 剪辑 | FFmpeg；Blender；Inkscape；可选 Kdenlive | Blender 动画渲染 + FFmpeg 拼接/循环验证 | Kdenlive 合成 | 检查循环接缝（首尾帧 diff）、闪烁、掉帧；不同比例重排版而非裁切 |
| 08 导出 | FFmpeg；Inkscape 字/数据；OFL 字体；可选 SeedVR2（纹理放大） | FFmpeg 输出多比例/多版本（含透明通道如平台需要） | SeedVR2 放大背景纹理 | 文字/数字/单位/Logo 0 错；品牌色值准确；安全区不压边；循环片导出完整周期 |
| 09 交付 | 归档脚本；SVG/Blender 源文件；品牌规范；许可台账；decision-log | 六件套 + 源文件 + 色板/字体清单 + 循环检测报告 | 静态海报版 | 源文件可改；字体/图片/纹理许可入账；不交付带水印/未授权素材 |

## 真实样例与案例复盘：怎样判断这条管线做对了

比如一条 12 秒无缝品牌 LOOP：Blender 生成 3 层抽象玻璃环，SVG 做中心 Logo 与 4 个关键词，ACE-Step 1.5 做 120 BPM 电子脉冲；首帧与尾帧像素差为 0，色彩取样与品牌色 #1D4ED8 误差 ΔE < 2；输出 16:9、9:16、1:1 与透明 WebM 四个版本，源文件一并交付。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| LOOP 接缝跳一下 | 首尾帧不是同一状态或音频没对齐 | 回到首尾同帧设计，音频首尾做同相位/淡出淡入 | 逐帧对比接缝并重新渲染完整周期 |
| 文字/Logo 被模型改形或糊掉 | 把最终文字交给图像模型生成 | 文字与 Logo 全部改 SVG/Blender 叠加 | 逐字校对安全区与品牌色 |
| 竖屏版直接裁横屏，主体被切 | 只做了一套 16:9 构图 | 按 9:16 与 1:1 重新排版关键元素 | 检查安全区与字幕/Logo 留白 |

## 验收清单

- [ ] 文字/数字/单位/Logo 零错字、无模型变形
- [ ] 循环片首尾帧一致、接缝无跳变、音频对齐
- [ ] 品牌色值取样正确、字体授权齐全
- [ ] 不同比例重新排版而非硬裁切
- [ ] 无闪烁、无掉帧、安全区完整
- [ ] 交付含 SVG/Blender 源文件、色板与字表、循环检测报告

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做动态图形 / 抽象概念 / LOOP时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：动态图形 / 抽象概念 / LOOP：本地 AI 视频管线（P12）。
- **参考与素材**：动态图形 / 抽象概念 / LOOP要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Inkscape/SVG + Blender + FFmpeg + Qwen-Image 2512 纹理 + ACE-Step 1.5；全程零附加条件，C 档可完成。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；动态图形 / 抽象概念 / LOOP先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`motion-graphics-loop/brief.md`、`motion-graphics-loop/prompts.csv`、`motion-graphics-loop/audio/`、`motion-graphics-loop/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 动态图形 / 抽象概念 / LOOP的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | Inkscape/SVG + Blender + FFmpeg + Qwen-Image 2512（MIT RGBA 元素）+ Qwen-Image 2512 纹理 + ACE-Step 1.5（MIT）节奏配乐。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Inkscape/SVG + Blender + FFmpeg + Qwen-Image 2512 纹理 + ACE-Step 1.5；全程零附加条件，C 档可完成。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B/C 档就是主路线：Blender EEVEE 渲染 + FFmpeg 合成；可选 Z-Image Turbo 草图或 MOSS-Image 版式探索，不进入最终文字。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：Qwen-Image 2512（MIT）、Qwen-Image 2512（Apache-2.0）、ACE-Step 1.5（MIT）、Inkscape（GPL 工具）、Blender（GPL 工具）都可商用；Stable Audio 3 仅 <US$1M 且需注册；品牌字体必须 OFL 或已购授权。

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P12-motion-graphics-loop-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 动态图形 / 抽象概念 / LOOP复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P12-motion-graphics-loop/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- Qwen-Image 2512 模型页：https://huggingface.co/MingLab/Qwen-Image 2512-0.2
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- Blender 官方网站：https://www.blender.org/
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（动态图形 / 抽象概念 / LOOP）
> 状态说明：本页已附本地实跑记录与可公开样片/分支（主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 LTX-2.5 vs Wan 2.2 5B A/B 与图像模型分镜对照，P8 另有原创歌曲；2027-01-01 起公开样片不含 H3 镜头）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
