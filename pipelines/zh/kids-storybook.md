---
title: "儿童 / 亲子 / 绘本故事：本地 AI 视频管线（P6）"
summary: "适龄、安全、低运动与统一画风优先：把温暖短句、慢分镜、低运动 Wan 2.2 5B、柔和声音与家长审看表组合成 1–3 分钟亲子绘本片。"
lang: zh
slug: pipeline-kids-storybook
section: pipelines
type: pipeline
pipeline_id: P6
pipeline_order: 6
pipeline_slug: kids-storybook
pipeline_group: family
pipeline_status: evidence
premium_stack: "Wan 2.2 5B 低运动 I2V（Apache-2.0）+ Qwen-Image 2512 角色锚点 + Qwen3-TTS 0.6B 温柔旁白 + ACE-Step 1.5 轻配乐；可选 LTX-2.5（<US$10M）补光影空镜。"
zero_stack: "Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper，全程 Apache-2.0/MIT 零附加条件。"
budget_stack: "B 档：Z-Image Base + 风格 LoRA 做统一画风，Wan 2.2 5B 576p/720p；可选 HunyuanVideo 1.5（非欧美）。C 档：静态绘本插画 + FFmpeg 平移缩放 + 旁白音乐。"
license_note: "Wan 2.2、Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）、MOSS-SoundEffect 均为零条件；LTX 需 <US$10M 与 AI 披露；Hunyuan 排除 EU/UK/韩国；不使用任何未授权卡通角色、儿歌或配音。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P6 · 儿童 / 亲子 / 绘本故事"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-vertical-drama","ai.pipeline-animation-comic"]
---
## 儿童 / 亲子 / 绘本故事：从立项到交片的实做顺序
儿童内容的第一原则是“不吓人、不失控、不抄袭”。画风统一、动作小、镜头慢比任何炫技都重要；Wan 2.2 5B 的低运动图生视频最稳且 Apache-2.0 零条件，LTX 只用来补光影氛围。角色要圆润、表情温和、同一件衣服从片头穿到片尾。

- **A 档主选（满足条件）**：Wan 2.2 5B 低运动 I2V（Apache-2.0）+ Qwen-Image 2512 角色锚点 + Qwen3-TTS 0.6B 温柔旁白 + ACE-Step 1.5 轻配乐；可选 LTX-2.5（<US$10M）补光影空镜。
- **零条件降级**：Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper，全程 Apache-2.0/MIT 零附加条件。
- **B / C 档路线**：B 档：Z-Image Base + 风格 LoRA 做统一画风，Wan 2.2 5B 576p/720p；可选 HunyuanVideo 1.5（非欧美）。C 档：静态绘本插画 + FFmpeg 平移缩放 + 旁白音乐。
- **许可与市场提醒**：Wan 2.2、Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）、MOSS-SoundEffect 均为零条件；LTX 需 <US$10M 与 AI 披露；Hunyuan 排除 EU/UK/韩国；不使用任何未授权卡通角色、儿歌或配音。

**适合**：3–9 岁绘本故事、睡前故事、亲子科普、幼儿园/小学主题短片。**不适合**：有恐怖形象、快速闪烁、暴力冲突或诱导消费的内容；用未授权卡通 IP 做二创；需要复杂跑跳打斗的动画（转 P7 有限动画）。**前提**：先定适龄分级与安全边界，最终由家长/老师审看；不收集儿童个人信息。

## 开工顺序：5 步走到第一条可审片

1. 先定适龄（如 3–6 岁/6–9 岁）、片长 1–3 分钟、价值主题与禁用清单（无暴力、无恐怖、无闪烁、无诱导消费）。
2. 用“温暖开场→小问题→尝试/小波折→解决→晚安/价值”写故事，旁白每句 12–15 字以内，多重复句。
3. 做角色/场景锚点与色板，角色圆润、色彩柔和；慢分镜每镜 4–8 秒，每屏只讲一件事。
4. 镜头只用眨眼、呼吸、轻微头动、翻页等低运动；声音选温柔音色、轻配乐，不用突发低频或尖啸。
5. 剪辑用柔和叠化，字幕大而短，家长/老师按审看表逐项检查后再发布。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法（儿童 / 亲子 / 绘本故事）：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。做儿童 / 亲子 / 绘本故事时，每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；儿童安全/适龄清单；许可表 | 手工 brief + 年龄分级 + 安全边界 + 版权 IP 禁用表 | Qwen3 8B 查漏 | 先定 3–6 岁/6–9 岁等适龄；明确无暴力、无恐怖、无闪烁、无诱导消费；不用未授权卡通 IP |
| 01 故事 | 人工主题；Qwen3 14B/8B；Qwen2.5 | 人工：温暖开场→小问题→尝试/小波折→解决→正向价值/晚安 | Qwen3 14B 备选桥段 | 冲突要小、可理解；重复句式；每 20–30 秒一个情绪/认知点；家长先读一遍 |
| 02 剧本 | 绘本旁白模板；Qwen3；Qwen3-TTS 试读 | 人工短句旁白 + 重复句 + 角色对白 | Qwen3 8B 润色；CosyVoice 3 英文试读 | 每句≤12–15 字；无恐吓词；多用拟声与动作；TTS 试听语速≤适中 |
| 03 分镜 | 慢分镜模板；Qwen3；Qwen2.5 | 手工慢分镜：每镜 4–8 秒，明亮构图，角色正面/中景 | Qwen3 8B 润色 | 每屏只讲一件事；转场柔和；避免突然推近/快闪/镜头旋转；安全区留字幕 |
| 04 关键帧 | Qwen-Image 2512；Qwen-Image-Edit 2511；Z-Image Base/Turbo；MOSS-Image；Qwen-Image 2512（设计元素） | Qwen-Image 2512 角色/场景锚点 + Qwen-Image-Edit 2511 锁表情/配色 | Z-Image Base + 风格 LoRA（统一画风）；MOSS-Image 绘本文本版式草图 | 角色圆润、表情温和、色彩柔和；同一角色比例/服饰/配色一致；最终文字用 OFL 字体后期排 |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3（英文）；ACE-Step 1.5；MOSS-SoundEffect/自制；faster-whisper | Qwen3-TTS 0.6B 温柔音色（或 0.6B）；ACE-Step 1.5 轻配乐；MOSS/自制轻柔音效 | CosyVoice 3 英文；VoxCPM2 多语言；Stable Audio 3（<$1M）环境 | 语速慢、语气暖、无突兀音效；配乐音量低于旁白；不用吓人低频/尖啸 |
| 06 镜头生成 | Wan 2.2 5B；LTX-2.5；Kandinsky 6.0；Hunyuan 1.5；H3（环境声/表演备选） | Wan 2.2 5B I2V 低运动（Apache-2.0，B/A） | LTX-2.5（A，<$10M，光影）；Kandinsky 6.0（MIT，口型/音乐）；B 档 Hunyuan 1.5（非欧美） | 儿童内容最怕动作失控/画风突变；Wan 5B 稳且零条件；只做眨眼/呼吸/轻微头动/翻页；不做快速大动作 |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Audacity | FFmpeg 慢切 + 柔和叠化 | Kdenlive 手工精剪 | 镜头 4–8 秒；转场以淡入淡出/匹配动作；不发抖；每 30 秒有一次视觉小变化防走神 |
| 08 导出 | faster-whisper；FFmpeg loudnorm；Inkscape 大字幕/拼音；SeedVR2/Real-CUGAN；OFL 字体 | FFmpeg 字幕（可选拼音）+ 轻柔混音 + 封面；1080p | Real-CUGAN 动画放大；SeedVR2 轻度修复 | 无闪烁画面；字幕大、短、停留久；音量不过响；片头/片尾安全提示；家长审看 |
| 09 交付 | 归档脚本；儿童安全清单；家长审看表；许可台账；decision-log | 六件套 + 故事文本 + 角色板 + 家长审看单 + 版权清单 | 英文/多语言版 | 价值导向/安全审核留痕；无未授权 IP/音乐；不收集儿童隐私；平台儿童模式标注 |

## 看一条真样片：怎样算做对
比如 2 分钟绘本《小刺猬借雨伞》：4 个角色、3 个场景、22 镜（平均 5.5 秒），旁白 26 句，每句不超过 15 字。Qwen-Image 2512 先出 6 张锚点；Wan 2.2 5B 只做呼吸与眨眼微动；Qwen3-TTS 0.6B 温柔音色；配乐 −24 LUFS 给旁白让位；家长审看表确认无闪烁、无吓人音效、字幕每屏不超过 12 字后发布。

## 翻车了怎么修：常见失败与补救
| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 角色一会儿圆一会儿写实 | 混用写实模型和卡通模型，或每镜重写风格词 | 固定同一模型、同一画风 LoRA、同一色板 | 只保留通过锚点比对的首帧 |
| 画面动作太快、孩子看着累 | 给儿童镜头的运动幅度过大或切得太碎 | 回到 4–8 秒慢镜与眨眼/呼吸微动 | 去掉快闪转场与旋转镜头 |
| 配乐/音效吓到孩子 | 低频冲击、突然大声或尖啸音效 | 换轻配乐并整体降 6 dB | 家长戴耳机完整看一遍再定稿 |

## 交片前逐项核对
- [ ] 适龄与安全边界明确，无暴力/恐怖/闪烁/消费诱导
- [ ] 角色造型、配色、服装全片一致
- [ ] 字幕大、短、停留久，低龄版可加拼音
- [ ] 无未授权卡通 IP、儿歌或配音
- [ ] 响度温和、无突发吓人音效
- [ ] 家长/老师审看表已签字，隐私信息已移除

## 开工前先备齐这 5 类材料
- **创意与脚本**：做儿童 / 亲子 / 绘本故事时，先用一页 brief 写清成片目标、时长、画幅与必须出现/禁止出现的内容；把下方“交片核对表”的指标先抄进 brief。本页样例定位：儿童 / 亲子 / 绘本故事：本地 AI 视频管线（P6）。
- **参考与素材**：儿童 / 亲子 / 绘本故事要列出参考片、角色/场景参考图、授权实拍或图库；没有授权的素材一律不用，来源与许可写进交付清单。
- **模型与权重**：按下方“模型与许可核对表”确认本地权重已下载并校验 SHA-256；先准备零条件降级栈（Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper，全程 Apache-2.0/MIT 零附加条件。），主栈被许可或显存卡住时可直接切换。
- **硬件与工程**：硬件档 A/B/C；儿童 / 亲子 / 绘本故事先用 5 秒 smoke 验证显存、编码与音频输出，再跑完整分镜/曲目，不要直接全量。
- **目录与版本**：`kids-storybook/brief.md`、`kids-storybook/prompts.csv`、`kids-storybook/audio/`、`kids-storybook/out/`；每次改动用 v1/v2 版本号，不覆盖上一版。

## 路线分支树与选路

- 儿童 / 亲子 / 绘本故事的主样片分支与备选分支见本页上方样片区与管线分支中心。

## 模型与许可核对表

| 档位 | 模型栈 | 何时选它 | 核对要点 |
| --- | --- | --- | --- |
| 主选（画质优先） | Wan 2.2 5B 低运动 I2V（Apache-2.0）+ Qwen-Image 2512 角色锚点 + Qwen3-TTS 0.6B 温柔旁白 + ACE-Step 1.5 轻配乐；可选 LTX-2.5（<US$10M）补光影空镜。 | 默认首选；显存与时间允许时把画质拉满 | 逐项核对附条件：年营收阈值、强制署名、AI 披露、地域/用途限制；查 `generator/v5/data/local-model-license-registry.json` |
| 零条件（免费商用最稳） | Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper，全程 Apache-2.0/MIT 零附加条件。 | 发布主体/渠道不满足附条件、或要进 CC BY 4.0 免费素材包时 | 全部 MIT/Apache/CC 兼容，可公开可商用；仍需披露 AI 生成 |
| B / C 降级 | B 档：Z-Image Base + 风格 LoRA 做统一画风，Wan 2.2 5B 576p/720p；可选 HunyuanVideo 1.5（非欧美）。C 档：静态绘本插画 + FFmpeg 平移缩放 + 旁白音乐。 | 显存/耗时不足或需要快速交付 | 降级不降交付底线：保持同规格编码、字幕可读、响度达标 |

**本管线许可登记原文**：Wan 2.2、Qwen-Image、Qwen3-TTS、ACE-Step 1.5（MIT）、MOSS-SoundEffect 均为零条件；LTX 需 <US$10M 与 AI 披露；Hunyuan 排除 EU/UK/韩国；不使用任何未授权卡通角色、儿歌或配音。

## 模板与复现包：下载后先跑 5 秒
- 一键复现包（文本包）：`/repro/P6-kids-storybook-repro-pack.zip`，包含 brief、提示词表、交片核对表、模板与校验和；音频/视频大文件按 Release 清单单独托管，不进 Git。
- 儿童 / 亲子 / 绘本故事复现顺序：解压 → 读 README → 先跑 5 秒 smoke → 对照“交片核对表”逐项打勾 → 再按自己的 brief 替换变量，不要改管线骨架。
- 本页对应的样片与分支真实文件位于 `/pipelines/assets/P6-kids-storybook/`（按计划托管在 Release / 静态资源，不进入 Git 仓库）。

## 接下来读什么、用哪些素材（含来源）
- Wan 2.2 官方仓库：https://github.com/Wan-Video/Wan2.2
- Qwen-Image 官方仓库：https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[24 条管线与选型器](/pipelines/)（儿童 / 亲子 / 绘本故事）
> 状态说明：2027-01-02 已补齐全片——主样片为 40.5 秒《小满的纸飞机》完整成片（6 镜，1920×1080 / 24fps，中英双语旁白与字幕，Qwen-Image 2512 + LTX-2.5 + Qwen3-TTS 0.6B + ACE-Step 1.5 XL 全部在本机生成，QC 7/7）；另保留 16.8 秒原证据剪辑（evidence-16s.mp4）、同首帧 LTX-2.5 / Wan 2.2 5B A/B、13.2 秒路线对照、16.8 秒竖屏与 12 秒零条件降级分支。人物、品牌、地点与档案均为原创虚构，AI 合成；2027-01-01 起公开样片不含 H3 镜头。
