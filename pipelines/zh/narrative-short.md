---
title: "叙事短片：本地 AI 视频管线（P0 实跑基线）"
summary: "以《渡口的灯》50 秒横屏短片为实跑基线，把三幕故事、10 镜 × 5 秒、5 句旁白、零对白从立项推到交付：每一步写清候选、主选、零条件降级、取舍理由与验收证据。"
lang: zh
slug: pipeline-narrative-short
section: pipelines
type: pipeline
pipeline_id: P0
pipeline_order: 0
pipeline_slug: narrative-short
pipeline_group: narrative
pipeline_status: baseline
premium_stack: "LTX-2.5（A 档，<US$10M）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5（MIT）+ FFmpeg。"
zero_stack: "Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg，整条零附加条件。"
budget_stack: "B 档把 LTX 换成 Wan 2.2 5B 720p；C 档用授权图库/静态图 + FFmpeg 运镜 + 本地声音与剪辑。"
license_note: "主片实跑栈登记了 LTX-2.5 附条件条款（合并年营收 <US$10M、不得直接竞争、按要求 AI 披露）；Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）与 faster-whisper 无附加条件；H3 作为同场景 A/B 与原生环境声对照，而非本片主选（无对白叙事）。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-28"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P0 · 叙事短片"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-scenery-atmosphere"]
---
## 先看结论（含适用与不适用）：叙事短片怎么从立项走到交付

叙事短片拼的不是单镜惊艳，而是 50 秒里每一次交接都成立：人物一致、光线连贯、旁白留白、切点落在动作上。本管线以参考机 RTX 5090 Laptop 24GB 实跑过的《渡口的灯》为基线，把“能复现”放在“更花哨”之前。

- **A 档主选（满足条件）**：LTX-2.5（A 档，<US$10M）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5（MIT）+ FFmpeg。
- **零条件降级**：Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg，整条零附加条件。
- **B / C 档路线**：B 档把 LTX 换成 Wan 2.2 5B 720p；C 档用授权图库/静态图 + FFmpeg 运镜 + 本地声音与剪辑。
- **许可与市场提醒**：主片实跑栈登记了 LTX-2.5 附条件条款（合并年营收 <US$10M、不得直接竞争、按要求 AI 披露）；Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）与 faster-whisper 无附加条件；H3 作为同场景 A/B 与原生环境声对照，而非本片主选（无对白叙事）。

**适合**：1–3 分钟、单线人物、少场景、依赖旁白与氛围的叙事短片。**不适合**：需要长对白与口型对戏的内容（转 P4/P5）；需要真实档案或客户证言的内容（转 P2/P10）。**前提**：主选 LTX-2.5 需年营收 <US$10M、不直接竞争并做 AI 披露；不满足就换零条件栈。

## 开工顺序：5 步走到第一条可审片

1. 写下 50 秒规格与交付清单：16:9、1920×1080、24fps、10 镜、5 句旁白、零对白；同时确认发布主体年营收与 AI 披露方式。
2. 先写三幕十拍，再写 5 句旁白；每句用 TTS 试读并压到 5 秒内，朗读不通顺就回炉改字。
3. 用 `timeline.json` 锁定 10 镜 × 5 秒，生成 5 张角色/场景板与 10 张首帧，禁止边生成边改人设。
4. 旁白、配乐、环境床、10 个音效先出齐并过 ASR 回核，再开 06 镜头；每镜至少 2 条 take，抽三帧选优并登记废片率。
5. 按切点硬切 50.000 秒，完成两遍 loudnorm、字幕逐句校对和 7 项 QC，最后打包六件套与许可台账。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（叙事短片）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做叙事短片时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3/Qwen2.5 辅助；硬件/许可表 | 手工 brief + 模板 | Qwen3 8B 补漏 | 50 秒/10 镜/零对白/5 句旁白已跑通；先确认 <$10M、AI 披露；记录基线 |
| 01 故事 | 人工三幕；Qwen3 14B/8B；Qwen2.5 7B | 人工三幕：建置→对抗→余味 | Qwen3 8B 出 3 组节拍备选 | 叙事短片成败在节拍，LLM 只做备选；拍板前做一次朗读时长检查 |
| 02 剧本 | 剧本模板；Qwen3；TTS 试读（Qwen3-TTS 0.6B） | 人工定稿 + Qwen3-TTS 0.6B 试读 | Qwen3 14B 润色旁白 | 5 句旁白全部可 5 秒内读完；已有实跑口径不改 |
| 03 分镜 | 手工 shotlist/timeline；Qwen3 提示词；Qwen2.5 | 10 镜 × 5 秒 `timeline.json` | Qwen3 8B 润色镜头描述 | 每镜写清景别、机位、运动、首尾帧；总时长 50.000 秒校验 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；Z-Image Turbo；FLUX 3 Klein（<$5M）；MOSS-Image | Qwen-Image 2512（5 张参考板 + 10 首帧） | Z-Image Turbo（快速草案）；Qwen-Image-Edit 2511（局部修订） | 现有实跑栈、Apache-2.0、写实/中文语义稳；Uniform 角色板；不选 FLUX 3 除非显存/多参考需求明确 |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3；ACE-Step 1.5；MOSS-SoundEffect；自制；faster-whisper | 旁白 Qwen3-TTS 0.6B（实跑）；配乐 ACE-Step 1.5（MIT）；10 个自制音效；faster-whisper small | 1.7B 提表现力；VoxCPM2 提音质；MOSS 补环境音 | 现有 5 句旁白/两条 50 秒配乐已验证；注意把页面 ACE-Step 许可从 Apache-2.0 改为 MIT |
| 06 镜头生成 | LTX-2.5；Wan 2.2 5B；Kandinsky 6.0；Hunyuan 1.5；LongCat；H3（对白向） | LTX-2.5（A 档，<$10M；25 条 1280×704 take 实跑） | Wan 2.2 5B（零条件/B 档）；Kandinsky 6.0（MIT 带音频） | P0 是横屏视觉叙事+旁白，不靠对白；LTX 光影、连续性与多镜口碑最优；H3 作为同场景 A/B 与原生环境声对照，不设为主选 |
| 07 剪辑 | FFmpeg/脚本；Kdenlive；Shotcut；Blender；Resolve 可选 | FFmpeg + `timeline.json` | Kdenlive 手工微调 | 已实现 10 镜确定性拼接；不引入专有软件依赖 |
| 08 导出 | faster-whisper + 人工字幕；FFmpeg loudnorm；SeedVR2/SeedVR2（可选）；OFL 字体 | FFmpeg 两遍 loudnorm 至 −14 LUFS；SRT；1080p/24fps | SeedVR2 轻度修复（A 档） | 现有 −14.23 LUFS、QC 7/7；字幕逐句人工校对；不加 RIFE 除非有明确帧率需求 |
| 09 交付 | 归档脚本；许可台账；决策记录；SHA-256 | 六件套 + 许可台账 + 成本日志 + 新 `decision-log.csv` | 多语言字幕版 | 保留 LTX 附条件登记与 AI 披露；归入 `09_delivery`；后续模型升级须重跑 |

## 真实样例与案例复盘：怎样判断这条管线做对了

基线案例《渡口的灯》：参考机 24GB 显存跑完 10 站，关键帧 19 个任务执行 157.8 秒、峰值 23,678 MiB；LTX-2.5 出 25 条 take、执行 1,566.1 秒、峰值 23,936 MiB；成片 50.000 秒、−14.23 LUFS、QC 7/7。比如 S03 首轮首帧人物年龄偏小，立即按人设重出，而不是将就进视频。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 角色每镜都在换脸 | 没有角色板，直接逐镜图生视频 | 先做 5 张固定角色/服装/场景板 | 每镜首帧对板检查，不合格不进 06 |
| 旁白念不完或气口太赶 | 先写满纸面稿，没做 TTS 试读 | 按 5 秒上限删字并重录 | 把旁白时长写进 timeline 再剪 |
| 成片偏暗、平台压缩后噪点重 | 只做了单遍响度或高码率母版未审 | 用 −14 LUFS 基准与两遍 loudnorm | 导出前做黑帧/冻帧/响度 QC |

## 验收清单

- [ ] 10 镜总时长准确落在 50.000 秒
- [ ] 角色板、服装、道具在 10 镜中一致
- [ ] 5 句旁白经 ASR 回核全部可识别
- [ ] 成片 −14 LUFS 左右、无削波、无黑帧冻帧
- [ ] 许可台账写明 LTX-2.5 条件、AI 披露与替换路径
- [ ] 交付包内含 final.mp4、SRT、封面、QC、台账与源工程

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做叙事短片时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：叙事短片：本地 AI 视频管线（P0 实跑基线）。
- **参考与素材**：叙事短片要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg，整条零附加条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；叙事短片先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`narrative-short/brief.md`、`narrative-short/prompts.csv`、`narrative-short/audio/`、`narrative-short/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 叙事短片的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | LTX-2.5（A 档，<US$10M）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5（MIT）+ FFmpeg。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg，整条零附加条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档把 LTX 换成 Wan 2.2 5B 720p；C 档用授权图库/静态图 + FFmpeg 运镜 + 本地声音与剪辑。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：主片实跑栈登记了 LTX-2.5 附条件条款（合并年营收 <US$10M、不得直接竞争、按要求 AI 披露）；Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）与 faster-whisper 无附加条件；H3 作为同场景 A/B 与原生环境声对照，而非本片主选（无对白叙事）。

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P0-narrative-short-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 叙事短片复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P0-narrative-short/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- LTX-2.5 许可说明：https://ltx.io/model/license
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（叙事短片）
> 状态说明：本页基于参考机（RTX 5090 Laptop 24GB）2026-12-27 整片实跑记录整理，实测数字来自 Studio 实跑日志；后续模型或许可变化时须重测并更新 `last_verified`。
