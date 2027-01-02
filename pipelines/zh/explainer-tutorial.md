---
title: "知识讲解 / 教程 / 科普：本地 AI 视频管线（P9）"
summary: "信息准确高于画面炫技：真实录屏与 SVG 矢量图做骨架，AI 只做概念插图和比喻镜头；含问题链讲稿、术语发音、来源引用与版本日期核验。"
lang: zh
slug: pipeline-explainer-tutorial
section: pipelines
type: pipeline
pipeline_id: P9
pipeline_order: 9
pipeline_slug: explainer-tutorial
pipeline_group: music
pipeline_status: evidence
premium_stack: "真实录屏 + Inkscape SVG 图表 + Qwen-Image 2512 概念插图 + Qwen3-TTS 0.6B 讲解+ ACE-Step 1.5 轻配乐。"
zero_stack: "录屏/SVG/Blender + Qwen-Image 2512 或 Z-Image Turbo 插图 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。"
budget_stack: "B 档：Z-Image Turbo 草图 + Wan 2.2 5B 少量 B-roll；C 档：纯录屏 + SVG 图表 + 旁白 + FFmpeg 剪辑，完全不用视频扩散。"
license_note: "Qwen-Image、Z-Image、Qwen3-TTS、ACE-Step 1.5（MIT）、MOSS-SoundEffect 均为零条件；Stable Audio 3 仅 <US$1M 且需注册；引用他人截图/图表/论文图必须核对授权与署名。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P9 · 知识讲解 / 教程 / 科普"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-music-video","ai.pipeline-documentary-archive"]
---
## 知识讲解 / 教程 / 科普：从立项到交片的实做顺序
知识片的主角是信息，不是生成画面。公式、代码、数字、UI 一旦让图像模型代画，错误就会被放大；正确路线是先用录屏、SVG/Inkscape 图表把骨架搭稳，再用 Qwen-Image/Z-Image 做比喻插图，把算力省给真正需要的镜头。

- **A 档主选（满足条件）**：真实录屏 + Inkscape SVG 图表 + Qwen-Image 2512 概念插图 + Qwen3-TTS 0.6B 讲解+ ACE-Step 1.5 轻配乐。
- **零条件降级**：录屏/SVG/Blender + Qwen-Image 2512 或 Z-Image Turbo 插图 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。
- **B / C 档路线**：B 档：Z-Image Turbo 草图 + Wan 2.2 5B 少量 B-roll；C 档：纯录屏 + SVG 图表 + 旁白 + FFmpeg 剪辑，完全不用视频扩散。
- **许可与市场提醒**：Qwen-Image、Z-Image、Qwen3-TTS、ACE-Step 1.5（MIT）、MOSS-SoundEffect 均为零条件；Stable Audio 3 仅 <US$1M 且需注册；引用他人截图/图表/论文图必须核对授权与署名。

**适合**：软件教程、知识科普、课程切片、B2B 产品培训、工作流演示。**不适合**：医疗、法律、金融等需要持牌专业意见却无专业审核的内容；必须实拍实验验证的过程。**前提**：每条事实/数据/代码标注来源与版本日期，涉及专业领域加免责声明并经专业审阅。

## 开工顺序：5 步走到第一条可审片

1. 写清“看完能做什么”、受众基础、权威来源与版本日期；医疗/法律/金融主题列免责声明与专业审阅人。
2. 用问题链搭讲稿：问题钩子→先给结论/知识地图→3–5 步拆解→常见错误→总结；每步只解决一个问题。
3. 每步先选“画面证据”：真实录屏、SVG 图表或实拍；公式/代码/UI 必须真实采集或矢量，AI 只做插图与 B-roll。
4. 旁白按讲解语气试听，术语、缩写、数字读法逐一校对；配乐轻、不抢人声，必要时加轻声提示音。
5. 逐句字幕 + 术语表 + 引用角标 + 版本日期；公式/代码/数字二次复核，交付讲稿与图表源文件便于更新。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（知识讲解 / 教程 / 科普）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做知识讲解 / 教程 / 科普时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；来源/事实/日期清单；许可表 | 手工：学习目标 + 受众基础 + 权威来源 + 免责声明 | Qwen3 8B 查漏 | 先写“看完能做什么”；列来源/版本日期；医疗/法律/金融等需免责声明与专业审核 |
| 01 故事 | 人工问题链；Qwen3 14B/8B；Qwen2.5 | 人工：问题钩子→先给结论/地图→3–5 步拆解→常见错误→总结 | Qwen3 14B 备选大纲 | 先给结构再讲细节；每一步只解决一个问题；避免术语堆砌 |
| 02 剧本 | 讲稿模板；Qwen3；Qwen3-TTS 试读 | 人工口语讲稿 + Qwen3-TTS 试读 | Qwen3 14B 润色；VoxCPM2 多语言 | 口语化短句；数字/公式/代码/专名逐项核；每步配一句“为什么” |
| 03 分镜 | 录屏/图表/口播/AI 插图镜头表；Qwen3；Qwen2.5 | 手工：一步一画面，录屏+SVG 图表为主，AI 只做插图/B-roll | Qwen3 8B 补图例 | 先写“画面证据”（录屏/图表）再决定哪镜用 AI；公式/代码/UI 必须真实录屏或矢量 |
| 04 关键帧 | Inkscape/SVG 图表；Qwen-Image 2512；Z-Image Turbo；MOSS-Image；Qwen-Image 2512（信息图/设计） | SVG/Inkscape 做图表/流程/公式；Qwen-Image 2512/Z-Image Turbo 做概念插图 | MOSS-Image/Qwen-Image 2512 做信息图/透明素材；不用 AI 生成最终文字 | AI 不擅长精确公式/代码/数字/UI；矢量重绘最可靠；如用 AI 插图，后期加标注 |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3（英文）；ACE-Step 1.5；MOSS-SoundEffect；faster-whisper | Qwen3-TTS 0.6B（中文）/CosyVoice 3（英文）；ACE-Step 1.5 轻配乐；MOSS 轻音效 | 0.6B CPU；VoxCPM2 多语言；faster-whisper 字幕 | 讲解要清晰平稳、语速适中；配乐轻、不抢人声；术语发音试听 |
| 06 镜头生成 | 真实屏幕录制；Wan 2.2 5B；LTX-2.5；Kandinsky 6.0（可选）；H3（对白/口播备选，本片不需要） | 真实录屏/实拍 + Wan 2.2 5B/LTX-2.5 少量 B-roll 与转场 | Kandinsky 6.0（MIT 音画）；纯 SVG/Blender 动画 | 知识片的主角是信息，不是生成画面；AI 只补无法拍摄的比喻镜头；不需要 H3 对白 |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Screen recording tool; Blender 可选 | FFmpeg 一步一屏切分 + Kdenlive 精剪 | 录屏软件 + Shotcut | 每个步骤画面停留可读；关键结论加字卡；不堆转场；章节清晰 |
| 08 导出 | faster-whisper/Qwen3-ASR；FFmpeg loudnorm；Inkscape 术语/引用角标；OFL 字体 | 字幕 + 术语表 + 引用/来源角标 + 版本日期；1080p | 多语言字幕 | 字幕与口播一致；公式/代码/数字逐项复核；引用可点击/可查；更新版本号 |
| 09 交付 | 归档脚本；来源与引用清单；事实核查表；许可台账；decision-log | 六件套 + 讲稿/引用清单/图表源文件 + 录制原素材 | 课程包/切片版 | 事实核查签核；引用来源与日期；免责声明；保留工程文件可更新 |

## 看一条真样片：怎样算做对
比如一条 6 分钟的“Excel 数据透视表入门”：真实录屏占 70%，SVG 图表占 15%，Qwen-Image 2512 概念插图占 10%，Wan 2.2 5B 转场 B-roll 占 5%；全片 7 个步骤、1 张知识地图、1 个常见错误对照表；旁白用 Qwen3-TTS 0.6B，语速约每分钟 220 字；字幕附术语表与 Excel 版本号，交付含讲稿、SVG 与素材清单。

## 翻车了怎么修：常见失败与补救
| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 公式、代码或数字被 AI 写错 | 让图像模型直接生成公式/代码/数据图 | 改用录屏、SVG 或真实图表截图重做 | 二次人工复核并加来源与版本日期 |
| 观众听完还是不会做 | 讲稿堆术语，没有按操作步骤拆解 | 改成问题链 + 每步一个画面证据 | 补常见错误对照与可暂停的演示画面 |
| 术语读错、字幕错字多 | 只信 TTS 默认发音或 ASR 直接出字幕 | 建术语读音表，人工逐句听校字幕 | 专名/缩写加入 TTS 提示或换读音版本 |

## 交片前逐项核对
- [ ] 学习目标、受众基础与版本日期明确
- [ ] 公式/代码/数字/UI 均为真实录屏或矢量，无 AI 生成错误
- [ ] 每个关键结论都有来源角标，引用可查
- [ ] 术语发音与字幕逐句校对，错字为 0
- [ ] 配乐不抢人声，步骤画面停留足够可读
- [ ] 交付包含讲稿、SVG/图表源与引用清单，专业主题已审阅

## 开工前先备齐这 5 类材料
- **创意与脚本**：做知识讲解 / 教程 / 科普时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“交片核对表”的指标先抄进 brief。本页样例定位：知识讲解 / 教程 / 科普：本地 AI 视频管线（P9）。
- **参考与素材**：知识讲解 / 教程 / 科普要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（录屏/SVG/Blender + Qwen-Image 2512 或 Z-Image Turbo 插图 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；知识讲解 / 教程 / 科普先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`explainer-tutorial/brief.md`、`explainer-tutorial/prompts.csv`、`explainer-tutorial/audio/`、`explainer-tutorial/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 知识讲解 / 教程 / 科普的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | 真实录屏 + Inkscape SVG 图表 + Qwen-Image 2512 概念插图 + Qwen3-TTS 0.6B 讲解+ ACE-Step 1.5 轻配乐。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | 录屏/SVG/Blender + Qwen-Image 2512 或 Z-Image Turbo 插图 + Qwen3-TTS 0.6B + ACE-Step 1.5，零附加条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档：Z-Image Turbo 草图 + Wan 2.2 5B 少量 B-roll；C 档：纯录屏 + SVG 图表 + 旁白 + FFmpeg 剪辑，完全不用视频扩散。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：Qwen-Image、Z-Image、Qwen3-TTS、ACE-Step 1.5（MIT）、MOSS-SoundEffect 均为零条件；Stable Audio 3 仅 <US$1M 且需注册；引用他人截图/图表/论文图必须核对授权与署名。

## 模板与复现包：下载后先跑 5 秒
- 一键复现包（文本包）：`/repro/P9-explainer-tutorial-repro-pack.zip`，包含 brief、提示词表、交片核对表、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 知识讲解 / 教程 / 科普复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“交片核对表”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P9-explainer-tutorial/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 接下来读什么、用哪些素材（含来源）
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（知识讲解 / 教程 / 科普）
> 状态说明：2027-01-02 已补齐全片——主样片为 46.8 秒《一条本地 AI 视频的诞生》完整成片（6 镜，1920×1080 / 24fps，中英双语旁白与字幕，Qwen-Image 2512 + LTX-2.5 + Qwen3-TTS 0.6B + ACE-Step 1.5 XL 全部在本机生成，QC 7/7）；另保留 16.8 秒原证据剪辑（evidence-16s.mp4）、同首帧 LTX-2.5 / Wan 2.2 5B A/B、13.2 秒路线对照、16.8 秒竖屏与 12 秒零条件降级分支。人物、品牌、地点与档案均为原创虚构，AI 合成；2027-01-01 起公开样片不含 H3 镜头。
