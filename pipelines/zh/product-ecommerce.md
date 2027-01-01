---
title: "产品展示 / 电商广告：本地 AI 视频管线（P3）"
summary: "产品本体优先实拍、让 AI 只做微动、光影与场景：15/30 秒电商广告的 6–12 镜结构、标签零变形检查、多比例安全区、拟音节奏与广告合规审签。"
lang: zh
slug: pipeline-product-ecommerce
section: pipelines
type: pipeline
pipeline_id: P3
pipeline_order: 3
pipeline_slug: product-ecommerce
pipeline_group: commerce
pipeline_status: evidence
premium_stack: "LTX-2.5（A 档，<US$10M）做 hero/微距微动 + 实拍产品图与 Qwen-Image-Edit 2511 场景合成 + Qwen3-TTS 0.6B 口播 + ACE-Step 1.5 配乐。"
zero_stack: "Wan 2.2 5B I2V 做微动 + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。"
budget_stack: "B 档用 Wan 2.2 5B 720p + FLUX 3 Klein（仅 <US$5M）做多参考；C 档用实拍/静态图 + FFmpeg 运镜 + 2D 动效字卡。"
license_note: "FLUX 3 Klein 需主体及关联方年营收 <US$5M、内容审核与 AI 披露；H3-Image 排除美欧英韩且需 <US$20M；MiniMax Music 3 需 <US$20M 并显示 MiniMax-Music3；Stable Audio 3 仅 <US$1M 且需注册。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P3 · 产品展示 / 电商广告"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-brand-corporate","ai.pipeline-talking-head-ugc"]
---
## 先看结论（含适用与不适用）：产品展示 / 电商广告怎么从立项走到交付

产品广告的底线是“瓶子还是那个瓶子、标签一个字都不能变”。本地 AI 的正确位置是补背景、补光线、做受控微动，而不是重画包装；每镜只允许一个动作，失败就退回实拍或静态图加运镜。

- **A 档主选（满足条件）**：LTX-2.5（A 档，<US$10M）做 hero/微距微动 + 实拍产品图与 Qwen-Image-Edit 2511 场景合成 + Qwen3-TTS 0.6B 口播 + ACE-Step 1.5 配乐。
- **零条件降级**：Wan 2.2 5B I2V 做微动 + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。
- **B / C 档路线**：B 档用 Wan 2.2 5B 720p + FLUX 3 Klein（仅 <US$5M）做多参考；C 档用实拍/静态图 + FFmpeg 运镜 + 2D 动效字卡。
- **许可与市场提醒**：FLUX 3 Klein 需主体及关联方年营收 <US$5M、内容审核与 AI 披露；H3-Image 排除美欧英韩且需 <US$20M；MiniMax Music 3 需 <US$20M 并显示 MiniMax-Music3；Stable Audio 3 仅 <US$1M 且需注册。

**适合**：有真实产品图/样品的电商主图视频、详情页短片、食品美妆饮品与 3C 配件广告。**不适合**：没有实物与检测依据却要宣称功效的产品；必须展示复杂手部操作的使用教程（优先实拍）。**前提**：产品标签、价格、容量、颜色与活动规则必须后期人工核验，不得让模型生成终版包装字。

## 开工顺序：5 步走到第一条可审片

1. 收齐产品实拍图、包装参数、检测报告与活动规则，列出“绝不能让 AI 改”的标签、颜色和功效边界。
2. 先写 15 秒骨架（钩子、hero、2–3 个卖点、证据、CTA），再扩 30 秒；每个卖点绑定一条证据。
3. 分镜按 hero、细节、使用、场景、对比、CTA 六类出 6–12 镜，同时画好 9:16 / 1:1 / 4:5 / 16:9 安全区。
4. 产品本体用原图或实拍，AI 只做背景、光线与微动；每镜只放一个动作，手部与标签逐帧检查。
5. 剪辑卡 3 秒钩子与卖点节奏，字幕/价格/标签全部矢量叠加，逐项核字后导出多比例版本。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（产品展示 / 电商广告）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做产品展示 / 电商广告时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；产品资料/成分/功效证据表；许可表 | 手工 brief + 产品真实性清单 | Qwen3 8B 查漏 | 先收实拍图/包装参数/检测报告；明确不能夸大的功效、不能生成的包装字 |
| 01 故事 | 人工卖点排序；Qwen3；Qwen2.5 | 人工：钩子→hero→2–3 卖点→证据→CTA | Qwen3 8B 生成 15 秒/30 秒双版 | 卖点按“用户可感知”排序；每个卖点绑定证据；先写 15 秒骨架再扩 30 秒 |
| 02 剧本 | 广告脚本模板；Qwen3；Qwen3-TTS 试读 | 人工 15/30 秒口播/字幕稿 + TTS 试读 | Qwen3 14B 润色；Qwen3-TTS 0.6B 试读 | 每句短、含利益点；不允许绝对化/医疗化/虚假对比；口播按时长试读 |
| 03 分镜 | 产品 shotlist 模板；Qwen3；Qwen2.5 | 手工 6–12 镜：hero/细节/使用/场景/对比/CTA；多比例安全区 | Qwen3 8B 润色 | 每镜标产品角度/手部动作/是否实拍；产品标签与价格留给后期；9:16 安全区留白 |
| 04 关键帧 | 实拍产品图；Qwen-Image 2512；Qwen-Image-Edit 2511；FLUX 3 Klein（<$5M）；MiniMax-H3-Image（非美欧英韩限定地区）；MOSS-Image；Z-Image Turbo | 真实产品图 + Qwen-Image-Edit 2511 做一致性场景/局部修订；Qwen-Image 2512 做背景 | FLUX 3 Klein（<$5M，4K/10 参考）；H3-Image（非美欧英韩限定地区/高配）；Z-Image Turbo 草图 | 产品本体优先实拍/低重绘；生成只补背景与光线；瓶型/标签/容量/颜色零变形；包装文字后期叠 |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3（英文）；ACE-Step 1.5；MiniMax Music 3（<$20M）；Stable Audio 3（<$1M）；MOSS-SoundEffect/自制；faster-whisper | Qwen3-TTS 0.6B 口播；ACE-Step 1.5 配乐；MOSS/自制音效（开盖/蒸汽/水声） | 0.6B/CosyVoice 3；MOSS-SoundEffect；Stable Audio 3 SFX | 食品/美妆靠真实拟音与节奏；BGM 不压口播；不用未授权声音克隆 |
| 06 镜头生成 | LTX-2.5；Wan 2.2 5B；Kandinsky 6.0；H3（口播变体）；Wan 2.2 S2V（口播） | LTX-2.5 做 hero/微距/光影微动（A，<$10M） | Wan 2.2 5B I2V（零条件/B）；Kandinsky 6.0（MIT 音画） | 产品需要“微动而非大动”：转台/推拉/倒液/蒸汽；每镜只做 1 个动作；手部与标签逐帧检查，失败换实拍/静态图+运镜 |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Blender（可选） | FFmpeg 卡点 + 多版本自动导出 | Kdenlive 手工精剪 | 3 秒钩子，15/30 秒双版；每个卖点≤3 秒；价格/活动落版≤2 秒但可读 |
| 08 导出 | faster-whisper；FFmpeg loudnorm；Inkscape 字卡；SeedVR2/SeedVR2 可选；OFL 字体 | FFmpeg 输出 9:16/1:1/4:5/16:9；字幕/价格/标签矢量叠加；−14 LUFS 或平台值 | SeedVR2 放大产品细节 | 产品字/价格/活动规则逐项人工核；0 错字；0 标签变形；字幕避让平台 UI |
| 09 交付 | 归档脚本；许可台账；decision-log；平台规格矩阵 | 六件套 + 产品素材授权/实拍源文件 + 多比例版本 + 合规审稿 | 无字幕/多语言版 | 保留产品实拍原图/生成源/成片映射；广告法用词审签留痕；记录生成模型与人工修图范围 |

## 真实样例与案例复盘：怎样判断这条管线做对了

比如一条 15 秒护肤精华广告：0–3 秒滴管滴落微距，3–7 秒瓶身转台 hero，7–11 秒上脸质地特写，11–13 秒成分证据字卡，13–15 秒价格与 CTA。共 8 镜；产品瓶身由实拍图 + Qwen-Image-Edit 2511 只换背景，LTX 只生成滴落与光斑；字幕逐字核对，9:16 与 1:1 两版同时交付。

## 失败修复手册：常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 瓶身标签出现乱码或变形 | 让图像/视频模型重画包装或生成终版文字 | 产品本体用原始实拍图，背景与光效单独生成 | 标签、价格、功效字全部后期矢量叠并逐字审 |
| 手部拿取动作扭曲 | 微动镜头给了复杂手部交互 | 改为单动作、少手指入画或直接实拍手部 | 仍不稳就退回静态产品图 + FFmpeg 推拉 |
| 视频被平台判定夸大宣传 | 脚本写了绝对化或医疗化用词 | 逐句对照广告法与检测报告删改 | 把证据作为字幕卡显式呈现并留审签记录 |

## 验收清单

- [ ] 瓶型、标签、颜色、容量与实物 100% 一致
- [ ] 价格/活动规则/功效字零错字且已审签
- [ ] 每镜只有一个主动作，手部无畸形
- [ ] 9:16 / 1:1 / 4:5 / 16:9 安全区均完整
- [ ] 字幕与平台 UI 不冲突，声音在 −14 LUFS 或平台值
- [ ] 交付包保留实拍原图与生成源的映射表

## 输入准备清单：开工前必须凑齐的 5 类材料

- **创意与脚本**：做产品展示 / 电商广告时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“验收清单”的指标先抄进 brief。本页样例定位：产品展示 / 电商广告：本地 AI 视频管线（P3）。
- **参考与素材**：产品展示 / 电商广告要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 5B I2V 做微动 + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；产品展示 / 电商广告先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`product-ecommerce/brief.md`、`product-ecommerce/prompts.csv`、`product-ecommerce/audio/`、`product-ecommerce/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 产品展示 / 电商广告的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | LTX-2.5（A 档，<US$10M）做 hero/微距微动 + 实拍产品图与 Qwen-Image-Edit 2511 场景合成 + Qwen3-TTS 0.6B 口播 + ACE-Step 1.5 配乐。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 5B I2V 做微动 + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档用 Wan 2.2 5B 720p + FLUX 3 Klein（仅 <US$5M）做多参考；C 档用实拍/静态图 + FFmpeg 运镜 + 2D 动效字卡。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：FLUX 3 Klein 需主体及关联方年营收 <US$5M、内容审核与 AI 披露；H3-Image 排除美欧英韩且需 <US$20M；MiniMax Music 3 需 <US$20M 并显示 MiniMax-Music3；Stable Audio 3 仅 <US$1M 且需注册。

## 模板与复现包：拿到就能跑

- 一键复现包（文本包）：`/repro/P3-product-ecommerce-repro-pack.zip`，包含 brief、提示词表、验收清单、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 产品展示 / 电商广告复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“验收清单”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P3-product-ecommerce/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 相关素材与下一步（含参考来源）

- LTX-2.5 许可说明：https://ltx.io/model/license
- FLUX 3 Klein 发布说明：https://bfl.ai/blog/flux-3-image-klein/
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（产品展示 / 电商广告）
> 状态说明：本页已附本地实跑记录与可公开样片/分支（主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 LTX-2.5 vs Wan 2.2 5B A/B 与图像模型分镜对照，P8 另有原创歌曲；2027-01-01 起公开样片不含 H3 镜头）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
