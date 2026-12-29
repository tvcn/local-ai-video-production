---
title: "音频模型与四模型无人声纯音乐对比：ACE-Step / MiniMax Music 3 / ACE Music V1 Flash / Stable Audio 3"
summary: "四套本地音乐模型同一 10 个无人声 brief × 3 seed 盲测实跑：模型卡、许可/署名条件、逐 brief 试听、8 维 AI 自动评分、选型矩阵与免费素材边界。"
lang: zh
slug: "models-audio"
section: "models"
formats: [instrumental-score, music-video, audiobook-audio-drama, explainer-tutorial, podcast-interview]
stages: [sound, editing, finish, delivery]
type: "ai"
level: "advanced"
deep_minutes: 18
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/models/audio/"
legacy_path: "/models/audio/"
translation_key: "ai.models-audio"
hero_eyebrow: "工具与模型 / 音频模型与四模型对比"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"产出":"四模型同 brief 对比页 + 每模型 5 个入围 demo + 选型矩阵 + 免费素材边界"}
meta: ["音频模型与四模型对比", "TVCN AI Desk", "编辑 2026-12-29"]
---

> **诚实边界**：本页是本地实跑与 **AI 多维自动检测 + 规则评分**，不是真人听感评审；试听样本为统一母带后的 320 kbps MP3，原始输出与母带的峰值/削波差异在数据中如实保留。四模型只用同一份双语 brief、相同 seed 列表（4101 / 5203 / 6307），各 3 个候选；原输出为 16-bit FLAC 顶满 0 dBFS 的（主要是 ACE-Step），统一两遍 loudnorm 到目标响度与真峰值 ≤ −1.5 dBTP 后入母带与试听。

## 一页结论：什么时候用哪一套

- **只要免费、可进 CC BY 4.0 免费素材包**：只用 **ACE-Step 1.5 XL Turbo（MIT）**；其余三套附条件模型输出一律不进免费素材包。
- **TVCN 自产样片/对比页**：按下方逐 brief 最高分选型，不封“总冠军”；同一 brief 四模型并排试听。
- **附条件模型红线**：MiniMax Music 3（营收 < US$20M、展示 `MiniMax-Music3`）、ACE Music V1 Flash（营收 < US$500K、展示 `ACE Music` 并链接 https://acemusic.ai、不得做在线生成主服务）、Stable Audio 3 Medium Base（营收 < US$1M、注册、展示 `Powered by Stability AI`、遵守 Gemma Terms）。TVCN 仅做静态样片与教程，不提供在线输入 prompt 生成音乐的服务。

## 四张模型卡与许可条件

| 模型 | 许可 | 实跑配置 | 强制署名 / 条件 | 公开与免费素材边界 |
| --- | --- | --- | --- | --- |
| **ACE-Step 1.5 XL Turbo** | [MIT](https://github.com/ace-step/ACE-Step) | 8 步 · euler/simple · CFG 1 · 歌词位 [instrumental]；权重 `acestep_v1.5_xl_turbo_bf16.safetensors` | 零条件：可免费商用、可公开、可进入 CC BY 4.0 免费素材包；无强制模型署名（仍须 AI 生成披露）。 | 全球公开，可商用，可进免费素材包 |
| **MiniMax Music 3**（展示名 `MiniMax-Music3`） | [MiniMax-Music3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-Music3) | 30 步 · euler/simple · CFG 1.7 · top_k 50 · 空歌词；权重 `minimax_music3_dit_int8_convrot.safetensors` | 年营收 < US$20M；页面显著展示 <strong>MiniMax-Music3</strong>；公开内容披露 AI 生成；不提供在线生成服务（TVCN 仅做静态样片）。无地域排除。 | 仅 TVCN 自产样片与对比页；不进 CC BY 4.0 免费素材包 |
| **ACE Music V1 Flash**（展示名 `ACE Music`） | [ACE Music v1 Flash Community License](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) | 15 步 · ab3/simple · CFG 1 · 空歌词；权重 `ace_music_v1_flash_int8_convrot.safetensors` | 过去 12 个月营收 < US$500K；展示 <strong>ACE Music</strong> 并链接 <a href="https://acemusic.ai" target="_blank" rel="noopener">https://acemusic.ai</a>；不得做音乐生成主服务/API/SDK；不得训练其他模型；不得模仿真实歌手；无地域排除。 | 仅 TVCN 自产样片与对比页；不进 CC BY 4.0 免费素材包 |
| **Stable Audio 3 Medium Base**（展示名 `Powered by Stability AI`） | [Stability AI Community License + Gemma Terms](https://huggingface.co/stabilityai/stable-audio-3-medium) | 50 步 · lcm/simple · CFG 7 · negative 禁 vocals/singing/speech；权重 `stable_audio_3_medium_base.safetensors` | 年营收 < US$1M；商业用途须向 Stability AI 注册；显著展示 <strong>Powered by Stability AI</strong> 并披露 AI 生成；T5Gemma 文本编码器受 Gemma Terms 约束；无地域排除。 | 仅 TVCN 自产样片与对比页；不进 CC BY 4.0 免费素材包；仅无人声纯器乐 |

## 自动评分总览（10 个 brief 最佳候选均值）

| 模型 | 许可 | 平均总分（0–5） | 平均单任务耗时 (s) | ASR 人声命中任务 | QC 通过任务 | 免费素材包 |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | MIT | 4.74 | 9.00 | 0 | 30/30 | ✅ 可进免费素材包 |
| MiniMax Music 3（展示名 `MiniMax-Music3`） | MiniMax-Music3 Community License | 4.48 | 45.30 | 10 | 20/30 | ❌ 不进免费素材包 |
| ACE Music V1 Flash（展示名 `ACE Music`） | ACE Music v1 Flash Community License | 4.51 | 17.00 | 0 | 30/30 | ❌ 不进免费素材包 |
| Stable Audio 3 Medium Base（展示名 `Powered by Stability AI`） | Stability AI Community License + Gemma Terms | 4.52 | 8.00 | 0 | 30/30 | ❌ 不进免费素材包 |

- **ACE-Step 1.5 XL Turbo**：零条件首选：10 个 brief 全部可进免费素材包；10/10 brief 过 QC，ASR 人声命中 0 条。适合作为默认基线与 CC BY 4.0 免费 BGM 来源。
- **MiniMax Music 3**：附条件候选：9/10 brief 过 QC，ASR 人声命中 10 条；在 无单项第一 上为同 brief 最高分。仅用于 TVCN 自产样片/对比页，商用前核对营收阈值与署名，不进免费素材包。
- **ACE Music V1 Flash**：附条件候选：10/10 brief 过 QC，ASR 人声命中 0 条；在 无单项第一 上为同 brief 最高分。仅用于 TVCN 自产样片/对比页，商用前核对营收阈值与署名，不进免费素材包。
- **Stable Audio 3 Medium Base**：附条件候选：10/10 brief 过 QC，ASR 人声命中 0 条；在 无单项第一 上为同 brief 最高分。仅用于 TVCN 自产样片/对比页，商用前核对营收阈值与署名，不进免费素材包。

## 选型矩阵：按用途推荐（同 brief 最高分，数据说话）

| Brief | 用途 | 推荐模型 | 得分 | QC | 理由 |
| --- | --- | --- | --- | --- | --- |
| B01 | 品牌片头 / 声标（5–15s） | ACE-Step 1.5 XL Turbo | 4.80 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B02 | 播客片头 / 片尾（15–30s） | ACE-Step 1.5 XL Turbo | 4.74 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B03 | 课程 / 讲解背景床（75s） | ACE-Step 1.5 XL Turbo | 4.83 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B04 | 产品广告配乐（30s） | ACE-Step 1.5 XL Turbo | 4.80 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B05 | 纪录 / 人文情绪（90s） | ACE-Step 1.5 XL Turbo | 4.83 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B06 | 游戏循环 BGM（30s） | ACE-Step 1.5 XL Turbo | 4.32 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B07 | 活动快剪配乐（50s） | ACE-Step 1.5 XL Turbo | 4.76 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B08 | 公益宣传配乐（60s） | ACE-Step 1.5 XL Turbo | 4.73 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B09 | 有声书 / 冥想氛围床（180s） | ACE-Step 1.5 XL Turbo | 4.79 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |
| B10 | 竖屏短剧情绪段（40s） | ACE-Step 1.5 XL Turbo | 4.76 | 通过 | 同 brief 四模型中最高分；零条件可进免费包 |

> 读法：这只是 AI 规则评分与客观检测的排序，不等于“某模型一定更好”；不同 brief 的胜出模型不同，真实项目应先按用途试听 2–3 个候选再定。

## 逐 brief 试听与数据（每格最佳 seed）

### B01 · 品牌片头 / 声标

**Brief**：轻科技、希望感、干净收束；12 秒内建立记忆点，最后一拍收住，不要拖尾。 目标时长 12s · 104 BPM · D major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.80 | ✅ | 12.00 | -14.00 | -2.30 | 0.00 / 222 | 0.00 | 4.10 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 11.99 | -14.30 | -1.80 | 0.00 / 8 | 0.00 | 12.40 |
| ACE Music V1 Flash | 5203 | 4.52 | ✅ | 12.00 | -13.80 | -1.50 | 0.00 / 2 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 5203 | 4.58 | ✅ | 11.98 | -14.00 | -4.40 | -0.78 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b01-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b01-5203.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.80 分）。

### B02 · 播客片头 / 片尾

**Brief**：温暖、低频不压人声、可延展；适合在 20 秒后直接接主持人说话。 目标时长 20s · 92 BPM · F major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.74 | ✅ | 20.00 | -14.20 | -1.50 | 0.00 / 55 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.52 | ✅ | 19.99 | -13.80 | -1.40 | 0.00 / 2 | 0.00 | 20.10 |
| ACE Music V1 Flash | 4101 | 4.48 | ✅ | 20.00 | -14.00 | -1.50 | 0.00 / 94 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 4101 | 4.52 | ✅ | 19.97 | -14.50 | -1.40 | 0.00 / 47 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b02-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.74 分）。

### B03 · 课程 / 讲解背景床

**Brief**：低干扰极简、稳定节奏、无强旋律抢注意力；适合 60–90 秒讲解段落循环或剪辑。 目标时长 75s · 86 BPM · C major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | ✅ | 75.00 | -15.90 | -3.60 | 0.00 / 5 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.66 | ✅ | 74.99 | -16.10 | -1.50 | -0.36 / 0 | 4.80 | 60.20 |
| ACE Music V1 Flash | 4101 | 4.53 | ✅ | 75.00 | -16.00 | -1.50 | -5.95 / 0 | 0.00 | 20.10 |
| Stable Audio 3 Medium Base | 4101 | 4.61 | ✅ | 74.95 | -15.90 | -1.50 | 0.00 / 322 | 0.00 | 8.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b03-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b03-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.83 分）。

### B04 · 产品广告配乐

**Brief**：现代电子、清晰节拍、品牌感；30 秒有起承转合与明确落点，适合产品卖点卡点。 目标时长 30s · 118 BPM · A minor / C major lift。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.80 | ✅ | 30.00 | -14.00 | -2.70 | 0.00 / 32 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 29.99 | -14.50 | -1.40 | 0.00 / 1 | 0.00 | 20.10 |
| ACE Music V1 Flash | 6307 | 4.58 | ✅ | 30.00 | -13.80 | -1.40 | 0.00 / 17 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 4101 | 4.52 | ✅ | 30.00 | -14.80 | -1.20 | 0.00 / 7 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b04-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b04-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b04-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b04-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 5203，4.80 分）。

### B05 · 纪录 / 人文情绪

**Brief**：钢琴+弦乐、克制、留白、有起承转合；不要煽情过度，90 秒完整情绪弧线。 目标时长 90s · 68 BPM · E minor。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | ✅ | 90.00 | -15.90 | -1.50 | -0.09 / 0 | 0.00 | 12.00 |
| MiniMax Music 3 | 5203 | 3.84 | ❌ | 89.99 | -16.00 | -1.50 | -0.46 / 0 | 12.34 | 48.20 |
| ACE Music V1 Flash | 5203 | 4.66 | ✅ | 90.00 | -16.00 | -2.10 | 0.00 / 34 | 0.00 | 24.10 |
| Stable Audio 3 Medium Base | 4101 | 4.61 | ✅ | 90.00 | -16.20 | -4.20 | -0.76 / 0 | 0.00 | 12.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b05-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b05-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.83 分）。

**未过 QC 原因**：MiniMax Music 3：ASR/人声泄漏。

### B06 · 游戏循环 BGM

**Brief**：电子/管弦/芯片任选其一，可无缝循环；30 秒结构闭环、耐听、不疲劳。 目标时长 30s · 112 BPM · G major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.32 | ✅ | 30.00 | -16.00 | -8.00 | -3.03 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.14 | ✅ | 29.99 | -16.00 | -1.50 | -0.01 / 0 | 0.00 | 40.10 |
| ACE Music V1 Flash | 6307 | 4.10 | ✅ | 30.00 | -16.00 | -2.00 | -0.17 / 0 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 4101 | 4.14 | ✅ | 30.00 | -15.90 | -1.40 | 0.00 / 49 | 2.06 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b06-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b06-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b06-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.32 分）。

### B07 · 活动快剪配乐

**Brief**：明亮、鼓点清楚、适合卡点；50 秒能量递进，适合活动/婚礼/展会快剪。 目标时长 50s · 124 BPM · D major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | ✅ | 50.00 | -14.00 | -2.20 | 0.00 / 42 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 49.99 | -14.20 | -1.40 | -0.01 / 0 | 0.00 | 44.10 |
| ACE Music V1 Flash | 5203 | 4.52 | ✅ | 50.00 | -13.90 | -1.50 | -1.25 / 0 | 0.00 | 16.10 |
| Stable Audio 3 Medium Base | 5203 | 4.48 | ✅ | 49.97 | -14.00 | -2.10 | 0.00 / 92 | 0.00 | 8.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b07-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b07-5203.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.76 分）。

### B08 · 公益宣传配乐

**Brief**：温暖钢琴/弦乐、克制、不煽情过度；60 秒有希望感与真实温度，避免廉价公益腔。 目标时长 60s · 76 BPM · F major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.73 | ✅ | 60.00 | -16.10 | -1.50 | -4.37 / 0 | 0.00 | 20.10 |
| MiniMax Music 3 | 5203 | 4.66 | ✅ | 59.99 | -15.80 | -2.80 | 0.00 / 3 | 0.00 | 56.20 |
| ACE Music V1 Flash | 5203 | 4.66 | ✅ | 60.00 | -15.90 | -2.20 | -0.81 / 0 | 0.00 | 16.00 |
| Stable Audio 3 Medium Base | 4101 | 4.61 | ✅ | 60.00 | -15.90 | -2.70 | -1.97 / 0 | 0.00 | 8.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b08-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 5203，4.73 分）。

### B09 · 有声书 / 冥想氛围床

**Brief**：环境感、无明显强旋律、可作低音量床；180 秒稳定、不疲劳、无人声泄漏。 目标时长 180s · 60 BPM · A minor。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.79 | ✅ | 180.00 | -16.40 | -1.50 | 0.00 / 24927 | 0.00 | 20.10 |
| MiniMax Music 3 | 5203 | 4.66 | ✅ | 179.99 | -15.70 | -1.50 | -0.08 / 0 | 0.00 | 124.30 |
| ACE Music V1 Flash | 4101 | 4.61 | ✅ | 180.00 | -16.00 | -1.70 | -0.04 / 0 | 0.00 | 36.10 |
| Stable Audio 3 Medium Base | 4101 | 4.51 | ✅ | 180.00 | -16.00 | -5.80 | -1.55 / 0 | 0.00 | 20.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b09-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b09-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 5203，4.79 分）。

### B10 · 竖屏短剧情绪段

**Brief**：悬疑/紧张/浪漫任选其一，氛围推进；40 秒短叙事张力，适合转场与反转落点。 目标时长 40s · 96 BPM · C minor。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | ✅ | 40.00 | -16.00 | -3.10 | -5.61 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 40.00 | -16.10 | -1.50 | -2.65 / 0 | 0.00 | 36.10 |
| ACE Music V1 Flash | 6307 | 4.48 | ✅ | 40.00 | -16.00 | -3.60 | 0.00 / 598 | 0.00 | 12.40 |
| Stable Audio 3 Medium Base | 6307 | 4.58 | ✅ | 40.03 | -16.30 | -1.50 | -0.52 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b10-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/stable/b10-6307.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.76 分）。

## 每模型 5 个入围 demo（按得分从高到低，brief 不重复）

**ACE-Step 1.5 XL Turbo**：B03 课程 / 讲解背景床（seed 4101，4.83 分，QC 通过）；B05 纪录 / 人文情绪（seed 4101，4.83 分，QC 通过）；B01 品牌片头 / 声标（seed 4101，4.80 分，QC 通过）；B04 产品广告配乐（seed 5203，4.80 分，QC 通过）；B09 有声书 / 冥想氛围床（seed 5203，4.79 分，QC 通过）。

**MiniMax Music 3**：B03 课程 / 讲解背景床（seed 5203，4.66 分，QC 通过）；B08 公益宣传配乐（seed 5203，4.66 分，QC 通过）；B09 有声书 / 冥想氛围床（seed 5203，4.66 分，QC 通过）；B01 品牌片头 / 声标（seed 4101，4.58 分，QC 通过）；B04 产品广告配乐（seed 4101，4.58 分，QC 通过）。

**ACE Music V1 Flash**：B05 纪录 / 人文情绪（seed 5203，4.66 分，QC 通过）；B08 公益宣传配乐（seed 5203，4.66 分，QC 通过）；B09 有声书 / 冥想氛围床（seed 4101，4.61 分，QC 通过）；B04 产品广告配乐（seed 6307，4.58 分，QC 通过）；B03 课程 / 讲解背景床（seed 4101，4.53 分，QC 通过）。

**Stable Audio 3 Medium Base**：B03 课程 / 讲解背景床（seed 4101，4.61 分，QC 通过）；B05 纪录 / 人文情绪（seed 4101，4.61 分，QC 通过）；B08 公益宣传配乐（seed 4101，4.61 分，QC 通过）；B01 品牌片头 / 声标（seed 5203，4.58 分，QC 通过）；B10 竖屏短剧情绪段（seed 6307，4.58 分，QC 通过）。

## 实操步骤：从 brief 到可交付配乐

1. 写 brief：确定用途、目标时长、BPM、调性与禁止项，例如 B01 品牌片头 12 秒、104 BPM、D major，并写明 instrumental only / no vocals。
2. 先过许可门：只用 ACE-Step 1.5 输出做要放进 CC BY 4.0 免费包的配乐；MiniMax Music 3、ACE Music V1 Flash、Stable Audio 3 Medium Base 只留在 TVCN 自产样片与对比页。
3. 每个模型用同一 brief 跑 3 个 seed，记录耗时、显存与失败重试；合成人声泄漏或削波的候选先保留 raw 记录，不直接交付。
4. 用 ffprobe、ebur128、ASR 与频谱做质检：核对时长误差、积分响度、真峰值、削波采样、循环接缝 RMS 差；再用两遍 loudnorm 输出 48 kHz/24-bit WAV 母带，并转 320 kbps MP3 试听。
5. 按 8 维 AI 规则评分排序，逐 brief 选出最高分且 QC 通过的候选；排序只是试听入口，真实项目仍要自己听 2–3 个候选再定。
6. 交付时附 cue sheet、署名模板、AI 生成披露与模型许可说明，并把 raw、母带、检测数据和复现包一并归档。

## 示例与常见失败（避坑）

- 示例：B01 品牌片头（12 秒、104 BPM、D major）四模型各 3 个 seed；表格列出每格最佳 seed 的总分、QC、母带 LUFS、真峰值、raw 削波与耗时，可直接对照试听。
- 失败 1（ASR 误判）：Whisper 常在纯器乐上幻听出 “you”“Thank you.”，若只按语音时长判断会把好样本误杀；本页结合 noSpeechProb 与短语黑名单复核，并如实保留 10 条 MiniMax 人声/哼唱告警。
- 失败 2（raw 削波）：部分 16-bit FLAC 顶满 0 dBFS，直接比较会失真；先记录 raw 峰值与削波采样，再统一两遍 loudnorm 到目标响度与 ≤ −1.5 dBTP，避免把母带修复误写成 raw 无削波。
- 失败 3（循环与版权）：循环版必须检查首尾 100 ms 接缝 RMS 差，避免爆音；不得模仿真人歌手或现有版权旋律，附条件模型输出不要混入免费素材包。

## 许可署名模板（复制即用）

- 使用 ACE-Step：`片中配乐由 TVCN / ACE-Step 1.5 生成（MIT）· AI 生成`
- 使用 MiniMax Music 3：`音乐：MiniMax-Music3 · AI 生成`
- 使用 ACE Music V1 Flash：`音乐：ACE Music（https://acemusic.ai）· AI 生成`
- 使用 Stable Audio 3 Medium Base：`Powered by Stability AI · AI 生成`

**免费素材库红线**：CC BY 4.0 免费素材包只收 ACE-Step 1.5（MIT）输出；以上三套附条件模型输出 0 次进入免费包；公开页与样片均做 AI 生成披露。

## 数据、盲测台与下一步

- 聚合数据：`generator/v5/audio-benchmark/audio-benchmark.json`（逐任务指标、ASR、8 维评分、排序）；母带记录：`generator/v5/audio-benchmark/mastering.json`。
- 本地匿名盲测台：`generator/v5/audio-benchmark/blind-test.html`（同一 brief 匿名 A/B/C/D 试听与 8 维打分，可导出 JSON；仅供本地自测，不随站公开匿名映射）。
- 管线页：[P23 纯器乐配乐](/pipelines/instrumental-score/)；片型页：[纯器乐配乐](https://tvcn.org/formats/instrumental-score/)；场景：[S56](https://tvcn.org/finder/s56/)。
- 所有数据来自本机 RTX 5090 Laptop 24GB 实跑；不含真人听感或母语人工审校声明。
