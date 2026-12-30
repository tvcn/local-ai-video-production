---
title: "音频模型与分场景对比：有人声三模型（ACE-Step / MiniMax Music 3 / ACE Music V1 Flash）+ 无人声四模型（含 Stable Audio 3 Medium）"
summary: "按 2026-12-30 口径实跑：V01–V08 有人声三模型同词曲 72 候选，B01–B10 无人声四模型（第 4 固定 Stable Audio 3 Medium）120 候选；模型卡、许可/署名、双区试听、8 维 AI 评分、选型矩阵与免费素材边界。"
lang: zh
slug: "models-audio"
section: "models"
formats: [instrumental-score, music-video, audiobook-audio-drama, explainer-tutorial, podcast-interview]
stages: [sound, editing, finish, delivery]
type: "ai"
level: "advanced"
deep_minutes: 22
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/models/audio/"
legacy_path: "/models/audio/"
translation_key: "ai.models-audio"
hero_eyebrow: "工具与模型 / 音频模型与分场景对比"
updated: 2026-12-30
review_due: '2027-06-30'
source_kind: sourced
last_verified: '2026-12-30'
task: {"产出":"有人声三模型 + 无人声四模型双区对比 + 每模型 5 个入围 demo + 分场景选型矩阵 + 免费素材边界"}
meta: ["音频模型与分场景对比", "TVCN AI Desk", "编辑 2026-12-30"]
---

> **诚实边界**：本页是本地实跑与 **AI 多维自动检测 + 规则评分**，不是真人听感评审；试听样本为统一母带后的 320 kbps MP3，原始输出与母带的峰值/削波差异在数据中如实保留。2026-12-30 口径：**有人声歌曲用 ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash 三模型同词曲各跑 3 个 seed（V01–V08，共 72 候选）；无人声纯器乐用 ①/②/③ + ④ Stable Audio 3 Medium 四模型各跑 3 个 seed（B01–B10，共 120 候选）**；第 4 模型 checkpoint 固定 `stable_audio_3_medium.safetensors`，不使用 Medium Base。两区分别排名、不混榜。

## 一页结论：什么时候用哪一套

- **有人声歌曲（P8 等）**：只用 ①/②/③ 三模型；本次 8 个 brief 同词曲全部生成、每模型 3 个 seed，按下方逐 brief 对比试听，不先淘汰任一模型；Stable Audio 3 Medium 只做无人声，不参与人声对比。
- **无人声纯器乐 / BGM / LOOP（P23 等）**：①/②/③ + ④ **Stable Audio 3 Medium** 四模型同 brief 全生成，第 4 模型固定 `stable_audio_3_medium.safetensors`（8 步 lcm/CFG 1），不再使用 Medium Base；逐 brief 选型、不封“总冠军”。
- **只要免费、可进 CC BY 4.0 免费素材包**：只用 **ACE-Step 1.5 XL Turbo（MIT）**；其余三套附条件模型输出一律不进免费素材包。
- **附条件模型红线**：MiniMax Music 3（营收 < US$20M、展示 `MiniMax-Music3`）、ACE Music V1 Flash（营收 < US$500K、展示 `ACE Music` 并链接 https://acemusic.ai、不得做在线生成主服务）、Stable Audio 3 Medium（营收 < US$1M、注册、展示 `Powered by Stability AI`、遵守 Gemma Terms）。TVCN 仅做静态样片与教程，不提供在线输入 prompt 生成音乐的服务。

## 四张模型卡与许可条件

| 模型 | 对比归属 | 许可 | 实跑配置 | 强制署名 / 条件 | 公开与免费素材边界 |
| --- | --- | --- | --- | --- | --- |
| **ACE-Step 1.5 XL Turbo** | 支持人声 / 支持纯音乐 | [MIT](https://github.com/ace-step/ACE-Step) | 有人声：8 步 · euler/simple · CFG 1 · 原创歌词 + language=zh/en；无人声：同参数 · 歌词位 [instrumental]；权重 `acestep_v1.5_xl_turbo_bf16.safetensors` | 零条件：可免费商用、可公开、可进入 CC BY 4.0 免费素材包；无强制模型署名（仍须 AI 生成披露）。 | 全球公开，可商用，可进免费素材包 |
| **MiniMax Music 3**（展示名 `MiniMax-Music3`） | 支持人声 / 支持纯音乐 | [MiniMax-Music3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-Music3) | 有人声：30 步 · euler/simple · CFG 1.7 · top_k 50 · 原创歌词；无人声：同参数 · 空歌词；权重 `minimax_music3_dit_int8_convrot.safetensors` | 年营收 < US$20M；页面显著展示 <strong>MiniMax-Music3</strong>；公开内容披露 AI 生成；不提供在线生成服务（TVCN 仅做静态样片）。无地域排除。 | 仅 TVCN 自产样片与对比页；不进 CC BY 4.0 免费素材包 |
| **ACE Music V1 Flash**（展示名 `ACE Music`） | 支持人声 / 支持纯音乐 | [ACE Music v1 Flash Community License](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) | 有人声：15 步 · ab3/simple · CFG 1 · 原创歌词；无人声：同参数 · 空歌词；权重 `ace_music_v1_flash_int8_convrot.safetensors` | 过去 12 个月营收 < US$500K；展示 <strong>ACE Music</strong> 并链接 <a href="https://acemusic.ai" target="_blank" rel="noopener">https://acemusic.ai</a>；不得做音乐生成主服务/API/SDK；不得训练其他模型；不得模仿真实歌手；无地域排除。 | 仅 TVCN 自产样片与对比页；不进 CC BY 4.0 免费素材包 |
| **Stable Audio 3 Medium**（展示名 `Powered by Stability AI`） | 不支持人声 / 支持纯音乐（第 4 模型） | [Stability AI Community License + Gemma Terms](https://huggingface.co/stabilityai/stable-audio-3-medium) | 8 步 · lcm/simple · CFG 1 · negative 禁 vocals/singing/speech；仅无人声纯器乐（不参与人声对比）；权重 `stable_audio_3_medium.safetensors` | 年营收 < US$1M；商业用途须向 Stability AI 注册；显著展示 <strong>Powered by Stability AI</strong> 并披露 AI 生成；T5Gemma 文本编码器受 Gemma Terms 约束；无地域排除。 | 仅 TVCN 自产样片与对比页；不进 CC BY 4.0 免费素材包；仅无人声纯器乐，第 4 模型 checkpoint 为 stable_audio_3_medium.safetensors（不使用 Medium Base） |

## 一、有人声歌曲三模型对比（P8：① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash）

**范围**：V01–V08 共 8 个原创歌曲 brief × 3 模型 × 3 个 seed = **72 条候选**；同一份原创歌词、同曲风/BPM/结构/目标时长，歌词只用于本次对比，不模仿任何真实歌手或已有歌曲。评分 8 维 = 共用 6 维（音乐性、场景适配、混音制作、起止可剪辑、技术合规、许可发布适配）+ **人声表现（ASR/歌词回核）** + **歌曲结构与记忆点**。

| 模型 | 许可 | 平均总分（0–5） | 平均单任务耗时 (s) | ASR 未检出/异常 | QC 通过任务 | 免费素材包 |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | MIT | 4.47 | 9.50 | 4 | 20/24 | 可进免费素材包 |
| MiniMax Music 3 | MiniMax-Music3 Community License | 4.53 | 55.00 | 0 | 24/24 | 不进免费素材包 |
| ACE Music V1 Flash | ACE Music v1 Flash Community License | 4.45 | 17.10 | 1 | 23/24 | 不进免费素材包 |

- **ACE-Step 1.5 XL Turbo**：零条件首选：8 个有人声 brief 全部可进免费素材包；8/8 过 QC，ASR 未检出 4 条；在 V03 为同 brief 最高分。MIT 无强制模型署名，是免费歌曲素材的唯一来源。
- **MiniMax Music 3**：附条件候选：8/8 过 QC，ASR 未检出 0 条；在 V01、V02、V04、V05、V06、V07 上为同 brief 最高分。仅用于 TVCN 自产样片/对比页；商用前核对营收阈值与署名，不进免费素材包。
- **ACE Music V1 Flash**：附条件候选：8/8 过 QC，ASR 未检出 1 条；在 V08 上为同 brief 最高分。仅用于 TVCN 自产样片/对比页；商用前核对营收阈值与署名，不进免费素材包。

### 有人声选型矩阵（逐 brief 最高分，不评总冠军）

| Brief | 用途 | 推荐模型 | 得分 | QC | 理由 |
| --- | --- | --- | --- | --- | --- |
| V01 | 流行抒情（中文 60s） | MiniMax Music 3（`MiniMax-Music3`） | 4.58 | 通过 | 同 brief 三模型中最高分；附条件，仅 TVCN 自产样片/对比页 |
| V02 | 校园 / 民谣（中文 75s） | MiniMax Music 3（`MiniMax-Music3`） | 4.54 | 通过 | 同 brief 三模型中最高分；附条件，仅 TVCN 自产样片/对比页 |
| V03 | 国风 / 古风（中文 75s） | ACE-Step 1.5 XL Turbo | 4.65 | 通过 | 同 brief 三模型中最高分；零条件可进免费包 |
| V04 | 摇滚 / 燃向（中文 60s） | MiniMax Music 3（`MiniMax-Music3`） | 4.56 | 通过 | 同 brief 三模型中最高分；附条件，仅 TVCN 自产样片/对比页 |
| V05 | 电子 / 舞曲（英文 60s） | MiniMax Music 3（`MiniMax-Music3`） | 4.50 | 通过 | 同 brief 三模型中最高分；附条件，仅 TVCN 自产样片/对比页 |
| V06 | 儿童 / 绘本（中文 30s） | MiniMax Music 3（`MiniMax-Music3`） | 4.48 | 通过 | 同 brief 三模型中最高分；附条件，仅 TVCN 自产样片/对比页 |
| V07 | 品牌广告歌 Jingle（中英双语 30s） | MiniMax Music 3（`MiniMax-Music3`） | 4.54 | 通过 | 同 brief 三模型中最高分；附条件，仅 TVCN 自产样片/对比页 |
| V08 | 公益 / 纪念主题曲（中文 75s） | ACE Music V1 Flash（`ACE Music`） | 4.50 | 通过 | 同 brief 三模型中最高分；附条件，仅 TVCN 自产样片/对比页 |

> 读法：这是 AI 规则评分与客观检测（含歌词回核）的排序，不能替代真人听感；不同 brief 的胜出模型不同，真实项目应先按用途试听 2–3 个候选再定。

### 有人声逐 brief 试听与数据（每格最佳 seed；完整 3 seed 候选在数据与盲测台）

#### V01 · 流行抒情（60s · 76 BPM · G major · zh · warm male vocal）

**Brief**：中文原创流行抒情歌，钢琴与弦乐铺底，主歌克制、副歌展开；共用同一份原创歌词与 3 个 seed，供三模型对比旋律记忆点、情感表达与中文咬字。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
街角的灯刚亮起
人群慢慢散去
我把今天的心事
折进晚风里
[Chorus]
晚风把灯点亮
也把明天轻轻吹亮
那些没说完的话
都会找到方向
晚风把灯点亮
让每个疲惫的梦有光
就算路还很长
我陪你慢慢走完</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 6307 | 4.56 | 通过 | 60.00 | -14.00 | -2.20 | 23.41 | 30%（17/57） | 3.34 | 8.00 |
| MiniMax Music 3 | 6307 | 4.58 | 通过 | 59.99 | -14.30 | -1.40 | 51.91 | 77%（44/57） | 4.50 | 56.50 |
| ACE Music V1 Flash | 5203 | 4.54 | 通过 | 60.00 | -14.10 | -1.50 | 49.79 | 58%（33/57） | 4.25 | 16.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/acestep/v01-6307.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v01-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v01-5203.mp3"></audio></div>

**本 brief 最高分**：MiniMax Music 3（seed 6307，4.58 分）。

#### V02 · 校园 / 民谣（75s · 96 BPM · D major · zh · warm young male vocal）

**Brief**：中文校园民谣，木吉他为主，轻快真诚，副歌适合合唱；对比叙事感、自然度与和声。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
操场的风吹过白衬衫
单车铃声追着下课钟响
黑板角落还留着粉笔字
写着我们没说完的愿望
[Chorus]
那年夏天的光
落在我们肩上
吉他弹着简单的歌
唱给远去的时光
[Verse]
走廊尽头谁在轻声唱
把名字写进毕业的纸张
我们约好不管走多远
都要记得回头望
[Chorus]
那年夏天的光
落在我们肩上
哪怕明天各自远方
也别忘了这一场</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.47 | 通过 | 75.00 | -13.90 | -1.50 | 61.44 | 18%（16/89） | 3.33 | 8.00 |
| MiniMax Music 3 | 6307 | 4.54 | 通过 | 74.99 | -13.90 | -1.40 | 70.77 | 75%（67/89） | 4.48 | 72.20 |
| ACE Music V1 Flash | 5203 | 4.53 | 通过 | 75.00 | -13.90 | -1.60 | 74.58 | 70%（62/89） | 4.41 | 20.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/v02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v02-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v02-5203.mp3"></audio></div>

**本 brief 最高分**：MiniMax Music 3（seed 6307，4.54 分）。

#### V03 · 国风 / 古风（75s · 84 BPM · A minor · zh · gentle female vocal）

**Brief**：中文国风流行，五声调式，古筝、笛与弦乐，含蓄留白；对比中文咬字、风格准确度与意境。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
青石巷口一盏灯
照见半卷旧时辰
风过竹林轻轻问
谁把月色写入琴
[Chorus]
山河入梦 梦入江南
一笔丹青 画不尽思念
云水之间 归燕成行
我在时光里等你回望
[Verse]
檐下灯笼映晚霜
小桥流水绕人家
一枚落叶掌心藏
写下秋天的回答
[Chorus]
山河入梦 梦入江南
一叶扁舟 摇过旧时光
烟雨微凉 笛声悠长
把这一程山水轻轻唱</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.65 | 通过 | 75.00 | -13.80 | -1.50 | 27.16 | 33%（30/91） | 3.28 | 12.00 |
| MiniMax Music 3 | 6307 | 4.51 | 通过 | 74.99 | -14.00 | -1.40 | 47.99 | 39%（35/91） | 4.00 | 72.20 |
| ACE Music V1 Flash | 6307 | 4.51 | 通过 | 75.00 | -13.90 | -1.50 | 41.82 | 34%（31/91） | 3.94 | 20.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/v03-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v03-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v03-6307.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 5203，4.65 分）。

#### V04 · 摇滚 / 燃向（60s · 132 BPM · E minor · zh · passionate male vocal）

**Brief**：中文燃向摇滚，鼓组与失真吉他，能量推进，高潮爆发；对比动态、力量感与段落结构。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
把昨夜的雨甩在身后
鞋底踩着回声往前走
谁曾说过我不够勇敢
那就让风听见我开口
[Chorus]
逆风燃烧 把黑夜点亮
跌倒也要抬头仰望
心跳就是我的鼓点
一步一步冲到天亮
逆风燃烧 不回头望
把所有不可能都闯一闯
就算世界关上了窗
我也要活成自己的光</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 6307 | 4.54 | 通过 | 60.00 | -13.90 | -2.80 | 17.52 | 25%（19/76） | 2.73 | 8.00 |
| MiniMax Music 3 | 4101 | 4.56 | 通过 | 59.99 | -13.90 | -1.50 | 44.30 | 67%（51/76） | 4.37 | 52.20 |
| ACE Music V1 Flash | 5203 | 4.22 | 通过 | 60.00 | -14.00 | -1.50 | 25.63 | 12%（9/76） | 2.83 | 16.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/acestep/v04-6307.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/v04-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v04-5203.mp3"></audio></div>

**本 brief 最高分**：MiniMax Music 3（seed 4101，4.56 分）。

#### V05 · 电子 / 舞曲（60s · 124 BPM · A minor · en · bright female vocal）

**Brief**：英文电子舞曲，合成器与四拍节奏，清晰 hook；对比节奏、记忆点与现代制作。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
City lights are waking up
Every heartbeat synchronizes
Turn the quiet all the way up
We are gold beneath the sky
[Chorus]
Oh, we dance under the neon sky
Hands up high, we feel alive
Every spark is here to stay
Let the rhythm light the way
Oh, we dance under the neon sky
No more time for goodbye</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.40 | 通过 | 60.00 | -14.00 | -2.00 | 14.48 | 24%（9/38） | 2.54 | 8.00 |
| MiniMax Music 3 | 4101 | 4.50 | 通过 | 59.99 | -14.00 | -1.30 | 38.01 | 29%（11/38） | 3.88 | 48.10 |
| ACE Music V1 Flash | 4101 | 4.41 | 通过 | 60.00 | -14.00 | -1.50 | 35.12 | 40%（15/38） | 4.01 | 16.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/v05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/v05-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v05-4101.mp3"></audio></div>

**本 brief 最高分**：MiniMax Music 3（seed 4101，4.50 分）。

#### V06 · 儿童 / 绘本（30s · 108 BPM · C major · zh · playful warm female vocal）

**Brief**：中文儿童绘本歌，简单重复、温暖童趣、吐字清晰、无惊吓元素；对比亲和力、可唱性与幼儿适配。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
小熊坐在草地上
数着天上的星星
一颗两颗三颗亮
月亮船上摇呀摇
[Chorus]
闪闪星星眨眼睛
陪着小熊回梦乡
小小星星别走开
明天我们再一起玩</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.40 | 通过 | 30.00 | -14.00 | -1.50 | 8.64 | 0%（0/38） | 2.19 | 4.00 |
| MiniMax Music 3 | 5203 | 4.48 | 通过 | 29.99 | -13.80 | -1.50 | 23.32 | 53%（20/38） | 3.78 | 28.10 |
| ACE Music V1 Flash | 6307 | 4.46 | 通过 | 30.00 | -14.00 | -1.50 | 18.91 | 29%（11/38） | 3.88 | 12.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/v06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/v06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v06-6307.mp3"></audio></div>

**本 brief 最高分**：MiniMax Music 3（seed 5203，4.48 分）。

#### V07 · 品牌广告歌 / Jingle（中英双语）（30s · 120 BPM · F major · zh+en · bright female and male call-and-response vocal）

**Brief**：30 秒中英双语品牌广告歌，短记忆点、干净收束、可剪 15 秒版；对比短结构、品牌感与中英咬字。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
把清晨装进口袋
带着微笑出发
每一步都算数
让世界听见回答
[Chorus]
Light up, light up, shine with me
Tomorrow's wide and bright and free
把梦想握在手里
我们一起向前去</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.26 | 通过 | 30.00 | -13.80 | -3.20 | 1.22 | 1%（1/48） | 1.36 | 16.10 |
| MiniMax Music 3 | 6307 | 4.54 | 通过 | 29.99 | -14.00 | -1.50 | 19.77 | 53%（29/48） | 4.19 | 24.10 |
| ACE Music V1 Flash | 6307 | 4.42 | 通过 | 30.00 | -14.00 | -1.50 | 17.43 | 34%（26/48） | 3.54 | 12.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/v07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v07-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v07-6307.mp3"></audio></div>

**本 brief 最高分**：MiniMax Music 3（seed 6307，4.54 分）。

#### V08 · 公益 / 纪念主题曲（75s · 72 BPM · G major · zh · warm male and female duet）

**Brief**：中文公益/纪念主题曲，温暖钢琴与弦乐，克制不煽情；对比真诚度、情绪分寸与完成度。

<details><summary>查看原创歌词 / View original lyrics</summary><div style="white-space:pre-line;margin-top:6px">[Verse]
你伸出的那双手
接住了我的雨天
你点亮的那盏灯
照见回家的路线
[Chorus]
把灯举高 让光照见远方
把爱传开 像风吹过山岗
一个人的肩膀 挡不住风浪
千万人并肩 就能撑起晴朗
[Verse]
没有谁是一座孤岛
一句问候就有力量
今天你为我停留
明天我为你守望
[Chorus]
把灯举高 让光照见远方
把爱传开 像风吹过山岗
每一点微小的光
汇聚成最暖的太阳</div></details>

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | ASR 人声 (s) | 歌词回核 | 人声表现分 | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 6307 | 4.49 | 通过 | 75.00 | -14.10 | -1.50 | 42.75 | 12%（10/85） | 3.25 | 12.10 |
| MiniMax Music 3 | 6307 | 4.49 | 通过 | 74.99 | -13.90 | -1.50 | 73.75 | 48%（41/85） | 4.13 | 72.20 |
| ACE Music V1 Flash | 6307 | 4.50 | 通过 | 75.00 | -13.80 | -1.50 | 68.58 | 56%（48/85） | 4.23 | 20.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/acestep/v08-6307.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v08-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v08-6307.mp3"></audio></div>

**本 brief 最高分**：ACE Music V1 Flash（seed 6307，4.50 分）。

## 二、无人声纯器乐四模型对比（P23：① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash / ④ Stable Audio 3 Medium）

**范围**：B01–B10 共 10 个无人声 brief × 4 模型 × 3 个 seed = **120 条候选**；第 4 模型固定 **Stable Audio 3 Medium**（`stable_audio_3_medium.safetensors`，8 步 lcm/simple CFG 1），**不使用 `stable_audio_3_medium_base.safetensors`**；2026-12-29 的 Medium Base 旧数据只保存在 `legacy-medium-base-2026-12-29/` 作为历史记录，不混入本页与评分。评分 8 维 = 共用 6 维 + **无人声纯净度** + **循环/长时稳定性**。

| 模型 | 许可 | 平均总分（0–5） | 平均单任务耗时 (s) | ASR 人声命中任务 | QC 通过任务 | 免费素材包 |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | MIT | 4.74 | 8.70 | 0 | 30/30 | 可进免费素材包 |
| MiniMax Music 3（`MiniMax-Music3`） | MiniMax-Music3 Community License | 4.48 | 43.10 | 9 | 21/30 | 不进免费素材包 |
| ACE Music V1 Flash（`ACE Music`） | ACE Music v1 Flash Community License | 4.51 | 17.80 | 0 | 30/30 | 不进免费素材包 |
| Stable Audio 3 Medium（`Powered by Stability AI`） | Stability AI Community License + Gemma Terms | 4.50 | 4.70 | 0 | 30/30 | 不进免费素材包 |

- **ACE-Step 1.5 XL Turbo**：零条件首选：10 个无人声 brief 全部可进免费素材包；10/10 过 QC，ASR 人声命中 0 条。适合作为默认基线与 CC BY 4.0 免费 BGM 来源。
- **MiniMax Music 3**：附条件候选：9/10 过 QC，ASR 人声命中 9 条；在 无单项第一 上为同 brief 最高分。仅用于 TVCN 自产样片/对比页，商用前核对营收阈值与署名，不进免费素材包。
- **ACE Music V1 Flash**：附条件候选：10/10 过 QC，ASR 人声命中 0 条；在 无单项第一 上为同 brief 最高分。仅用于 TVCN 自产样片/对比页，商用前核对营收阈值与署名，不进免费素材包。
- **Stable Audio 3 Medium**：第 4 模型固定 Stable Audio 3 Medium（8 步/lcm/CFG 1，checkpoint `stable_audio_3_medium.safetensors`，不使用 Medium Base）：10/10 过 QC，ASR 人声命中 0 条；在 无单项第一 上为同 brief 最高分。仅无人声纯器乐，附条件，不进免费素材包。

### 无人声选型矩阵（逐 brief 最高分，数据说话）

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

### 无人声逐 brief 试听与数据（每格最佳 seed）

#### B01 · 品牌片头 / 声标

**Brief**：轻科技、希望感、干净收束；12 秒内建立记忆点，最后一拍收住，不要拖尾。 目标时长 12s · 104 BPM · D major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.80 | 通过 | 12.00 | -14.00 | -2.30 | 0.00 / 222 | 0.00 | 8.10 |
| MiniMax Music 3 | 4101 | 4.58 | 通过 | 11.99 | -14.30 | -1.80 | 0.00 / 8 | 0.00 | 16.10 |
| ACE Music V1 Flash | 5203 | 4.52 | 通过 | 12.00 | -13.80 | -1.50 | 0.00 / 2 | 0.00 | 8.00 |
| Stable Audio 3 Medium | 4101 | 4.58 | 通过 | 11.98 | -14.00 | -2.00 | -0.03 / 0 | 0.00 | 8.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b01-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b01-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.80 分）。

#### B02 · 播客片头 / 片尾

**Brief**：温暖、低频不压人声、可延展；适合在 20 秒后直接接主持人说话。 目标时长 20s · 92 BPM · F major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.74 | 通过 | 20.00 | -14.20 | -1.50 | 0.00 / 55 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.52 | 通过 | 19.99 | -13.80 | -1.40 | 0.00 / 2 | 0.00 | 20.10 |
| ACE Music V1 Flash | 4101 | 4.48 | 通过 | 20.00 | -14.00 | -1.50 | 0.00 / 94 | 0.00 | 12.00 |
| Stable Audio 3 Medium | 4101 | 4.52 | 通过 | 19.97 | -14.30 | -1.50 | 0.00 / 39 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b02-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.74 分）。

#### B03 · 课程 / 讲解背景床

**Brief**：低干扰极简、稳定节奏、无强旋律抢注意力；适合 60–90 秒讲解段落循环或剪辑。 目标时长 75s · 86 BPM · C major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | 通过 | 75.00 | -15.90 | -3.60 | 0.00 / 5 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.66 | 通过 | 74.99 | -16.10 | -1.50 | -0.36 / 0 | 4.80 | 60.10 |
| ACE Music V1 Flash | 4101 | 4.53 | 通过 | 75.00 | -16.00 | -1.50 | -5.95 / 0 | 0.00 | 20.60 |
| Stable Audio 3 Medium | 4101 | 4.51 | 通过 | 74.95 | -16.00 | -3.00 | -0.67 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b03-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b03-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.83 分）。

#### B04 · 产品广告配乐

**Brief**：现代电子、清晰节拍、品牌感；30 秒有起承转合与明确落点，适合产品卖点卡点。 目标时长 30s · 118 BPM · A minor / C major lift。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.80 | 通过 | 30.00 | -14.00 | -2.70 | 0.00 / 32 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.58 | 通过 | 29.99 | -14.50 | -1.40 | 0.00 / 1 | 0.00 | 20.50 |
| ACE Music V1 Flash | 6307 | 4.58 | 通过 | 30.00 | -13.80 | -1.40 | 0.00 / 17 | 0.00 | 12.10 |
| Stable Audio 3 Medium | 5203 | 4.48 | 通过 | 30.00 | -14.10 | -1.40 | -2.23 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b04-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b04-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b04-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b04-5203.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 5203，4.80 分）。

#### B05 · 纪录 / 人文情绪

**Brief**：钢琴+弦乐、克制、留白、有起承转合；不要煽情过度，90 秒完整情绪弧线。 目标时长 90s · 68 BPM · E minor。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | 通过 | 90.00 | -15.90 | -1.50 | -0.09 / 0 | 0.00 | 12.10 |
| MiniMax Music 3 | 5203 | 3.84 | 未通过 | 89.99 | -16.00 | -1.50 | -0.46 / 0 | 12.34 | 52.10 |
| ACE Music V1 Flash | 5203 | 4.66 | 通过 | 90.00 | -16.00 | -2.10 | 0.00 / 34 | 0.00 | 24.10 |
| Stable Audio 3 Medium | 5203 | 4.61 | 通过 | 90.00 | -15.70 | -1.50 | -0.42 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b05-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b05-5203.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.83 分）。

**未过 QC 原因**：MiniMax Music 3：ASR/人声泄漏。

#### B06 · 游戏循环 BGM

**Brief**：电子/管弦/芯片任选其一，可无缝循环；30 秒结构闭环、耐听、不疲劳。 目标时长 30s · 112 BPM · G major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.32 | 通过 | 30.00 | -16.00 | -8.00 | -3.03 / 0 | 0.00 | 8.20 |
| MiniMax Music 3 | 5203 | 4.14 | 通过 | 29.99 | -16.00 | -1.50 | -0.01 / 0 | 0.00 | 28.10 |
| ACE Music V1 Flash | 6307 | 4.10 | 通过 | 30.00 | -16.00 | -2.00 | -0.17 / 0 | 0.00 | 12.10 |
| Stable Audio 3 Medium | 4101 | 4.10 | 通过 | 30.00 | -16.00 | -1.50 | 0.00 / 18 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b06-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b06-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b06-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.32 分）。

#### B07 · 活动快剪配乐

**Brief**：明亮、鼓点清楚、适合卡点；50 秒能量递进，适合活动/婚礼/展会快剪。 目标时长 50s · 124 BPM · D major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | 通过 | 50.00 | -14.00 | -2.20 | 0.00 / 42 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | 通过 | 49.99 | -14.20 | -1.40 | -0.01 / 0 | 0.00 | 36.10 |
| ACE Music V1 Flash | 5203 | 4.52 | 通过 | 50.00 | -13.90 | -1.50 | -1.25 / 0 | 0.00 | 16.10 |
| Stable Audio 3 Medium | 6307 | 4.48 | 通过 | 49.97 | -13.70 | -1.30 | 0.00 / 31 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b07-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/stable/b07-6307.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.76 分）。

#### B08 · 公益宣传配乐

**Brief**：温暖钢琴/弦乐、克制、不煽情过度；60 秒有希望感与真实温度，避免廉价公益腔。 目标时长 60s · 76 BPM · F major。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.73 | 通过 | 60.00 | -16.10 | -1.50 | -4.37 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.66 | 通过 | 59.99 | -15.80 | -2.80 | 0.00 / 3 | 0.00 | 56.20 |
| ACE Music V1 Flash | 5203 | 4.66 | 通过 | 60.00 | -15.90 | -2.20 | -0.81 / 0 | 0.00 | 16.10 |
| Stable Audio 3 Medium | 5203 | 4.66 | 通过 | 60.00 | -16.00 | -2.60 | -3.40 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b08-5203.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 5203，4.73 分）。

#### B09 · 有声书 / 冥想氛围床

**Brief**：环境感、无明显强旋律、可作低音量床；180 秒稳定、不疲劳、无人声泄漏。 目标时长 180s · 60 BPM · A minor。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.79 | 通过 | 180.00 | -16.40 | -1.50 | 0.00 / 24927 | 0.00 | 20.20 |
| MiniMax Music 3 | 5203 | 4.66 | 通过 | 179.99 | -15.70 | -1.50 | -0.08 / 0 | 0.00 | 128.40 |
| ACE Music V1 Flash | 4101 | 4.61 | 通过 | 180.00 | -16.00 | -1.70 | -0.04 / 0 | 0.00 | 40.50 |
| Stable Audio 3 Medium | 6307 | 4.61 | 通过 | 180.00 | -16.00 | -3.10 | -6.12 / 0 | 0.00 | 8.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b09-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/stable/b09-6307.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 5203，4.79 分）。

#### B10 · 竖屏短剧情绪段

**Brief**：悬疑/紧张/浪漫任选其一，氛围推进；40 秒短叙事张力，适合转场与反转落点。 目标时长 40s · 96 BPM · C minor。

| 模型 | 最佳 seed | 总分 | QC | 时长 (s) | 母带 LUFS | 真峰值 (dBTP) | raw 峰值 (dBFS) / 削波采样 | ASR 人声 (s) | 耗时 (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | 通过 | 40.00 | -16.00 | -3.10 | -5.61 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | 通过 | 40.00 | -16.10 | -1.50 | -2.65 / 0 | 0.00 | 36.10 |
| ACE Music V1 Flash | 6307 | 4.48 | 通过 | 40.00 | -16.00 | -3.60 | 0.00 / 598 | 0.00 | 16.00 |
| Stable Audio 3 Medium | 4101 | 4.46 | 通过 | 40.03 | -16.10 | -1.50 | -1.60 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b10-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong>（AI 生成 · 附条件模型，仅 TVCN 自产样片/对比页） · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b10-4101.mp3"></audio></div>

**本 brief 最高分**：ACE-Step 1.5 XL Turbo（seed 4101，4.76 分）。

## 每模型 5 个入围 demo（按盲测结果择优）

**ACE-Step 1.5 XL Turbo**（有人声 V 系列优先）：V03 国风 / 古风（中文 75s）（seed 5203，4.65 分，QC 通过）；V01 流行抒情（中文 60s）（seed 6307，4.56 分，QC 通过）；V04 摇滚 / 燃向（中文 60s）（seed 6307，4.54 分，QC 通过）；V08 公益 / 纪念主题曲（中文 75s）（seed 6307，4.49 分，QC 通过）；V02 校园 / 民谣（中文 75s）（seed 4101，4.47 分，QC 通过）。

**MiniMax Music 3**（有人声 V 系列优先）：V01 流行抒情（中文 60s）（seed 6307，4.58 分，QC 通过）；V04 摇滚 / 燃向（中文 60s）（seed 4101，4.56 分，QC 通过）；V02 校园 / 民谣（中文 75s）（seed 6307，4.54 分，QC 通过）；V07 品牌广告歌 Jingle（中英双语 30s）（seed 6307，4.54 分，QC 通过）；V03 国风 / 古风（中文 75s）（seed 6307，4.51 分，QC 通过）。

**ACE Music V1 Flash**（有人声 V 系列优先）：V01 流行抒情（中文 60s）（seed 5203，4.54 分，QC 通过）；V02 校园 / 民谣（中文 75s）（seed 5203，4.53 分，QC 通过）；V03 国风 / 古风（中文 75s）（seed 6307，4.51 分，QC 通过）；V08 公益 / 纪念主题曲（中文 75s）（seed 6307，4.50 分，QC 通过）；V06 儿童 / 绘本（中文 30s）（seed 6307，4.46 分，QC 通过）。

**Stable Audio 3 Medium**（无人声 B 系列）：B08 公益宣传配乐（60s）（seed 5203，4.66 分，QC 通过）；B05 纪录 / 人文情绪（90s）（seed 5203，4.61 分，QC 通过）；B09 有声书 / 冥想氛围床（180s）（seed 6307，4.61 分，QC 通过）；B01 品牌片头 / 声标（5–15s）（seed 4101，4.58 分，QC 通过）；B02 播客片头 / 片尾（15–30s）（seed 4101，4.52 分，QC 通过）。

## 实操步骤：从 brief 到可交付音乐

1. **先分场景**：带歌词演唱走 P8（①/②/③ 三模型）；只要无人声配乐/BGM/LOOP 走 P23（①/②/③/④ Stable Audio 3 Medium）。TTS 旁白、对白、播客口播不纳入音乐模型“有人声”对比。
2. **写 brief 与歌词**：有人声写原创歌词、语种、曲风、BPM、结构（主歌/副歌/尾奏）与目标时长；无人声写清 instrumental only、no vocals、no lyrics、no speech，并写 negative prompt。
3. **先过许可门**：要放进 CC BY 4.0 免费素材包的，只收 ACE-Step 1.5（MIT）输出；MiniMax Music 3、ACE Music V1 Flash、Stable Audio 3 Medium 只留在 TVCN 自产样片与对比页。
4. **同 brief 跑多模型多 seed**：同一 brief/歌词、同一 seed 列表各跑 3 个 seed；记录 checkpoint、步数、CFG、采样器、耗时与失败重试；第 4 模型固定 `stable_audio_3_medium.safetensors`，不得误用 Medium Base。
5. **统一母带与质检**：两遍 loudnorm 输出 48 kHz/24-bit WAV（有人声与片头/广告/活动 -14 LUFS，其余无人声 -16 LUFS，真峰值 ≤ -1.5 dBTP）；有人声做 ASR/歌词回核，无人声做 no-speech 抽检与频谱/循环接缝检查，原始 raw 峰值与削波保留不动。
6. **按 8 维 AI 规则评分排序，逐 brief 择优**：两区分别排名不混榜；排序只是试听入口，真实项目仍应自己听 2–3 个候选再定，交付时附 cue sheet、署名模板、AI 生成披露与许可说明。

## 示例与常见失败（避坑）

- 示例 1（有人声）：V07 品牌广告歌 30 秒中英双语，三模型同词曲各 3 个 seed；表格列出每格最佳 seed 的歌词回核、人声表现、LUFS 与耗时，可直接对照试听。
- 示例 2（无人声）：B01 品牌片头 12 秒，四模型各 3 个 seed，第 4 栏固定 Stable Audio 3 Medium；对照同一 brief 的母带数据与听感。
- 失败 1（ASR 误判）：Whisper 在纯器乐上可能幻听出 “you”“Thank you.”，本页用 noSpeechProb 与短语黑名单复核，当前无人声区 ASR 人声命中 9 条，均如实保留在数据中。
- 失败 2（有人声漏词/咬字不清）：如果 ASR 未检出可辨人声或歌词回核覆盖率低，本页如实标 QC 未过并保留失败 take（当前 5 条未检出），不用 TTS 或器乐冒充人声歌曲。
- 失败 3（raw 削波）：部分 16-bit FLAC 顶满 0 dBFS，直接比较会失真；先记录 raw 峰值与削波采样，再统一两遍 loudnorm 到目标响度与 ≤ -1.5 dBTP，避免把母带修复误写成 raw 无削波。
- 失败 4（循环与版权）：循环版必须检查首尾 100 ms 接缝 RMS 差，避免爆音；不得模仿真人歌手或现有版权旋律，附条件模型输出不要混入免费素材包。

## 许可署名模板（复制即用）

- 使用 ACE-Step（有人声或无人声）：`音乐由 TVCN / ACE-Step 1.5 生成（MIT）· AI 生成`
- 使用 MiniMax Music 3：`音乐：MiniMax-Music3 · AI 生成`
- 使用 ACE Music V1 Flash：`音乐：ACE Music（https://acemusic.ai）· AI 生成`
- 使用 Stable Audio 3 Medium：`Powered by Stability AI · AI 生成`（仅无人声纯器乐）

**免费素材库红线**：CC BY 4.0 免费素材包只收 ACE-Step 1.5（MIT）输出；其余三套附条件模型输出 0 次进入免费包；公开页与样片均做 AI 生成披露。

## 数据、盲测台与下一步

- 聚合数据：`generator/v5/audio-benchmark/audio-benchmark.json`（schema 2.0，含 `scopes.vocal` 72 候选与 `scopes.instrumental` 120 候选的逐任务指标、ASR、8 维评分、排序）；母带记录：`mastering-vocal.json` / `mastering.json`。
- 本地匿名盲测台：`generator/v5/audio-benchmark/blind-test.html`（无人声四模型匿名 A/B/C/D）与 `blind-test-vocal.html`（有人声三模型匿名 A/B/C）；仅供本地自测，不随站公开匿名映射。
- 管线页：[P8 MV / 音乐视觉](/pipelines/music-video/) · [P23 纯器乐配乐](/pipelines/instrumental-score/)；片型页：[纯器乐配乐](https://tvcn.org/formats/instrumental-score/)；场景：[S56](https://tvcn.org/finder/s56/)。
- 历史边界：2026-12-29 的 Medium Base 无人声盲测数据归档在 `generator/v5/audio-benchmark/legacy-medium-base-2026-12-29/`，仅作历史记录，不冒充 Medium 结果。
- 所有数据来自本机 RTX 5090 Laptop 24GB 实跑；不含真人听感或母语人工审校声明。
