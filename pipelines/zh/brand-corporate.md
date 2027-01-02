---
title: "企业 / 品牌 / 机构形象：本地 AI 视频管线（P2）"
summary: "真实采访和真实证据做主体，AI 只补无法拍摄的空镜、转场与氛围：一份 30/60/120 秒的品牌形象片管线，含事实核查、品牌 VI 安全区、采访优先的声音策略与 AI B-roll 标注。"
lang: zh
slug: pipeline-brand-corporate
section: pipelines
type: pipeline
pipeline_id: P2
pipeline_order: 2
pipeline_slug: brand-corporate
pipeline_group: visual
pipeline_status: evidence
premium_stack: "LTX-2.5（A 档，<US$10M）做电影感 B-roll + 真人采访/授权素材 + Qwen3-TTS 0.6B 旁白 + ACE-Step 1.5 配乐。"
zero_stack: "Wan 2.2 5B 做 B-roll + 真人采访/授权素材 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。"
budget_stack: "B 档用 Wan 2.2 5B 或 HunyuanVideo 1.5（非欧美）；C 档不生成画面，靠真实素材、授权图库与 SVG/Blender 数据图。"
license_note: "采访与员工出镜需肖像/声音授权；配乐选 ACE-Step 1.5（MIT），TTS 仅用已授权合成音色；LTX 需登记非竞争与 AI 披露；若用 Stable Audio 3 需 <US$1M 并注册。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P2 · 企业 / 品牌 / 机构形象"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-scenery-atmosphere","ai.pipeline-product-ecommerce"]
---
## 企业 / 品牌 / 机构形象：从立项到交片的实做顺序
机构形象片一旦让 AI 演员工、客户或厂房，信任就会倒扣。正确分工是：访谈、资质、数据、真实团队用实拍或授权素材；AI 只做无法抵达的空镜、抽象转场和气氛镜头，并在镜头表里与真实素材分开编号。

- **A 档主选（满足条件）**：LTX-2.5（A 档，<US$10M）做电影感 B-roll + 真人采访/授权素材 + Qwen3-TTS 0.6B 旁白 + ACE-Step 1.5 配乐。
- **零条件降级**：Wan 2.2 5B 做 B-roll + 真人采访/授权素材 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。
- **B / C 档路线**：B 档用 Wan 2.2 5B 或 HunyuanVideo 1.5（非欧美）；C 档不生成画面，靠真实素材、授权图库与 SVG/Blender 数据图。
- **许可与市场提醒**：采访与员工出镜需肖像/声音授权；配乐选 ACE-Step 1.5（MIT），TTS 仅用已授权合成音色；LTX 需登记非竞争与 AI 披露；若用 Stable Audio 3 需 <US$1M 并注册。

**适合**：有真实采访/产品/团队素材的企业宣传片、机构年度片、品牌态度片。**不适合**：没有任何真实素材、想靠 AI 全包“虚构企业”的项目；需要真实客户证言却无法取得授权的项目。**前提**：每个主张必须有一条证据；不得用 AI 伪造资质、客户 Logo 或员工身份。

## 开工顺序：5 步走到第一条可审片

1. 先列“必须真实”的清单：资质、客户名、数据、员工、厂房、产品；逐项配授权与事实来源。
2. 定一个核心主张，用“背景→能力→证据→愿景/行动”写旁白，每个主张只留一条最硬证据。
3. 分镜按三色标注：实拍/授权素材、AI B-roll、图形数据；先拍采访，再按缺口列 AI 镜头。
4. 采访声画先剪出骨架，AI 空镜只填空缺和转场；声音以真人采访优先，合成旁白仅在客户同意时使用。
5. 后期叠 Logo、字幕条、数据图与 CTA；做 30/60/120 秒版本，逐项对作者稿核数字并走三方审签。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（企业 / 品牌 / 机构形象）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做企业 / 品牌 / 机构形象时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；硬件检测；品牌/事实/授权清单 | 手工品牌 brief + 事实清单 + 授权清单 | Qwen3 8B 查漏 | 先列“必须真实”的资质/客户/数据/员工/厂房；明确不可用 AI 冒充真实场景 |
| 01 故事 | 人工单一主张；Qwen3；Qwen2.5 | 人工：痛点/背景→能力/流程→证据→愿景/CTA | Qwen3 14B 备选结构 | 一稿只讲一个主张；每个主张对应一条证据；拒绝空话 |
| 02 剧本 | 旁白稿/采访提纲模板；Qwen3；Qwen3-TTS 试读 | 人工旁白 + 真实采访提纲要；Qwen3-TTS 试读 | Qwen3 14B 润色 | 采访对象/证言必须真实授权；旁白不写无法证明的“第一/唯一” |
| 03 分镜 | 手工分镜检查“真实素材/AI 空镜/图形”；Qwen3；Qwen2.5 | 手工三色分镜：实拍/授权素材、AI B-roll、图形数据 | Qwen3 8B 润色 | 镜头表标注素材来源；Logo/字幕条/数据图预留后期安全区 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；Z-Image Turbo；MOSS-Image；FLUX 3 Klein（<$5M） | Qwen-Image 2512 做 B-roll 概念板；真实素材做主体 | Z-Image Turbo 草图；MOSS-Image 版式 / 数据图草图 | 不用生成模型伪造真实厂房/团队/客户；真人与真实场景实拍；品牌 VI 色/字/Logo 后期套用 |
| 05 声音 | 真人采访/旁白；Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3；ACE-Step 1.5；MOSS-SoundEffect；faster-whisper | 真人采访 + Qwen3-TTS 0.6B 旁白（或客户授权真人）；ACE-Step 1.5 配乐 | 0.6B 不适用时 VoxCPM2；英文 CosyVoice 3 | 采访优先级高于 AI 配音；品牌调性克制；字幕条/姓名职务逐字校对 |
| 06 镜头生成 | LTX-2.5；Wan 2.2 5B；Hunyuan 1.5；Kandinsky 6.0；H3（对白） | LTX-2.5 做电影感空镜/B-roll（<$10M） | Wan 2.2 5B（零条件/B）；Hunyuan 1.5（非欧美 B） | 品牌片主体是真实素材，AI 只补无法拍摄的空镜/转场；不用 H3 生成“假员工/假客户” |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Resolve 可选（调色） | FFmpeg/脚本做结构，Kdenlive 做采访精剪 | Resolve 免费版调色（可选） | 采访声画先行，再铺 B-roll；数据图/字幕条用矢量，不用 AI 字 |
| 08 导出 | faster-whisper；FFmpeg loudnorm；Inkscape/SVG 图表；OFL 字体 | 字幕/数据图/Logo 后期叠加 + −14 LUFS；30/60/120 秒版本 | SeedVR2 修复旧素材 | 所有数字/资质/客户名逐项对作者稿；无夸大字幕；横竖双版 |
| 09 交付 | 归档脚本；授权书/事实核查表/许可台账/审批单 | 六件套 + 事实核查表 + 素材授权表 + 品牌规范包 | 多平台版本 | 品牌/法务/业务三方审签留痕；AI B-roll 与真实素材分目录可查 |

## 看一条真样片：怎样算做对
比如一条 60 秒制造业形象片：2 位客户与 1 位厂长采访全部实拍，AI 仅生成 4 个空镜（晨雾中的园区、机械臂微距、夜班灯光、港口远景），每个 4 秒；数据图用 SVG 后期叠字；30 秒版删去厂长采访保留客户证言。最终按 30/60/120 秒三版交付，所有 AI 空镜在台账中标“氛围示意”。

## 翻车了怎么修：常见失败与补救
| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 成片很漂亮但客户不敢发 | AI 画面看起来像真实员工/厂房，存在误导风险 | 把 AI 镜头逐条标“氛围示意”并替换涉及事实的画面 | 由品牌/法务确认可用范围 |
| 采访信息很多却记不住 | 没有单一主张，每个段落都在讲不同卖点 | 回到一页主张纸，只保留一条证据链 | 重写旁白并删掉无证据的形容词 |
| 数据图/Logo 出现 AI 变形字 | 让图像模型直接生成版式与文字 | 所有文字、Logo、图表改由矢量后期叠 | 按品牌 VI 校对颜色、字距与安全区 |

## 交片前逐项核对
- [ ] 每个事实/数字/资质都能回溯到作者稿或证据文件
- [ ] 所有出镜者与采访者已签肖像/声音授权
- [ ] AI B-roll 与真实素材分目录、分编号可查
- [ ] Logo、字幕条、数据图全为矢量后期，无 AI 变形字
- [ ] 30/60/120 秒版本和横竖版均通过品牌/法务审签
- [ ] 交付包含事实核查表与素材授权表

## 开工前先备齐这 5 类材料
- **创意与脚本**：做企业 / 品牌 / 机构形象时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“交片核对表”的指标先抄进 brief。本页样例定位：企业 / 品牌 / 机构形象：本地 AI 视频管线（P2）。
- **参考与素材**：企业 / 品牌 / 机构形象要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 5B 做 B-roll + 真人采访/授权素材 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；企业 / 品牌 / 机构形象先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`brand-corporate/brief.md`、`brand-corporate/prompts.csv`、`brand-corporate/audio/`、`brand-corporate/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 企业 / 品牌 / 机构形象的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | LTX-2.5（A 档，<US$10M）做电影感 B-roll + 真人采访/授权素材 + Qwen3-TTS 0.6B 旁白 + ACE-Step 1.5 配乐。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 5B 做 B-roll + 真人采访/授权素材 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档用 Wan 2.2 5B 或 HunyuanVideo 1.5（非欧美）；C 档不生成画面，靠真实素材、授权图库与 SVG/Blender 数据图。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：采访与员工出镜需肖像/声音授权；配乐选 ACE-Step 1.5（MIT），TTS 仅用已授权合成音色；LTX 需登记非竞争与 AI 披露；若用 Stable Audio 3 需 <US$1M 并注册。

## 模板与复现包：下载后先跑 5 秒
- 一键复现包（文本包）：`/repro/P2-brand-corporate-repro-pack.zip`，包含 brief、提示词表、交片核对表、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 企业 / 品牌 / 机构形象复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“交片核对表”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P2-brand-corporate/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 接下来读什么、用哪些素材（含来源）
- LTX-2.5 许可说明：https://ltx.io/model/license
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（企业 / 品牌 / 机构形象）
> 状态说明：2027-01-02 已补齐全片——主样片为 42.8 秒《山岚茶事》完整成片（6 镜，1920×1080 / 24fps，中英双语旁白与字幕，Qwen-Image 2512 + LTX-2.5 + Qwen3-TTS 0.6B + ACE-Step 1.5 XL 全部在本机生成，QC 7/7）；另保留 16.8 秒原证据剪辑（evidence-16s.mp4）、同首帧 LTX-2.5 / Wan 2.2 5B A/B、13.2 秒路线对照、16.8 秒竖屏与 12 秒零条件降级分支。人物、品牌、地点与档案均为原创虚构，AI 合成；2027-01-01 起公开样片不含 H3 镜头。
