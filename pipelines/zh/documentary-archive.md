---
title: "人文纪录 / 历史档案：本地 AI 视频管线（P10）"
summary: "事实边界高于氛围：老照片只修复不重画脸，AI 空镜只做“示意/再现”并持续角标；档案照、地图时间线、授权口述与史料出处表逐项入账。"
lang: zh
slug: pipeline-documentary-archive
section: pipelines
type: pipeline
pipeline_id: P10
pipeline_order: 10
pipeline_slug: documentary-archive
pipeline_group: narrative
pipeline_status: evidence
premium_stack: "档案照 SeedVR2/SeedVR2 修复 + BiRefNet 抠图 + LTX-2.5（A 档，<US$10M）克制氛围空镜 + Qwen3-TTS 0.6B 旁白 + ACE-Step 1.5 低音量配乐。"
zero_stack: "Wan 2.2 5B 轻微动态空镜 + FFmpeg 2.5D 视差 + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5，零地域条件。"
budget_stack: "B 档：Wan 2.2 5B + SeedVR2/SeedVR2 + FFmpeg 视差；C 档：纯档案照 + 2.5D 视差 + 旁白与字幕，无视频生成。"
license_note: "档案照片/地图/影像逐件登记版权与授权；SeedVR2（Apache-2.0）、SeedVR2（BSD-3）、BiRefNet（MIT）可商用；LTX 需 <US$10M 与 AI 披露；HunyuanVideo 1.5 仅非欧美且禁训；口述同意书允许撤回。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P10 · 人文纪录 / 历史档案"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-explainer-tutorial","ai.pipeline-photo-memoir"]
---
## 人文纪录 / 历史档案：从立项到交片的实做顺序
历史纪实片最危险的不是画面不好看，而是把生成画面误当成历史现场。正确做法是让档案原件、地图、时间线与授权口述承担事实，AI 只做环境空镜和氛围声音，并在画面与交付清单里始终标明“AI 示意/再现”。

- **A 档主选（满足条件）**：档案照 SeedVR2/SeedVR2 修复 + BiRefNet 抠图 + LTX-2.5（A 档，<US$10M）克制氛围空镜 + Qwen3-TTS 0.6B 旁白 + ACE-Step 1.5 低音量配乐。
- **零条件降级**：Wan 2.2 5B 轻微动态空镜 + FFmpeg 2.5D 视差 + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5，零地域条件。
- **B / C 档路线**：B 档：Wan 2.2 5B + SeedVR2/SeedVR2 + FFmpeg 视差；C 档：纯档案照 + 2.5D 视差 + 旁白与字幕，无视频生成。
- **许可与市场提醒**：档案照片/地图/影像逐件登记版权与授权；SeedVR2（Apache-2.0）、SeedVR2（BSD-3）、BiRefNet（MIT）可商用；LTX 需 <US$10M 与 AI 披露；HunyuanVideo 1.5 仅非欧美且禁训；口述同意书允许撤回。

**适合**：地方史、家族史、人物口述、博物馆/校史/非遗纪录短片和历史科普。**不适合**：需要新发现或未核实史料的“揭秘”内容；用 AI 重演真实历史人物特写或灾难现场；无法确认版权的档案图片拼贴。**前提**：每一处年代、地名、人名、引文有出处；口述史签同意书；争议处并列呈现。

## 开工顺序：5 步走到第一条可审片

1. 列史料清单：档案照、地图、影像、口述音频逐件标出处、版权/授权、隐私状态与可用范围。
2. 用物件/地点/人物切入写时间线：时空背景→3 个有出处的事实或转折→回望与问题，不煽情。
3. 解说词逐句标出处，口述引语保持原意；分镜把每镜标为“档案原件/修复件/AI 示意/实拍空镜”。
4. 老照片只修复清晰、去噪、去划痕与放大，不重画五官；AI 空镜只拍水面、光影、街角局部等无人场景。
5. 字幕加年代、地点、出处与持续可见的“AI 示意”角标；口述隐私处理，交付史料出处表与修复前后对照。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（人文纪录 / 历史档案）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做人文纪录 / 历史档案时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；史料来源/版权/口述同意表；许可表 | 手工：选题 + 时间线 + 史料清单 + 授权/隐私表 | Qwen3 8B 查漏 | 先确认档案照/地图/口述/影像的版权和授权；口述史签同意书；先定不可虚构的事实边界 |
| 01 故事 | 人工时间线/物件/地点切入；Qwen3 14B/8B；Qwen2.5 | 人工：物件/地点/人物切入→时空背景→3 个事实/转折→回望 | Qwen3 14B 备选结构 | 讲事实不是讲传说；每条史实有出处；结尾留问题/余味；不煽情 |
| 02 剧本 | 解说词模板；Qwen3；TTS 试读 | 人工解说词逐句标出处 + 口述摘录 | Qwen3 8B 润色；Qwen3-TTS 试读 | 年代、地名、人物名、事件因果逐句核；口述引语按原文；争议处并列呈现 |
| 03 分镜 | 档案照/地图/时间线/环境空镜/口述镜头表；Qwen3；Qwen2.5 | 手工：档案照+地图+时间线+环境空镜+口述音频 | Qwen3 8B 补空镜清单 | 镜头标注“档案原件/修复件/AI 示意/实拍空镜”；历史人物不做 AI 换脸/伪造现场 |
| 04 关键帧 | 档案照修复：SeedVR2、SeedVR2、BiRefNet；Qwen-Image 2512（仅空镜/氛围示意）；Z-Image/MOSS（图表/板式） | 档案照用 SeedVR2/SeedVR2 修复 + BiRefNet 抠图；示意图用 Qwen-Image 2512（标注 AI 示意） | Z-Image Turbo 生成示意草图；MOSS-Image 做年表/地图信息版式 | 老照片只修复清晰/去噪/去划痕，不重画人物五官；AI 空镜不冒充历史现场；档案照授权/出处入账 |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3；ACE-Step 1.5；MOSS-SoundEffect；faster-whisper/Qwen3-ASR | Qwen3-TTS 0.6B 克制旁白 + 授权口述录音；ACE-Step 1.5 低音量配乐；MOSS/自制时代环境声 | VoxCPM2 多语言；CosyVoice 3 方言旁白/引语 | 旁白不抢史料；口述保留原声质感；音乐克制；环境声不伪造具体历史事件 |
| 06 镜头生成 | Wan 2.2 5B；LTX-2.5；Kandinsky 6.0；LongCat-Video；Hunyuan 1.5（非欧美）；H3（环境声/表演备选） | Wan 2.2 5B 做轻微动态空镜；档案照用 2.5D 视差 + FFmpeg | LTX-2.5（A，氛围空镜）；LongCat-Video（MIT 长镜高配）；Kandinsky 6.0（MIT） | 历史题材要克制：空镜/水面/街景局部/光影；不生成历史人物特写与真实事件“现场”；任何 AI 画面标“示意/再现” |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Blender（可选） | FFmpeg 慢节奏 + Kdenlive 精剪 | Blender 做地图/时间线动效 | 留白让档案照/口述被看见；字幕标出处；不滥用花哨转场 |
| 08 导出 | faster-whisper/Qwen3-ASR；FFmpeg loudnorm；Inkscape 年表/地图/引文；OFL 字体 | 字幕+年代/地点/出处/“AI 示意”角标；1080p | SeedVR2 轻度修复；多语言字幕 | 每个年代/人名/地名/引文可查；AI 示意角标持续可见；口述隐私处理；响度统一 |
| 09 交付 | 归档脚本；史料来源表；图片授权/口述同意书；许可台账；decision-log | 六件套 + 史料出处表 + 图片版权清单 + 口述同意书 + 修复前后对照 | 展览/课堂版 | 事实核查人签核；争议点记录；AI 示意镜头清单；可撤回的口述授权有机制 |

## 看一条真样片：怎样算做对
比如一条 4 分钟的《一条街的 80 年》：档案照片 12 张（只修复放大，不重画人物）、口述录音 2 段（已签同意书）、地图 1 张、AI 示意空镜 4 个（雨后路面、老站台灯、树影、河面），每个角标“AI 示意”全程可见。旁白 18 句，其中 11 句带页码/档案号出处；争议的建街年份在字幕并列两种说法。

## 翻车了怎么修：常见失败与补救
| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| AI 修复把人物脸改成了另一个人 | 把老照片交给生成模型重绘/上色 | 改用 SeedVR2/SeedVR2 只修复不重画 | 保留原图与修复版并排对照，客户确认 |
| 观众把 AI 空镜当成真实历史影像 | 没有持续角标或只在片尾说明 | 在画面加持续可见的“AI 示意”角标 | 交付清单单列 AI 镜头并补旁白口播提示 |
| 史实被指出错误 | 从二手文章转引，没有回到档案或权威来源 | 回到原始档案/方志/口述核对并改正 | 争议处并列说法并在片尾列来源表 |

## 交片前逐项核对
- [ ] 每个年代/地名/人名/引文可回溯到出处
- [ ] 老照片只修复不重画脸，有前后对照
- [ ] 每处 AI 镜头有持续可见的“AI 示意”角标
- [ ] 口述史有同意书、隐私处理与撤回机制
- [ ] 档案照/地图/音乐版权逐项入账
- [ ] 事实核查人已签核，争议点有记录

## 开工前先备齐这 5 类材料
- **创意与脚本**：做人文纪录 / 历史档案时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“交片核对表”的指标先抄进 brief。本页样例定位：人文纪录 / 历史档案：本地 AI 视频管线（P10）。
- **参考与素材**：人文纪录 / 历史档案要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 5B 轻微动态空镜 + FFmpeg 2.5D 视差 + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5，零地域条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；人文纪录 / 历史档案先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`documentary-archive/brief.md`、`documentary-archive/prompts.csv`、`documentary-archive/audio/`、`documentary-archive/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 人文纪录 / 历史档案的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | 档案照 SeedVR2/SeedVR2 修复 + BiRefNet 抠图 + LTX-2.5（A 档，<US$10M）克制氛围空镜 + Qwen3-TTS 0.6B 旁白 + ACE-Step 1.5 低音量配乐。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 5B 轻微动态空镜 + FFmpeg 2.5D 视差 + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5，零地域条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档：Wan 2.2 5B + SeedVR2/SeedVR2 + FFmpeg 视差；C 档：纯档案照 + 2.5D 视差 + 旁白与字幕，无视频生成。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：档案照片/地图/影像逐件登记版权与授权；SeedVR2（Apache-2.0）、SeedVR2（BSD-3）、BiRefNet（MIT）可商用；LTX 需 <US$10M 与 AI 披露；HunyuanVideo 1.5 仅非欧美且禁训；口述同意书允许撤回。

## 模板与复现包：下载后先跑 5 秒
- 一键复现包（文本包）：`/repro/P10-documentary-archive-repro-pack.zip`，包含 brief、提示词表、交片核对表、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 人文纪录 / 历史档案复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“交片核对表”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P10-documentary-archive/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 接下来读什么、用哪些素材（含来源）
- LTX-2.5 许可说明：https://ltx.io/model/license
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- SeedVR2 项目页：https://github.com/ByteDance-Seed/SeedVR
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（人文纪录 / 历史档案）
> 状态说明：2027-01-02 已补齐全片——主样片为 40.3 秒《渡口旧物：一只煤油灯》完整成片（6 镜，1920×1080 / 24fps，中英双语旁白与字幕，Qwen-Image 2512 + LTX-2.5 + Qwen3-TTS 0.6B + ACE-Step 1.5 XL 全部在本机生成，QC 7/7）；另保留 16.8 秒原证据剪辑（evidence-16s.mp4）、同首帧 LTX-2.5 / Wan 2.2 5B A/B、13.2 秒路线对照、16.8 秒竖屏与 12 秒零条件降级分支。人物、品牌、地点与档案均为原创虚构，AI 合成；2027-01-01 起公开样片不含 H3 镜头。
