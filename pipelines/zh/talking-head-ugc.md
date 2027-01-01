---
title: "口播 / 数字人 / UGC 带货：本地 AI 视频管线（P4）"
summary: "先签授权再谈克隆：竖屏口播与 UGC 带货的三线分镜、形象锚点、声音克隆边界、H3 与 Wan S2V/Kandinsky 的路线取舍，以及广告合规与撤回机制。"
lang: zh
slug: pipeline-talking-head-ugc
section: pipelines
type: pipeline
pipeline_id: P4
pipeline_order: 4
pipeline_slug: talking-head-ugc
pipeline_group: dialogue
pipeline_status: evidence
premium_stack: "MiniMax H3 主选出镜与口播（美欧英韩地域排除适用：仅限非美欧英韩限定发行，全球公开页不使用；<US$20M；显著署名 “Powered by MiniMax H3”）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5；零条件兜底 Wan 2.2 S2V-14B/5B。"
zero_stack: "Wan 2.2 S2V-14B/5B（Apache-2.0，授权真人或原创合成形象）+ Qwen3-TTS 0.6B + ACE-Step 1.5，零地域与营收条件。"
budget_stack: "B 档：Kandinsky 6.0（MIT，口型）或真实口播视频重配音用 LatentSync 1.6/MuseTalk；C 档：真人手机实拍 + 提词器 + 剪辑。"
license_note: "H3 对仅限非美欧英韩限定发行（全球公开页与免费素材库不使用），需 <US$20M 并显著标注 “Powered by MiniMax H3”；IndexTTS2 商用需登记并获书面授权；克隆只能用已签授权的人声；Qwen3-TTS、Wan S2V、Kandinsky 6.0 为零条件选项。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P4 · 口播 / 数字人 / UGC 带货"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-product-ecommerce","ai.pipeline-vertical-drama"]
---
## 先看结论（含适用与不适用）：口播 / 数字人 / UGC 带货怎么从立项走到交付

口播的核心不是“AI 会不会说话”，而是观众信不信镜头前这个人是真的。没有书面授权就不做真人克隆或数字分身；有授权也要先定声音再定画面，台词按 4–5 字/秒试读，前 3 秒必须给出钩子。

- **A 档主选（满足条件）**：MiniMax H3 主选出镜与口播（美欧英韩地域排除适用：仅限非美欧英韩限定发行，全球公开页不使用；<US$20M；显著署名 “Powered by MiniMax H3”）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5；零条件兜底 Wan 2.2 S2V-14B/5B。
- **零条件降级**：Wan 2.2 S2V-14B/5B（Apache-2.0，授权真人或原创合成形象）+ Qwen3-TTS 0.6B + ACE-Step 1.5，零地域与营收条件。
- **B / C 档路线**：B 档：Kandinsky 6.0（MIT，口型）或真实口播视频重配音用 LatentSync 1.6/MuseTalk；C 档：真人手机实拍 + 提词器 + 剪辑。
- **许可与市场提醒**：H3 对仅限非美欧英韩限定发行（全球公开页与免费素材库不使用），需 <US$20M 并显著标注 “Powered by MiniMax H3”；IndexTTS2 商用需登记并获书面授权；克隆只能用已签授权的人声；Qwen3-TTS、Wan S2V、Kandinsky 6.0 为零条件选项。

**适合**：知识口播、产品讲解、UGC 带货、真人口播重配音和已授权数字人。**不适合**：冒充专家、医生、客户或做假证言；未经授权克隆明星/公众人物；需要复杂肢体表演的内容。**前提**：肖像、声音与出镜授权书先签，平台要求 AI 标识时如实标注。

## 开工顺序：5 步走到第一条可审片

1. 先回答“真人出镜 / 数字人 / 只旁白”，签好肖像、声音、出镜与平台发布授权，列禁用词清单。
2. 写 3 秒钩子 + 身份信任 + 3 个信息点 + 转折 + 行动，按 4–5 字/秒试读并留气口。
3. 分三条线画分镜：口播机位（A-roll）、插入画面（B-roll）、关键词字卡；竖屏安全区先画出来。
4. 声音先定稿：有授权用 Qwen3-TTS 0.6B CustomVoice 克隆，无授权用 CustomVoice/VoxCPM2；数字人先做 5–8 张锁脸锚点。
5. 按路线选生成方案：非美欧英韩限定发行路线（全球公开页不使用）用 H3（<US$20M、署名）；定向美欧英韩或营收超标时用 Wan 2.2 S2V-14B 或 Kandinsky 6.0；每 3–5 秒给画面变化，字卡与字幕全部后期叠。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（口播 / 数字人 / UGC 带货）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做口播 / 数字人 / UGC 带货时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；肖像/声音克隆/出镜授权书；许可表 | 手工 brief + 出镜/声音授权书先签 | Qwen3 8B 查漏 | 先确认“真人出镜 vs 数字人 vs 只旁白”；没有书面授权不进克隆/数字人 |
| 01 故事 | 人工选题/人设；Qwen3；Qwen2.5 | 人工：3 秒钩子→身份/信任→3 个信息点→转折→行动 | Qwen3 8B 生成 5 个钩子备选 | 口播是“人话”，先抓痛点/反常识；不要编造亲测经历 |
| 02 剧本 | 口播稿模板；Qwen3 14B/8B；Qwen3-TTS 试读 | 人工定稿 + Qwen3-TTS 试读对齐时长 | Qwen3 14B 润色；CosyVoice 3（英文）试读 | 每句≤一行字幕；去书面语；语速按 4–5 字/秒试读；留气口 |
| 03 分镜 | 手工 A-roll/B-roll/字卡三线表；Qwen3；Qwen2.5 | 手工三线分镜：口播机位 + 插入 B-roll + 关键词字卡 | Qwen3 8B 补 B-roll 清单 | 每条信息点配对应画面；B-roll 不用无关空镜；先定竖屏安全区/字幕位 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；Z-Image Turbo；MOSS-Image；FLUX 3 Klein（<$5M）；MiniMax-H3-Image（非美欧英韩限定地区） | Qwen-Image 2512 做形象/场景锚点；Qwen-Image-Edit 2511 统一服装/环境 | Z-Image Turbo 草图；FLUX 3 Klein（<$5M）多参考 | 数字人形象先锁脸/服装/背景 5–8 张；不得未经授权用真人照片当参考；画面不做假证言 |
| 05 声音 | Qwen3-TTS 0.6B Base/CustomVoice；VoxCPM2；CosyVoice 3；Chatterbox（归档）；ACE-Step 1.5；MOSS-SoundEffect；faster-whisper | 本人授权声音克隆：Qwen3-TTS 0.6B Base；无克隆：CustomVoice/VoxCPM2；配乐 ACE-Step 1.5 | 0.6B CPU；CosyVoice 3 方言；CosyVoice 3 英文 | 先定声音再定画面；克隆须签授权书；试听口癖/气口/数字读法；不冒充专家/医生/真人客户 |
| 06 镜头生成 | H3（原生对白/口型）；Wan 2.2 S2V-14B；Kandinsky 6.0；LatentSync 1.6；MuseTalk；MultiTalk；EchoMimicV3；Wan 2.2 5B（B-roll）；LTX-2.5（B-roll） | A 档：H3（非美欧英韩限定发行可用（全球公开页不使用），不作美欧英韩定向发行；<US$20M、署名）或 Wan 2.2 S2V-14B（Apache，授权真人/形象）；B 档：Kandinsky 6.0（MIT 口型）；真实口播视频重配音用 LatentSync 1.6/MuseTalk | Wan 2.2 5B + 旁白 + 实拍/素材 B-roll（零条件）；C 档不跑生成，真人实拍+剪辑 | 口型/对白优先选原生音画双旗舰 H3；定向美欧英韩时用 Wan 2.2 S2V/Kandinsky 零条件兜底；纯 B-roll 用 LTX/Wan；数字人表演/手部/口型逐条验；不使用 InfiniteTalk 等待核模型 |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Audacity | FFmpeg 按口播节奏去气口 + 字卡/B-roll 插入 | Kdenlive/Shotcut 手工精剪 | 前 3 秒钩子必须出现；每 3–5 秒画面变化；大字幕逐句同步；响度达标 |
| 08 导出 | faster-whisper；Qwen3-ASR；FFmpeg loudnorm；Inkscape 字卡；OFL 字体 | faster-whisper 生成字幕 + 人工校对 + 重点词放大；FFmpeg 导出 9:16 | Qwen3-ASR 困难音频；SeedVR2 提高素材清晰度 | 字幕零错字；数字/价格/功效词重点核；封面/标题与实际内容一致；广告标识合规 |
| 09 交付 | 归档脚本；肖像/声音授权书；许可台账；decision-log | 六件套 + 授权书 + 源素材 + 平台多版 | 多语言字幕/配音版 | 克隆声音授权链可追溯；数字人画面标注（如平台要求）；保留删除/撤回机制 |

## 真实样例与案例复盘：怎样判断这条管线做对了

比如一条 45 秒厨房小家电口播：0–3 秒“我家最脏的地方不是马桶”钩子，3–10 秒真人出镜，10–35 秒三个卖点各配 5 秒实拍/生成 B-roll，35–45 秒演示与 CTA。创作者本人签声音授权后用 Qwen3-TTS 0.6B 出 3 条 take；若只发中国大陆且主体 <US$20M，可用 H3 做口型主选并标 “Powered by MiniMax H3”，否则用 Wan S2V 实拍口型。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 数字人口型对不上或表情僵 | 声音未定稿就生成画面，或模型跨段拼接 | 先定最终音轨，再按句生成口型 | 仍不自然就改实拍真人口播 + 重配音 |
| 账号因假证言/未授权克隆被投诉 | 脚本冒充专家或用了未签授权的声音 | 立即下架并保留撤回记录，重写脚本 | 只使用本人授权音色并显著标注 AI 生成 |
| 前 3 秒抓不住人 | 开场先自我介绍、没有冲突或利益点 | 把最强反常识句或结果画面提到开头 | 加上大字幕钩子并缩短铺垫 |

## 验收清单

- [ ] 已签署肖像/声音/出镜授权，克隆范围与期限写清
- [ ] 前 3 秒出现钩子，每 3–5 秒有画面变化
- [ ] 口型、牙齿、手部无明显崩坏
- [ ] 字幕零错字，数字/价格/功效词逐项核对
- [ ] 数字人/合成语音已按平台要求标注
- [ ] 保留撤回机制与原音轨/授权书副本

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做口播 / 数字人 / UGC 带货时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：口播 / 数字人 / UGC 带货：本地 AI 视频管线（P4）。
- **参考与素材**：口播 / 数字人 / UGC 带货要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 S2V-14B/5B（Apache-2.0，授权真人或原创合成形象）+ Qwen3-TTS 0.6B + ACE-Step 1.5，零地域与营收条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；口播 / 数字人 / UGC 带货先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`talking-head-ugc/brief.md`、`talking-head-ugc/prompts.csv`、`talking-head-ugc/audio/`、`talking-head-ugc/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 口播 / 数字人 / UGC 带货的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | MiniMax H3 主选出镜与口播（美欧英韩地域排除适用：仅限非美欧英韩限定发行，全球公开页不使用；<US$20M；显著署名 “Powered by MiniMax H3”）+ Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5；零条件兜底 Wan 2.2 S2V-14B/5B。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 S2V-14B/5B（Apache-2.0，授权真人或原创合成形象）+ Qwen3-TTS 0.6B + ACE-Step 1.5，零地域与营收条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档：Kandinsky 6.0（MIT，口型）或真实口播视频重配音用 LatentSync 1.6/MuseTalk；C 档：真人手机实拍 + 提词器 + 剪辑。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：H3 对仅限非美欧英韩限定发行（全球公开页与免费素材库不使用），需 <US$20M 并显著标注 “Powered by MiniMax H3”；IndexTTS2 商用需登记并获书面授权；克隆只能用已签授权的人声；Qwen3-TTS、Wan S2V、Kandinsky 6.0 为零条件选项。

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P4-talking-head-ugc-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 口播 / 数字人 / UGC 带货复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P4-talking-head-ugc/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- MiniMax H3 发布说明：https://www.minimaxi.com/news/minimax-h3-open-source
- Wan 2.2 S2V 模型页：https://huggingface.co/Wan-AI/Wan2.2-S2V-14B
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS
- Kandinsky 6.0 官方仓库：https://github.com/kandinskylab/kandinsky-5
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（口播 / 数字人 / UGC 带货）
> 状态说明：本页已附本地实跑记录与可公开样片/分支（主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 LTX-2.5 vs Wan 2.2 5B A/B 与图像模型分镜对照，P8 另有原创歌曲；2027-01-01 起公开样片不含 H3 镜头）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
