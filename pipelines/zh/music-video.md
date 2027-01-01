---
title: "MV / 音乐视觉：本地 AI 视频管线（P8）"
summary: "音乐与画面全部本地自生成：演唱歌曲用 ① ACE-Step 1.5 XL Turbo、② MiniMax Music 3、③ ACE Music V1 Flash 三模型同词曲各生成候选供对比（P8 有人声三模型；Stable Audio 3 Medium 仅做无人声，不参与人声）；随后用 Qwen3-ForcedAligner 0.6B（已装本机实测：旁白/念白有效，48 秒演唱人声退化，成片回退 5 段歌词块并如实标注）、Qwen-Image 2512/Edit 2511 定视觉、LTX-2.5 或零条件栈按拍点生成镜头，FFmpeg 完成卡点剪辑与中英字幕；不依赖现成 MV 或外部授权歌曲。"
lang: zh
slug: pipeline-music-video
section: pipelines
type: pipeline
pipeline_id: P8
pipeline_order: 8
pipeline_slug: music-video
pipeline_group: music
pipeline_status: evidence
premium_stack: "氛围/概念向（公开成片首选）：ACE-Step 1.5 XL（MIT 原创歌曲）+ Qwen3-ForcedAligner + Qwen-Image 2512/Edit 2511 + LTX-2.5（A 档，<US$10M，全球无地域排除）+ FFmpeg 卡点；**有人声歌曲先按 ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash 三模型同词曲对比选曲**（见 `/models/audio/`），纯器乐分支导流 P23 四模型（含 Stable Audio 3 Medium）；表演/对口型路线见工位 06 的市场分流。"
zero_stack: "Wan 2.2 5B + Kandinsky 6.0（MIT 音画/口型）+ Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner，零地域与营收条件。"
budget_stack: "B 档：Wan 2.2 5B 720p + Kandinsky 6.0 + ACE-Step 1.5 生成的原创歌曲对齐；C 档：歌词排版动画 + Qwen-Image 静态主视觉 + FFmpeg 卡点，完全不用视频扩散。"
license_note: "成片词曲、编曲、人声均由本地模型生成：ACE-Step 1.5 为 MIT（唯一可进 CC BY 4.0 免费素材包的模型）；HeartMuLa 3B 为 Apache-2.0，Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS 为 Apache-2.0；MiniMax Music 3 需 <US$20M 并显著显示 “MiniMax-Music3” 与 AI 标识；ACE Music V1 Flash 需 <US$500K、展示 ACE Music 并链接 https://acemusic.ai、不得做在线生成主服务；Stable Audio 3 Medium 仅做无人声纯器乐（<US$1M、注册并展示 Powered by Stability AI），不参与人声对比且不进免费素材包；H3 需 <US$20M、非美欧英韩、署名；LTX 需 <US$10M 与非竞争；公开站点成片优先用全球可用的 LTX-2.5 或零条件栈，逐项写入许可台账。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P8 · MV / 音乐视觉"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-animation-comic","ai.pipeline-explainer-tutorial"]
---
## 先看结论（含适用与不适用）：MV / 音乐视觉怎么从立项走到交付

MV 不是给歌随便配空镜，而是自己写歌、自己生成画面，用画面重述歌曲结构：主歌铺陈、预副歌蓄力、副歌给记忆点。先拆 BPM 与段落，再决定视觉母题；从歌词、曲风、编曲、演唱到镜头、剪辑、字幕、混音全链路本地完成，不接入现成 MV，也不使用来路不明的外部音轨。

- **A 档主选（满足条件）**：氛围/概念向（公开成片首选）：ACE-Step 1.5 XL（MIT 原创歌曲）+ Qwen3-ForcedAligner + Qwen-Image 2512/Edit 2511 + LTX-2.5（A 档，<US$10M，全球无地域排除）+ FFmpeg 卡点；**有人声歌曲先按 ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash 三模型同词曲对比选曲**（见 `/models/audio/`），纯器乐分支导流 P23 四模型（含 Stable Audio 3 Medium）；表演/对口型路线见工位 06 的市场分流。
- **零条件降级**：Wan 2.2 5B + Kandinsky 6.0（MIT 音画/口型）+ Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner，零地域与营收条件。
- **B / C 档路线**：B 档：Wan 2.2 5B 720p + Kandinsky 6.0 + ACE-Step 1.5 生成的原创歌曲对齐；C 档：歌词排版动画 + Qwen-Image 静态主视觉 + FFmpeg 卡点，完全不用视频扩散。
- **许可与市场提醒**：成片词曲、编曲、人声均由本地模型生成：ACE-Step 1.5 为 MIT（唯一可进 CC BY 4.0 免费素材包的模型）；HeartMuLa 3B 为 Apache-2.0，Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS 为 Apache-2.0；MiniMax Music 3 需 <US$20M 并显著显示 “MiniMax-Music3” 与 AI 标识；ACE Music V1 Flash 需 <US$500K、展示 ACE Music 并链接 https://acemusic.ai、不得做在线生成主服务；Stable Audio 3 Medium 仅做无人声纯器乐（<US$1M、注册并展示 Powered by Stability AI），不参与人声对比且不进免费素材包；H3 需 <US$20M、非美欧英韩、署名；LTX 需 <US$10M 与非竞争；公开站点成片优先用全球可用的 LTX-2.5 或零条件栈，逐项写入许可台账。

**适合**：原创歌曲 MV、歌词视觉、纯音乐概念片、演奏/对唱表演视觉（表演用本地生成角色，不克隆真人）。**不适合**：未确认词曲/录音/演唱授权的翻唱、采样或商用曲库歌曲；精确复刻某支现成 MV。**前提**：词曲/编曲/人声均由本地模型生成并有生成记录；H3 表演镜头在非美欧英韩限定发行路线（全球公开页不使用）（不向美欧英韩定向发行）、<US$20M、署名时使用；双旗舰按工位取舍：氛围/概念用 LTX-2.5，表演/对口型用 H3（<US$20M、署名）；定向美欧英韩时改用 LTX-2.5 或零条件栈。

## 开工顺序：5 步走到第一条可审片

1. 先定原创歌曲与视觉概念：写主题、曲风、歌词、BPM 与自然时长/画幅；列出本地生成模型和许可台账，不找现成 MV 或外部歌曲。
2. 演唱歌曲用 ACE-Step 1.5 XL Turbo / MiniMax Music 3 / ACE Music V1 Flash 三模型在同一份原创歌词与同一 seed 列表上各跑至少 3 个候选，按 `/models/audio/` 的 AI 多维检测 + 规则评分逐 brief 选曲，保留分轨、提示词与随机种子；旁白/念白用 Qwen3-ForcedAligner 0.6B 量语音跨度；演唱歌词本机实测该对齐器退化，改用段落块或人工听点，不宣称词级 0.2 秒。
3. 听歌拆段并写视觉母题：intro、verse、pre-chorus、chorus、bridge、outro，各段一个画面升级点；分镜标 BPM 与拍点，主歌 2–4 秒/镜、副歌 1–3 秒/镜。
4. 先用 Qwen-Image 2512/Edit 2511 做 5 张主视觉与 6–10 张角色/歌手参考；氛围/剧情向用 LTX-2.5，表演/对口型用 H3（仅限非美欧英韩限定发行（全球公开页不使用），<US$20M、署名）；零条件路线用 Kandinsky/Wan。
5. FFmpeg 按拍点切片并混音，副歌前留一拍呼吸；歌词零错字、旁白字幕误差 ≤0.3 秒；演唱歌词按段落块或人工听点并如实标注；输出横屏 master、竖屏 9:16 与中英歌词版，归档生成记录与许可台账。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（MV / 音乐视觉）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做MV / 音乐视觉时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；原创歌曲设定表；生成记录/许可表；逐段听歌拆解表 | 手工：主题/曲风/歌词方向/自然时长/画幅 + 目标市场 + 本地模型清单 | Qwen3 8B 查漏 | 从原创歌曲开始，不找现成 MV 或外部歌曲；先核对各模型许可条件（营收/地域/署名/AI 披露）；确认是否同时出竖版/中英歌词版 |
| 01 故事 | 人工听歌拆段；Qwen3 14B/8B；Qwen2.5 | 人工：intro→verse→pre-chorus→chorus→bridge→outro + 每段视觉母题 | Qwen3 8B 生成 3 套概念 | 先听副歌定记忆点，再写主歌推进；不是“配画面”而是“用画面重述自己写的歌” |
| 02 剧本 | 歌词/概念脚本模板；ACE-Step 1.5/XL 生成原创歌曲；Qwen3；Qwen3-ForcedAligner | 原创歌词 + ACE-Step 1.5 XL（MIT）本地生成整首歌/分轨 + 人工视觉脚本 + Qwen3-ForcedAligner 0.6B（旁白实测；演唱退化回退段落块）| HeartMuLa 3B；MiniMax Music 3（<$20M 且署名）；Qwen3 8B 润色 | 歌词按拍点写，歌曲与分轨本地生成并保存提示词/种子/生成记录；旁白字幕误差≤0.3 秒；演唱段落块如实标注；不使用外部词曲/音轨 |
| 03 分镜 | 卡拍 shotlist；Qwen3；Qwen2.5 | 手工：主歌 2–4 秒/镜、副歌 1–3 秒/镜、间奏风格化蒙太奇 | Qwen3 8B 润色 | 标记 BPM/拍点/切点；副歌镜头规模/光影升级；同一角色/服装/色调编号 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；FLUX 3 Klein（<$5M）；MiniMax-H3-Image（非美欧英韩限定地区）；Z-Image Turbo；MOSS-Image | Qwen-Image 2512 主视觉/角色板 + Qwen-Image-Edit 2511 统一形象 | FLUX 3 Klein（<$5M，多参考）；H3-Image（非美欧英韩限定地区/高配）；Z-Image Turbo 草图 | 视觉统一优先；先做 5 张主视觉+歌手/角色 6–10 张参考；不抄袭现成 MV 镜头/明星肖像 |
| 05 声音 | ACE-Step 1.5/XL；MiniMax Music 3（<$20M）；ACE Music V1 Flash（<$500K）；Stable Audio 3 Medium（仅无人声器乐，<$1M）；HeartMuLa 3B；MOSS-SoundEffect；Qwen3-ASR/ForcedAligner；Qwen3-TTS（少量念白） | **全原创**：ACE-Step 1.5 XL（MIT）生成本地原创歌曲与分轨；有人声歌曲用 ACE-Step 1.5 XL Turbo / MiniMax Music 3 / ACE Music V1 Flash 三模型同词曲生成候选对比；音效 MOSS/自制；旁白/念白用 ForcedAligner 量跨度 | HeartMuLa 3B（Apache-2.0）；MiniMax Music 3 或 ACE Music V1 Flash（满足条件且要整歌）；Qwen3-TTS 少量念白 | 不要外部授权歌曲；歌曲、人声、伴奏全部本地生成并留存提示词/种子/分轨；三模型同词曲跑 3 seed 对比（见 `/models/audio/`），Stable Audio 3 Medium 仅无人声；必须留生成记录与许可台账 |
| 06 镜头生成 | LTX-2.5；MiniMax H3；Kandinsky 6.0；Wan 2.2 5B；LongCat-Video；Ovi；Wan 2.2 S2V（表演对口型） | **氛围/概念向主选**：LTX-2.5（A，<$10M，全球无地域排除）；**表演/对口型主选**：MiniMax H3（<$20M、仅限非美欧英韩限定发行（全球公开页不使用）、署名） | Kandinsky 6.0（MIT 音画/口型）；Wan 2.2 5B（零条件/B）；LongCat-Video（MIT 长镜高配）；Ovi（Apache 音画备选） | 双旗舰按工位取舍：氛围/概念用 LTX-2.5，人物对唱/口型表演用 H3（<US$20M、署名）；定向美欧英韩发行时改用 LTX-2.5 或零条件栈；无对白表演镜头不要硬上口型模型；全片画面本地生成，不混用现成 MV 镜头 |
| 07 剪辑 | FFmpeg；DaVinci Resolve 可选（调色，非默认）；Kdenlive/Shotcut；Blender（可选） | FFmpeg 按拍点切片 + 本地生成原创歌曲/分轨对齐混音 | Resolve 调色（可选）；Kdenlive 精剪 | 镜头切点落在拍点/重音；副歌前留一拍呼吸；全片色板统一；不遮人声；只使用本地生成音乐 |
| 08 导出 | Qwen3-ForcedAligner 0.6B（旁白实测）；FFmpeg loudnorm；SeedVR2；OFL 字体 | FFmpeg 中英歌词字幕 + 调色 + 响度；出 master 横屏 + 竖屏 9:16 + 歌词版 | Qwen3-ASR 歌词核对；SeedVR2 清晰化 | 歌词零错字；旁白字幕对齐，演唱段落块如实标注；竖屏重构而非直接裁切；封面用主视觉；标注 AI 生成音乐与画面 |
| 09 交付 | 归档脚本；生成记录/分轨/提示词/种子；许可台账；decision-log | 六件套 + 原创歌曲分轨 + 生成记录 + 歌词时间码 + 主视觉/角色板 + 中英多版本 | 多语言字幕版 | **不使用/不处理外部现成 MV**；按本表逐工位回填“实选/落选/原因/实测”，归档歌曲与画面的生成记录、许可条件和 AI 披露 |

## 真实样例与案例复盘：怎样判断这条管线做对了

本管线已实跑原创 dream-pop 样例《末班电车》：ACE-Step 1.5 XL 用本地原创词曲（雨夜末班电车与城市微光）生成 34 秒整首歌（MIT），Qwen-Image 2512 生成 1280×720 雨夜车窗锚点；LTX-2.5（雨夜氛围主选）与零条件 Wan 2.2 5B 在同一锚点与同一 brief 下各出 5 秒镜头（2027-01-01 重跑替换原 MiniMax H3 对照）。当前上线的标准样片为 16.8 秒证据剪辑（标题 2.4s + 两条 4.8s 镜头 + 锚点静帧 2.6s + 片尾 2.2s，中英旁白/字幕与原创歌曲节选），另有 English cut、路线对照、竖屏 9:16 与零条件栈四个分支；48 秒完整版 MV《末班电车》为 3.5 秒片头卡 + 8 条 5 秒镜头（全部 LTX-2.5，F4/F6 于 2027-01-01 重跑）+ 4.5 秒片尾卡，ACE-Step 1.5 XL 48 秒原创歌曲（82 bpm、E minor、18 句歌词）。Qwen3-ForcedAligner 0.6B 已安装本机并实测：旁白/对白有效（10 条 VO 语音跨度已量用），48 秒演唱人声退化（整首/分窗出现全 0 或单字跨 11 秒），成片歌词按 5 个段落块如实标注，不冒充逐句同步。全部音乐、画面与字幕均为本地生成，不使用现成 MV、外部歌曲或第三方影像素材。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 歌词字幕和歌手口型/拍点对不上 | 只靠 ASR 估时间或没做词级对齐 | 旁白/念白用 ForcedAligner 量跨度；演唱实测退化，改段落块或人工听点 | 旁白字幕误差 ≤0.3 秒；演唱不冒充逐句 |
| 成片被指音乐侵权 | 混入未授权外部歌曲、采样或素材 | 立即下架并替换为本地生成的 ACE-Step/HeartMuLa 原创曲与画面 | 核对生成记录/提示词/分轨，补齐许可台账与 AI 标识 |
| 副歌不如主歌有记忆点 | 视觉母题没有随歌曲结构升级 | 给副歌单独设计更强主视觉、光影与运镜 | 重新分配镜头密度与色板对比 |

## 验收清单

- [ ] 词曲/编曲/人声均由本地模型生成并留存提示词、种子、分轨与生成记录
- [ ] 歌词零错字；旁白字幕误差 ≤0.3 秒，若为段落块已明确标注
- [ ] 主歌/副歌/间奏镜头密度与色板服务歌曲结构
- [ ] 主要切点落在拍点或重音，副歌前有呼吸
- [ ] 音乐与混音完整清晰，无外部未授权音轨/采样
- [ ] 输出横屏、9:16 与中英歌词版并标注 AI 生成

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做MV / 音乐视觉时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：MV / 音乐视觉：本地 AI 视频管线（P8）。
- **参考与素材**：MV / 音乐视觉要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 5B + Kandinsky 6.0（MIT 音画/口型）+ Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner，零地域与营收条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；MV / 音乐视觉先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`music-video/brief.md`、`music-video/prompts.csv`、`music-video/audio/`、`music-video/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- MV / 音乐视觉的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | ACE-Step 1.5 XL（MIT 原创歌曲）+ Qwen3-TTS 0.6B 歌词试读 + Qwen3-ForcedAligner 0.6B（已装本机并实测：旁白/念白有效，48 秒演唱人声退化，回退段落块并如实标注）+ Qwen-Image 2512 + LTX-2.5（氛围/概念主选，<US$10M）+ MiniMax H3（表演/同步 A/B，仅限非美欧英韩限定发行（全球公开页不使用），<US$20M、署名）+ FFmpeg 卡点；零条件降级 Wan 2.2 5B。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 5B + Kandinsky 6.0（MIT 音画/口型）+ Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner，零地域与营收条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档：Wan 2.2 5B 720p + Kandinsky 6.0 + ACE-Step 1.5 生成的原创歌曲对齐；C 档：歌词排版动画 + Qwen-Image 静态主视觉 + FFmpeg 卡点，完全不用视频扩散。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：成片词曲、编曲、人声均由本地模型生成：ACE-Step 1.5 为 MIT，HeartMuLa 3B 为 Apache-2.0，Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS 为 Apache-2.0；MiniMax Music 3 需 <US$20M 并显著显示 “MiniMax-Music3” 与 AI 标识；H3 仅限非美欧英韩限定发行（全球公开页不使用），需 <US$20M 与显著署名；LTX 需 <US$10M 与非竞争；双旗舰按工位取舍（氛围/概念用 LTX-2.5，表演/同步用 H3），逐项写入许可台账。

<!-- VOCAL-BENCH-RESULTS -->
**2026-12-30 实跑结果回填（有人声歌曲三模型：AI 多维自动检测 + 规则评分，不是真人听感评审）**：① ACE-Step 1.5 XL Turbo、② MiniMax Music 3、③ ACE Music V1 Flash 在 V01–V08 共 8 个原创歌曲 brief × 3 seed = **72 个任务全部实跑**，同一份原创歌词、同曲风/BPM/结构/目标时长；ASR/歌词回核检查咬字与漏词，失败 take 如实保留。**Stable Audio 3 Medium 只做无人声纯器乐，不参与本区人声对比**（无人声四模型 B01–B10 见 [P23](/pipelines/instrumental-score/)）。

- **自动评分总览（人声表现 + 歌曲结构与记忆点 + 共用 6 维）**：ACE-Step 1.5 XL Turbo（均分 4.47，QC 通过 20/24，ASR 未检出/异常 4 条）；MiniMax Music 3（均分 4.53，QC 通过 24/24，ASR 未检出/异常 0 条）；ACE Music V1 Flash（均分 4.45，QC 通过 23/24，ASR 未检出/异常 1 条）。
- **逐 brief 最高分推荐（同 brief 三模型对比，不分总冠军）**：V01 流行抒情→MiniMax Music 3（4.58）；V02 校园 / 民谣→MiniMax Music 3（4.54）；V03 国风 / 古风→ACE-Step 1.5 XL Turbo（4.65）；V04 摇滚 / 燃向→MiniMax Music 3（4.56）；V05 电子 / 舞曲→MiniMax Music 3（4.50）；V06 儿童 / 绘本→MiniMax Music 3（4.48）；V07 品牌广告歌 / Jingle（中英双语）→MiniMax Music 3（4.54）；V08 公益 / 纪念主题曲→ACE Music V1 Flash（4.50）。
- **逐 brief 试听、每模型 5 个入围 demo、选型矩阵与许可署名模板**：见 [/models/audio/](/models/audio/)；逐任务指标见 `generator/v5/audio-benchmark/audio-benchmark.json`、`audio-analysis-vocal.json`；母带记录 `mastering-vocal.json`；本地匿名盲测台 `generator/v5/audio-benchmark/blind-test-vocal.html`。
- **许可边界**：只有 ACE-Step 1.5（MIT）输出可进 CC BY 4.0 免费素材包；MiniMax Music 3、ACE Music V1 Flash 两套附条件模型输出仅用于 TVCN 自产样片与对比页，0 次进入免费素材包；不得模仿真人歌手或现有版权旋律。
<!-- /VOCAL-BENCH-RESULTS -->

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P8-music-video-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- MV / 音乐视觉复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P8-music-video/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- HeartMuLa / heartlib 官方仓库：https://github.com/HeartMuLa/heartlib
- MiniMax Music 3 教程：https://docs.comfy.org/tutorials/audio/minimax/minimax-music-3
- LTX-2.5 许可说明：https://ltx.io/model/license
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（MV / 音乐视觉）
> 状态说明：本页已附本地实跑记录与可公开样片/分支（主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 LTX-2.5 vs Wan 2.2 5B A/B 与图像模型分镜对照，P8 另有原创歌曲；2027-01-01 起公开样片不含 H3 镜头）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
