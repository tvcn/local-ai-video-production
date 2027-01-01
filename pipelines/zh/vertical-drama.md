---
title: "竖屏微短剧 / 连载：本地 AI 视频管线（P5）"
summary: "90 秒一集、角色一致性与集尾钩子优先：从角色圣经、五段剧本、16 镜竖屏分镜到对白口型路线，讲清 H3 仅限非美欧英韩限定发行（<US$20M、署名；全球公开页不使用）与 Kandinsky/LTX/Wan 零条件替代。"
lang: zh
slug: pipeline-vertical-drama
section: pipelines
type: pipeline
pipeline_id: P5
pipeline_order: 5
pipeline_slug: vertical-drama
pipeline_group: dialogue
pipeline_status: evidence
premium_stack: "MiniMax H3 主选对白与表演镜（地域排除适用：仅限非美欧英韩限定发行，全球公开页不使用；<US$20M；署名 “Powered by MiniMax H3”）+ Qwen-Image 2512 角色圣经 + Qwen3-TTS 0.6B 虚构角色音 + ACE-Step 1.5；兜底 Wan 2.2 S2V-14B/5B。"
zero_stack: "Wan 2.2 S2V-14B/5B（Apache-2.0）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5；面向美欧英韩定向发行时改用此路线或 LTX-2.5。"
budget_stack: "B 档用 Kandinsky 6.0 + Wan 2.2 5B，角色板用 Z-Image Base + LoRA；C 档用实拍手机短剧 + 本地剪辑/声音，不用生成对白。"
license_note: "H3 与 H3-Image 对仅限非美欧英韩限定发行（全球公开页与免费素材库不使用），需 <US$20M 并显著署名 “Powered by MiniMax H3”；MiniMax Music 3 需 <US$20M 并显示 “MiniMax-Music3”；IndexTTS2 商用需书面授权；其余首选 Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）与 Kandinsky 6.0。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P5 · 竖屏微短剧 / 连载"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-talking-head-ugc","ai.pipeline-kids-storybook"]
---
## 先看结论（含适用与不适用）：竖屏微短剧 / 连载怎么从立项走到交付

连续短剧的生死线是“下一集还认得出这个人、还想点下一集”。先把整季主线、角色数量与主场景压到可复用，再按 90 秒五段写每集；口型与对白是最大的分岔口，先看发行市场与营收，再决定用原生对白模型还是零条件口型栈。

- **A 档主选（满足条件）**：MiniMax H3 主选对白与表演镜（地域排除适用：仅限非美欧英韩限定发行，全球公开页不使用；<US$20M；署名 “Powered by MiniMax H3”）+ Qwen-Image 2512 角色圣经 + Qwen3-TTS 0.6B 虚构角色音 + ACE-Step 1.5；兜底 Wan 2.2 S2V-14B/5B。
- **零条件降级**：Wan 2.2 S2V-14B/5B（Apache-2.0）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5；面向美欧英韩定向发行时改用此路线或 LTX-2.5。
- **B / C 档路线**：B 档用 Kandinsky 6.0 + Wan 2.2 5B，角色板用 Z-Image Base + LoRA；C 档用实拍手机短剧 + 本地剪辑/声音，不用生成对白。
- **许可与市场提醒**：H3 与 H3-Image 对仅限非美欧英韩限定发行（全球公开页与免费素材库不使用），需 <US$20M 并显著署名 “Powered by MiniMax H3”；MiniMax Music 3 需 <US$20M 并显示 “MiniMax-Music3”；IndexTTS2 商用需书面授权；其余首选 Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）与 Kandinsky 6.0。

**适合**：单集 60–120 秒、2–4 个主要角色、少场景的竖屏连续剧、甜宠/悬疑/家庭/职场短剧。**不适合**：需要大规模群演、复杂打斗或长期特效的剧集；未经授权改编小说/剧本；面向美欧英韩发布却坚持用 H3 免费条款的项目。**前提**：角色与演员声音授权齐全；H3 用于非美欧英韩限定发行路线（全球公开页不使用）（不向美欧英韩定向发行）、<US$20M 且署名。

## 开工顺序：5 步走到第一条可审片

1. 先写整季主线与人物关系，限定主角 2–4 人、主场景 3–5 个，并确认发行市场能否使用 H3 免费条款。
2. 每集写 90 秒五段：3 秒冲突钩子、20 秒信息点、40 秒升级/反转、20 秒代价、最后 5–7 秒集尾钩子；对白控制在 240–320 字并试读。
3. 做 6–10 张角色圣经（正侧背、表情、服装编号）与场景板，用 Qwen-Image-Edit 2511 锁脸与服装。
4. 先把每集对白录成最终音轨，再选口型路线：非美欧英韩限定发行路线（全球公开页不使用）用 H3（<US$20M、署名）；定向美欧英韩或营收超标时改用 Kandinsky 6.0 + LTX/Wan 零条件路线；逐镜检查口型与眼神。
5. 按台词切点剪辑，前 3 秒必须冲突、集尾留钩子；字幕逐字校对名字/称谓/集数，连续性台账随集更新。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（竖屏微短剧 / 连载）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做竖屏微短剧 / 连载时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；平台规格/集数/角色授权表；许可表 | 手工：平台/集数/每集 90 秒/主场景预算/受众地区 | Qwen3 8B 查漏 | 先确认目标市场：美欧英韩发布则不能用 H3/ H3-Image 免费条款；先定角色/场景数量上限 |
| 01 故事 | 人工主线+人设；Qwen3 14B/8B；Qwen2.5 | 人工主线 + 每集 logline + 集尾钩子表 | Qwen3 14B 出 3 组反转备选 | 先有整季主线再拆集；每集 15–20 秒一个信息点；钩子不能靠旁白硬解释 |
| 02 剧本 | 90 秒五段剧本模板；Qwen3；Qwen3-TTS 试读 | 人工分集剧本 + TTS 试读对白时长 | Qwen3 14B 润色；VoxCPM2/CosyVoice 3 试音 | 对白短、冲突明；每集 240–320 字左右；台词口型可演；不堆设定 |
| 03 分镜 | 16 镜竖屏 Shot List；Qwen3；Qwen2.5 | 手工 16 镜/集：前 3 秒特写钩子 + 每 15–20 秒信息点 | Qwen3 8B 润色 | 9:16 强特写、少大远景；同一场景/服装编号；每镜标角色/情绪/动作/台词/音效 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；MiniMax-H3-Image（非美欧英韩限定地区/高配）；FLUX 3 Klein（<$5M）；Z-Image Turbo；MOSS-Image | 角色圣经 6–10 张参考 + Qwen-Image-Edit 2511 锁脸/服装；A 档 Qwen-Image 2512 | H3-Image（16 参考，非美欧英韩限定地区）；FLUX 3 Klein（<$5M，10 参考）；Z-Image Turbo 草图 | 角色一致性是短剧生命线；先做角色多角度/表情/服装表；H3-Image/FLUX 3 仅在条件与硬件允许时升级 |
| 05 声音 | Qwen3-TTS 0.6B Base/CustomVoice；VoxCPM2；CosyVoice 3；IndexTTS2（需授权）；ACE-Step 1.5；MiniMax Music 3（<$20M）；MOSS-SoundEffect；faster-whisper/Qwen3-ASR | 授权角色声音克隆 Qwen3-TTS 0.6B Base + CustomVoice 配角；ACE-Step 1.5 配乐；MOSS 音效 | VoxCPM2/CosyVoice 3 方言；MiniMax Music 3（满足条件）；faster-whisper 字幕 | 先对白后音效音乐；每个角色声音有区分度；对白时长与口型时长闭环；不未授权克隆明星 |
| 06 镜头生成 | H3（原生对白/口型/多参考）；Kandinsky 6.0（MIT 口型）；Wan 2.2 S2V-14B；Wan 2.2 5B（无对白/B-roll）；LTX-2.5（氛围/定场）；LongCat-Video-Avatar 1.6（长对白）；MultiTalk/EchoMimicV3/MuseTalk/LatentSync | **仅限非美欧英韩限定发行且 <US$20M（全球公开页不使用）**：H3 主选对白镜；定向美欧英韩发行、营收超标或不愿署名时：Kandinsky 6.0 + LTX-2.5 定场 + Wan 2.2 5B B-roll | Wan 2.2 S2V-14B（Apache，A 高配）；LongCat-Video-Avatar 1.6（MIT，长对白高配）；MultiTalk（多角色，15 秒内） | H3 对白/多参考/多语言最省工，需 <US$20M、署名并占用较高显存；定向美欧英韩时改用 MIT Kandinsky 6.0 保口型；LTX 只做无对白定场/氛围，不硬做口型 |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Blender（可选） | FFmpeg 按台词切点 + Kdenlive 精剪 | Kdenlive 手工节奏 | 前 3 秒必须冲突；每集结尾 3–5 秒钩子；对白不压音效；竖屏人物眼睛在安全线上 |
| 08 导出 | faster-whisper/Qwen3-ASR；FFmpeg loudnorm；Inkscape 标题/集数卡；OFL 字体；SeedVR2 可选 | FFmpeg 竖屏字幕 + 集数/标题 + 封面；−14 LUFS 或平台值 | Qwen3-ASR 难句；SeedVR2 清晰化 | 字幕逐字校对；人物名字/称谓/集数连续；封面标题不标题党；每集可独立看懂 |
| 09 交付 | 归档脚本；角色圣经/连续性台账；许可台账；decision-log | 六件套 + 角色/服装/场景连续性表 + 分集归档 + 授权书 | 多平台封面/标题版 | 多集命名一致；H3 署名/地域记录；对接平台投流规格；续集可复用角色板 |

## 真实样例与案例复盘：怎样判断这条管线做对了

比如 12 集 × 90 秒竖屏悬疑连载：主角 3 人、主场景 4 个（出租屋、公司、天桥、咖啡馆），每集 16 镜。角色圣经 8 张，用 Qwen-Image-Edit 2511 固定发型与外套；对白约 280 字/集，Qwen3-TTS 0.6B 出 3 个声线；非美欧英韩限定发行路线（全球公开页不使用）且营收 <US$20M 时，用 H3 出 10 个对白镜并标 “Powered by MiniMax H3”，其余定场镜用 LTX-2.5 或 Wan 2.2 5B。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 第二集角色突然不像同一个人 | 没有统一角色圣经，逐镜随机换参考图 | 回 04 重做正侧背与表情板 | 后续每镜固定同一组参考图与服装编号 |
| H3 成片被平台下架/要求署名 | 面向美欧英韩发布或漏了 “Powered by MiniMax H3” | 核实市场与营收，补显著署名或换零条件栈 | 重出对白镜并保留许可记录 |
| 对白太长、口型全乱 | 先出画面后配音，台词超过 5 秒口型时长 | 先定最终音轨，按句拆镜 | 将长台词拆成过肩/反应镜，只保留 5 秒内口型镜 |

## 验收清单

- [ ] 角色圣经、服装编号、场景编号在整集一致
- [ ] 前 3 秒冲突成立，集尾钩子自然
- [ ] 台词时长与口型镜逐句对齐
- [ ] H3 署名/地域/营收记录齐全，或已改用零条件栈
- [ ] 字幕人名/称谓/集数零错，每集可独立看懂
- [ ] 连续性台账与分集交付包完整

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做竖屏微短剧 / 连载时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：竖屏微短剧 / 连载：本地 AI 视频管线（P5）。
- **参考与素材**：竖屏微短剧 / 连载要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 S2V-14B/5B（Apache-2.0）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5；面向美欧英韩定向发行时改用此路线或 LTX-2.5。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；竖屏微短剧 / 连载先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`vertical-drama/brief.md`、`vertical-drama/prompts.csv`、`vertical-drama/audio/`、`vertical-drama/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 竖屏微短剧 / 连载的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | MiniMax H3 主选对白与表演镜（地域排除适用：仅限非美欧英韩限定发行，全球公开页不使用；<US$20M；署名 “Powered by MiniMax H3”）+ Qwen-Image 2512 角色圣经 + Qwen3-TTS 0.6B 虚构角色音 + ACE-Step 1.5；兜底 Wan 2.2 S2V-14B/5B。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 S2V-14B/5B（Apache-2.0）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5；面向美欧英韩定向发行时改用此路线或 LTX-2.5。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档用 Kandinsky 6.0 + Wan 2.2 5B，角色板用 Z-Image Base + LoRA；C 档用实拍手机短剧 + 本地剪辑/声音，不用生成对白。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：H3 与 H3-Image 对仅限非美欧英韩限定发行（全球公开页与免费素材库不使用），需 <US$20M 并显著署名 “Powered by MiniMax H3”；MiniMax Music 3 需 <US$20M 并显示 “MiniMax-Music3”；IndexTTS2 商用需书面授权；其余首选 Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）与 Kandinsky 6.0。

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P5-vertical-drama-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 竖屏微短剧 / 连载复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P5-vertical-drama/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- MiniMax H3 发布说明：https://www.minimaxi.com/news/minimax-h3-open-source
- Kandinsky 官方仓库：https://github.com/kandinskylab/kandinsky-5
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- LTX-2.5 许可说明：https://ltx.io/model/license
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（竖屏微短剧 / 连载）
> 状态说明：本页已附本地实跑记录与可公开样片/分支（主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 LTX-2.5 vs Wan 2.2 5B A/B 与图像模型分镜对照，P8 另有原创歌曲；2027-01-01 起公开样片不含 H3 镜头）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
