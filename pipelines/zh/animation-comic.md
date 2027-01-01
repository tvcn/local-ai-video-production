---
title: "动画短片 / 动态漫画：本地 AI 视频管线（P7）"
summary: "有限动画优先：用统一画风圣经、Qwen-Image-Layered 分层、Blender 2.5D 视差与少量 Wan 2.2 5B 低运动，避免线条沸腾、融脸与全身动作失控。"
lang: zh
slug: pipeline-animation-comic
section: pipelines
type: pipeline
pipeline_id: P7
pipeline_order: 7
pipeline_slug: animation-comic
pipeline_group: family
pipeline_status: evidence
premium_stack: "Qwen-Image 2512/Edit 2511 角色板 + Qwen-Image-Layered 分层 + Blender 2.5D 合成 + Wan 2.2 5B 局部动效 + Qwen3-TTS + ACE-Step 1.5。"
zero_stack: "Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5，全程零附加条件。"
budget_stack: "B 档：Z-Image Base + 风格 LoRA、Qwen-Image-Layered、Wan 2.2 5B；可选 FLUX 3 Klein（仅 <US$5M）做多参考。C 档：纯 SVG/Blender 2D 动态图形 + 后期口型帧。"
license_note: "Qwen-Image 系列、Z-Image、Wan 2.2 5B、ACE-Step 1.5（MIT）均为零条件；FLUX 3 Klein 需 <US$5M 与 AI 披露；LTX 需 <US$10M。角色音色需授权，配乐/音效不得使用未授权动画原声。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P7 · 动画短片 / 动态漫画"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-kids-storybook","ai.pipeline-music-video"]
---
## 先看结论（含适用与不适用）：动画短片 / 动态漫画怎么从立项走到交付

动画短片最怕两件事：线条一直沸腾、角色转身就融脸。最稳的本地路线不是让视频模型硬演全身动作，而是用有限动画思维：角色分层、表情换板、局部动效和 Blender 视差；只在氛围镜头和关键动作上借力 AI。

- **A 档主选（满足条件）**：Qwen-Image 2512/Edit 2511 角色板 + Qwen-Image-Layered 分层 + Blender 2.5D 合成 + Wan 2.2 5B 局部动效 + Qwen3-TTS + ACE-Step 1.5。
- **零条件降级**：Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5，全程零附加条件。
- **B / C 档路线**：B 档：Z-Image Base + 风格 LoRA、Qwen-Image-Layered、Wan 2.2 5B；可选 FLUX 3 Klein（仅 <US$5M）做多参考。C 档：纯 SVG/Blender 2D 动态图形 + 后期口型帧。
- **许可与市场提醒**：Qwen-Image 系列、Z-Image、Wan 2.2 5B、ACE-Step 1.5（MIT）均为零条件；FLUX 3 Klein 需 <US$5M 与 AI 披露；LTX 需 <US$10M。角色音色需授权，配乐/音效不得使用未授权动画原声。

**适合**：2–5 分钟风格化动画短片、动态漫画、绘本动画、角色对白短剧和社媒动画连载。**不适合**：长镜头复杂打斗、写实三维角色绑定、需要口型逐帧精修的商业 TVC（转 P3/P5 或传统 3D 流程）。**前提**：先确定“有限动画”边界，不承诺全 AI 长动作；不抄袭未授权画风或既有 IP。

## 开工顺序：5 步走到第一条可审片

1. 定制作方式（全 AI 动画 / 分层 2.5D 动态漫画 / 有限动画）与画风圣经：线条、色板、角色比例、背景笔触。
2. 写短台词和动作说明，每个动作写清“起始姿态→结束姿态”，不要写无法生成的复杂连续动作。
3. 按漫画格/镜头画分镜，并标出前景、角色、背景三层；口型只标关键句。
4. 用同一模型与风格 LoRA 出角色锚点和表情板，再用 Qwen-Image-Layered 分层；镜头以 Blender 视差、局部动效和低运动 I2V 为主。
5. 合成时逐镜检查线条是否抖动、脸是否融、手指数量、颜色是否漂移；统一描线/纹理后输出并保留分层工程。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（动画短片 / 动态漫画）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做动画短片 / 动态漫画时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；风格圣经模板；许可表 | 手工：风格/制作方式（全 AI 动画 vs 2.5D 动态漫画 vs 有限动画） | Qwen3 8B 查漏 | 先定“有限动画”策略，别承诺全身复杂动作；先定风格关键词/线条/色板 |
| 01 故事 | 人工/分镜驱动；Qwen3；Qwen2.5 | 人工：设定→冲突/目标→动作升级→反转/笑点→收束 | Qwen3 14B 备选桥段 | 动画靠视觉动作与节奏，不靠长台词；先想清关键动作是否可生成 |
| 02 剧本 | 对白/旁白模板；Qwen3；Qwen3-TTS 试读 | 人工对白/旁白 + 分镜动作说明 | Qwen3 8B 润色 | 台词短；动作描述写“起始→结束”状态；口型只做关键句 |
| 03 分镜 | 漫画格/镜头表；Qwen3；Qwen2.5 | 手工：每格/每镜一个动作，标注分层/视差/口型 | Qwen3 8B 润色 | 画面层次（前景/角色/背景）先设计；转场用形状/动作匹配；避免复杂透视大动作 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；Qwen-Image-Layered；Z-Image Base/Turbo；MOSS-Image；Qwen-Image 2512（设计元素）；FLUX 3 Klein（<$5M） | Qwen-Image 2512 角色/场景风格锚点 + Qwen-Image-Edit 2511 多表情/多角度 + Qwen-Image-Layered 分层 | Z-Image Base + 风格 LoRA；Qwen-Image 2512（RGBA 设计元素）；MOSS-Image 版式 | 风格一致性 = 同一模型/同一 LoRA/同一色板/同一参考；用分层给 2.5D 动画做素材；不混用写实模型 |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3；ACE-Step 1.5；MOSS-SoundEffect；faster-whisper/Qwen3-ASR | Qwen3-TTS CustomVoice/授权角色音；ACE-Step 1.5 配乐；MOSS 拟音（脚步/风/魔法等） | VoxCPM2（多语言/48kHz）；CosyVoice 3 英文；CosyVoice 3 方言 | 动画声音可夸张但要有层次；口型只对关键帧；配乐段落服务动作 |
| 06 镜头生成 | Wan 2.2 5B（I2V 低运动）；Wan 2.2 Animate-2-14B；LTX-2.5；Kandinsky 6.0；Wan 2.2 S2V；H3（备选） | Qwen-Image-Layered/Wan 2.2 5B + Blender 分层视差/局部动效（有限动画） | Wan Animate-2-14B（动作参考，A 高配）；LTX-2.5（氛围镜头）；Kandinsky 6.0（口型/MIT） | 动画最怕线条沸腾/融脸；有限动画+分层运镜比硬做全身动作更稳；复杂动作改为关键帧/角色板+手动合成 |
| 07 剪辑 | Blender；FFmpeg；Kdenlive/Shotcut | Blender 2.5D/图形合成 + FFmpeg 组装 | Kdenlive 精剪 | 分层视差/局部动效/口型帧；镜头时长按动画节奏；保持画风/线条/颜色全片一致 |
| 08 导出 | faster-whisper；FFmpeg loudnorm；Real-CUGAN（动画放大）；RIFE（可选）；Inkscape 字卡；OFL 字体 | FFmpeg 统一色彩/帧率 + 字幕；1080p | Real-CUGAN 放大；RIFE 补帧 | 检查线条抖动/融脸/多指/颜色漂移；字幕对比清晰；统一描线/纹理 |
| 09 交付 | 归档脚本；风格圣经；分层源文件；许可台账；decision-log | 六件套 + 角色板/分层文件/动作说明 + 工程文件 | 多语言/竖屏版 | 源文件（PSD/分层 PNG/Blender 工程）随交付；记录 AI 动画范围；不抄未授权画风/IP |

## 真实样例与案例复盘：怎样判断这条管线做对了

比如 2 分 30 秒动态漫画《最后一班车》：3 个角色、5 个场景、36 格/镜。Qwen-Image 2512 出角色锚点 8 张，Qwen-Image-Edit 2511 统一 6 种表情，Qwen-Image-Layered 拆出前景/角色/背景三层；Blender 做 8–12 层视差，Wan 2.2 5B 只做 6 个氛围镜头；线条沸腾镜全部退回静态分层，不让模型硬修脸。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 线条一直沸腾、脸越生成越不像 | 用视频模型重绘整张角色图 | 改回分层静态角色 + 局部动效/视差 | 只有背景和无脸局部允许交给 I2V |
| 角色转身后手指数目不对 | 让模型生成复杂全身转动 | 改成换角度角色板或剪影/切镜 | 关键动作改用 Blender 2D 绑定完成 |
| 全片画风像三部片子拼起来 | 混用写实与卡通模型、缺少固定色板 | 锁定一个基础模型 + 同一 LoRA + 同一色板 | 重做锚点板并逐镜替换漂移镜头 |

## 验收清单

- [ ] 画风圣经固定：同一模型、LoRA、色板与描线
- [ ] 无持续线条沸腾、融脸、多指
- [ ] 分层源文件（前景/角色/背景）齐全可改
- [ ] 口型只出现在关键句且与音轨同步
- [ ] 镜头节奏服务动作，不靠频繁转场
- [ ] 角色/音乐/画风授权明确，不抄现有 IP

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做动画短片 / 动态漫画时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：动画短片 / 动态漫画：本地 AI 视频管线（P7）。
- **参考与素材**：动画短片 / 动态漫画要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5，全程零附加条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；动画短片 / 动态漫画先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`animation-comic/brief.md`、`animation-comic/prompts.csv`、`animation-comic/audio/`、`animation-comic/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 动画短片 / 动态漫画的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | Qwen-Image 2512/Edit 2511 角色板 + Qwen-Image-Layered 分层 + Blender 2.5D 合成 + Wan 2.2 5B 局部动效 + Qwen3-TTS + ACE-Step 1.5。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5，全程零附加条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档：Z-Image Base + 风格 LoRA、Qwen-Image-Layered、Wan 2.2 5B；可选 FLUX 3 Klein（仅 <US$5M）做多参考。C 档：纯 SVG/Blender 2D 动态图形 + 后期口型帧。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：Qwen-Image 系列、Z-Image、Wan 2.2 5B、ACE-Step 1.5（MIT）均为零条件；FLUX 3 Klein 需 <US$5M 与 AI 披露；LTX 需 <US$10M。角色音色需授权，配乐/音效不得使用未授权动画原声。

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P7-animation-comic-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 动画短片 / 动态漫画复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P7-animation-comic/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- FLUX 3 Klein 说明：https://bfl.ai/blog/flux-3-image-klein/
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（动画短片 / 动态漫画）
> 状态说明：本页已附本地实跑记录与可公开样片/分支（主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 LTX-2.5 vs Wan 2.2 5B A/B 与图像模型分镜对照，P8 另有原创歌曲；2027-01-01 起公开样片不含 H3 镜头）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
