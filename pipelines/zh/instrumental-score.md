---
title: "纯器乐配乐 / BGM / LOOP：本地 AI 视频管线（P23）"
summary: "面向不要人声的配乐、背景床、声标与循环 BGM：同一双语 brief 由 ACE-Step 1.5 XL Turbo、MiniMax Music 3、ACE Music V1 Flash、Stable Audio 3 Medium 四套本地模型各跑至少 3 个 seed，经无人声抽检、响度归一、首尾/循环检查与盲测评分后择优交付。"
lang: zh
slug: pipeline-instrumental-score
section: pipelines
type: pipeline
pipeline_id: P23
pipeline_order: 23
pipeline_slug: instrumental-score
pipeline_group: live-audio
pipeline_status: evidence
premium_stack: "ACE-Step 1.5 XL Turbo（MIT，零条件，可进免费素材）+ MiniMax Music 3（附条件）+ ACE Music V1 Flash（附条件）+ Stable Audio 3 Medium（附条件）四模型同 brief 盲测；综合最优用于 TVCN 自产样片，零条件分支用于 CC BY 4.0 免费素材。"
zero_stack: "全程只用 ACE-Step 1.5 XL Turbo（MIT）：8 步 euler/simple、CFG 1、歌词位 [instrumental]，ComfyUI 本地生成；FFmpeg 做响度、裁切、淡入淡出与循环接缝处理。"
budget_stack: "B 档：单模型 ACE-Step 1.5 出 2–3 个 seed 后人工择一，只交付 48k/24-bit WAV 转 320k MP3；C 档：先用 ffmpeg 从已有合法 BGM 库裁剪循环，不做生成。"
license_note: "四模型均为免费商用许可（ACE-Step 为 MIT 零条件；MiniMax Music 3 / ACE Music V1 Flash / Stable Audio 3 Medium 为附条件社区许可，须逐项满足营收阈值、署名/注册与 AI 披露）。附条件模型输出只用于 TVCN 自产样片与对比页，不进 CC BY 4.0 免费素材包；TVCN 不提供在线生成服务；不得模仿真人歌手或现有版权旋律。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-30
last_verified: '2026-12-30'
review_due: '2027-06-30'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 16
level: intermediate
hero_eyebrow: "管线 P23 · 纯器乐配乐 / BGM / LOOP"
related: ["ai.studio-voice","ai.pipeline-music-video","ai.pipeline-audiobook-audio-drama"]
---

## 1. 一句话判断：什么情况下走 P23

**适合谁**：只要音乐、不要人声的剪辑师、播客主、课程制作者、游戏与直播创作者、活动快剪与公益/纪录短片作者。**解决什么**：把“来一段有科技感但不抢旁白的 75 秒背景床”这种模糊需求，变成可复现的双语 brief、四模型候选、客观检测与盲测评分。**典型输出**：5–15 秒声标、15–180 秒 BGM、180–480 秒长氛围床、15–30 秒可循环 LOOP；48 kHz WAV 母带（按模型实际支持规格转码）、320 kbps MP3 预览、cue sheet、模型/许可/署名记录与盲测分数。

**真实状态徽标**：`实跑证据`（四模型本机已加载并实跑；10 个 brief × 4 模型 × 3 seed 的盲测数据与公开对比页见 `/models/audio/` 与 AI 站 P23 页面；第三方模型的具体曲目以实测数据为准，不预设立场）。

**不适合**：需要歌词、真人演唱、说唱、念白或明确歌手音色的场景，改用 P8 音乐 MV 或 P21 有声书/音频剧；需要“像某位真人歌手/某首现有歌曲”的模仿需求直接拒绝；需要在线输入 prompt 实时出曲的服务不适用（本管线只做本地静态生产与教程，不对外提供生成服务）。

## 2. 适用与不适用场景

**直接挂接场景**：S56 无人声纯音乐 / 配乐 / BGM / LOOP（首选）；S79 心理 / 睡眠 / 正念 / 冥想放松（P23 为配乐分支）；S05 婚礼 / 毕业 / 生日纪念（配乐备选）；S07 儿童绘本（章节配乐备选）；S08 儿歌 / 启蒙动画（纯器乐伴奏备选）；S18 叙事短片、S19 竖屏短剧、S20 动画短片、S21 人文纪录、S22 音乐 MV、S23 有声书、S54 散文诗/实验影像、S55 原创歌曲 demo、S14 产品广告、S16 信息流广告、S24 活动快剪、S35 科技发布 LOOP、S36 公益宣传、S94 旗舰店大促、S95 新品上市。

**不要用它**：S12 播客/访谈需要真人对话；S15 开箱测评需要现场口播；S29 多语言配音需要人声；S74 健康科普需要旁白讲解。需要“人声 + 音乐”的整曲，走 P8 并单独核对词曲/演唱/声音克隆授权。

## 3. 输入准备清单

- **必需**：用途（声标 / 播客片头 / 讲解床 / 活动快剪 / 循环 BGM / 纪录配乐 / 章节床）、目标时长、情绪与风格（3–5 个形容词）、是否要求无缝循环、发布范围（TVCN 自产样片 / 客户商用 / 免费素材包）。
- **推荐**：BPM 范围、调性、乐器编制、结构（intro / build / loop / outro）、参考禁令（不得出现人声、歌词、念白、合唱、哼唱、模仿真人歌手、现有版权旋律）、旁白是否有中频留白需求。
- **可选**：现有品牌声标动机、剪好的画面时间线、旁白音轨（用于判断 200 Hz–4 kHz 留白）、平台响度目标（默认 −16 LUFS，短视频平台可到 −14 LUFS）。
- **缺少时先做什么**：只有一句想法时，先填“音乐 brief 六格表”（用途/时长/情绪/乐器/结构/禁止项）；没有画面时先做 15 秒静帧或文字分镜；没有明确循环需求时不要默认做 LOOP。

## 4. 路线分支树

| 分支 | 适用场景 | 时长 | 结构要求 | 首选模型口径 | 样例 |
| --- | --- | --- | --- | --- | --- |
| `sting-opener` 片头/声标 | S14、S16、S35、S56、S94 | 5–15 秒 | 2 秒内亮动机、中段轻推、干净收束 | 按四模型盲测短结构得分 | B01 品牌片头声标 |
| `brand-cue` 品牌/产品配乐 | S05、S14、S18、S55、S56 | 30–60 秒 | 起承转合 + 明确落点 | 按盲测商业完成度与卡点 | B04 产品广告配乐 |
| `explainer-bed` 讲解/课程床 | S10、S11、S47、S56 | 60–180 秒 | 低干扰、稳定动态、中频留白 | 低干扰/可剪辑测试胜出模型 | B03 讲解背景床 |
| `loop-bgm` 无缝循环 BGM | S07、S08、S19、S20、S35、S56 | 15–30 秒 | 首尾同和声/同节奏态，8 小节闭环 | 循环接缝与耐听测试胜出模型 | B06 游戏循环 BGM |
| `narrative-score` 纪录/剧情配乐 | S18、S19、S20、S21、S54、S56 | 40–300 秒 | 三幕情绪弧线，留白，不抢旁白 | 盲测情绪弧线与动态范围 | B05、B10 |
| `chapter-bed` 有声书/冥想章节床 | S23、S79、S56 | 180–480 秒 | 无强旋律、无脉冲、稳定长时 | 长时稳定与低疲劳测试 | B09 长氛围床 |
| `event-cue` 活动快剪配乐 | S24、S57、S58、S59、S90 | 45–90 秒 | 清晰节拍、每 4 小节卡点、能量递进 | 节拍清晰度与卡点测试 | B07 活动快剪 |
| `free-pack-bgm` 免费素材 BGM | M03、M05、M07、M10 | 6–30 秒 | 干净首尾、可循环、零条件许可 | **仅 ACE-Step 1.5 XL Turbo** | FA09–FA12 配套 BGM |

## 5. 10 工位生产表

| 工位 | 输入 | 本地工具 / 模型 | 动作 | 输出 | 通过标准 | 常见失败与返工 |
| --- | --- | --- | --- | --- | --- | --- |
| 00 立项 | 用途、时长、发布范围 | 人工 + 许可登记表 | 确认无人声、是否循环、是否可进免费素材包；查模型许可与署名 | 一页 brief + 模型候选表 | 用途/时长/禁止项齐全；附条件模型只用于自产样片 | 先跑再问许可导致返工：先过许可门禁 |
| 01 故事/结构 | brief | 人工 + Qwen3 14B/8B 仅做结构脑暴 | 写 3 段或 8 小节结构、情绪曲线、卡点 | 结构表（秒点/小节） | 时长与结构匹配；循环版首尾状态一致 | 结构写成散文：必须落到秒点 |
| 02 剧本/brief | 结构表 | 人工 | 写中英双语 brief：风格、乐器、BPM、调性、混音、禁止项 | `briefs.json` 一条 | 中英同义；明写 instrumental only / no vocals / no lyrics / no speech | 只写“史诗感”没有乐器与 BPM：重写 |
| 03 分镜/cue | brief | 人工 + 表格 | 标出各段意图（intro/build/peak/outro）与剪辑可用区间 | cue sheet | 每段有入点/出点/用途 | 只给整曲：必须给可剪辑点 |
| 04 关键帧/参数 | brief、模型清单 | ComfyUI 工作流 | 固定四个工作流：ACE-Step 8 步 euler；MiniMax 30 步 euler cfg1.7；ACE Flash 15 步 ab3；Stable Audio 3 Medium 8 步 lcm cfg1 | 参数与 seed 表 | 参数来自官方模板/实测，可复现 | 混用参数导致崩溃：回官方推荐 |
| 05 声音生成 | brief、seed | ACE-Step 1.5 XL / MiniMax Music 3 / ACE Music V1 Flash / Stable Audio 3 Medium | 每模型同 brief 至少 3 seed；记录耗时、请求时长、输出文件 | 候选 FLAC + `runs.json` | 四模型均有候选或如实标失败；seed 固定记录 | 显存不足/节点报错：串行单任务、释放显存、查 `/history` 错误 |
| 06 候选筛选 | 候选音频 | faster-whisper small / ffmpeg / Python 频谱 | ASR 回核无语音；检查时长、峰值、削波、静音、循环接缝 | `audio-analysis.json` | ASR 无 speech；母带无削波（raw 峰值/削波另记）；时长误差在容差内（短曲 ±1s、长曲 ±3s） | ASR 把音乐误判成人声：人工听/频谱复核并记“疑似”不直接采用 |
| 07 剪辑与循环 | 入选候选 | FFmpeg | 裁切、淡入/淡出 50–300ms、循环交叉淡化 80ms、统一响度 | WAV + MP3 + 循环版 | 首尾无爆音；循环接缝 RMS 突变 < 0.5 dB；响度达标 | 直接硬切产生咔哒：用短交叉淡化并重测接缝 |
| 08 响度/格式 | 剪辑后音频 | FFmpeg loudnorm、ffprobe | 统一到目标 LUFS、真峰值 ≤ −1 dBTP；48 kHz WAV 母带 + 320k MP3 预览 | 交付音频 | 响度/峰值/采样率/声道实测记录 | 单遍 loudnorm 不准：两遍测量再线性归一 |
| 09 盲测/交付 | 全部候选与检测 | 静态盲测页 + 评分表 + 许可模板 | 匿名 A/B/C/D 8 维评分；写选型矩阵、署名、AI 披露、归档 | 盲测报告 + cue sheet + 复现包 | 每 brief 有择一理由；附条件模型未进免费包；页面署名齐全 | 只看总冠军：按用途分开推荐，不评单一总冠军 |

## 6. 模型与许可

| 模型 | 许可 | 实测状态 | 营收/地域条件 | 强制署名 / 披露 | 公开范围 | 免费素材包 |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo (`acestep_v1.5_xl_turbo_bf16.safetensors`) | MIT | 本机已验证（ComfyUI 实跑 + 盲测） | 无 | 无强制模型署名；仍须披露 AI 生成 | 全球公开，可商用 | **可进入 CC BY 4.0 免费素材包** |
| MiniMax Music 3 (`minimax_music3_dit_int8_convrot.safetensors`) | MiniMax-Music3 Community License | 本机已验证 | 年营收 < US$20M；许可全文无地域排除（旧计划“地域排除”注记已更正） | 显著展示 `MiniMax-Music3`；公开内容披露 AI 生成；托管生成须防侵权 | 仅 TVCN 自产样片与对比页 | 禁止 |
| ACE Music V1 Flash (`ace_music_v1_flash_int8_convrot.safetensors`) | ACE Music v1 Flash Community License | 本机已验证 | 过去 12 个月营收 < US$500K；超过 30 天内书面通知并另约；无地域排除 | 展示 `ACE Music` 并链接 `https://acemusic.ai`；AI 披露；不得做音乐生成主服务/API；不得训练其他模型；不得模仿真人歌手 | 仅 TVCN 自产样片与对比页 | 禁止 |
| Stable Audio 3 Medium (`stable_audio_3_medium.safetensors`) | Stability AI Community License + Gemma Terms | 本机已验证（2026-12-30 按 Medium 重跑；8 步 lcm/simple CFG 1） | 年营收 < US$1M；商业用途须注册；无地域排除 | 显著展示 `Powered by Stability AI`；AI 披露；T5Gemma 文本编码器受 Gemma Terms（含 3.2 限制）约束 | 仅 TVCN 自产样片与对比页；只做无人声 | 禁止 |

**选型口径**：零条件免费素材 → 只用 ACE-Step 1.5 XL Turbo；TVCN 自产样片/教程对比 → 四模型都跑，按场景盲测数据分别推荐，不预先封“总冠军”。**本机已验证**：四个 checkpoint 与节点均于 2026-12-29 加载并实跑 10 秒 smoke；`local-model-readiness.json` 已记录。2026-12-30 起固定使用 `stable_audio_3_medium.safetensors`（8 步 lcm/simple CFG 1）；2026-12-29 的 Medium Base 数据只归档在 `legacy-medium-base-2026-12-29/` 作为历史，不冒充 Medium。

## 7. 真实样片与四模型对比

- **盲测矩阵**：B01 品牌声标 12s、B02 播客片头 20s、B03 讲解背景床 75s、B04 产品广告 30s、B05 纪录取材 90s、B06 游戏循环 30s、B07 活动快剪 50s、B08 公益配乐 60s、B09 长氛围床 180s、B10 竖屏短剧情绪 40s；每模型每 brief 3 个 seed（4101 / 5203 / 6307）。
- **检测与评分**：候选统一转码/归一后做 ASR 无语音核验、时长/峰值/削波/首尾静音检查；8 维评分 0–5 分：音乐性、场景适配、混音制作、无人声纯净度、起止可剪辑、循环/长时稳定、技术合规、许可发布适配。
- **数据与页面**：`generator/v5/audio-benchmark/audio-benchmark.json`（生成后的聚合结果）、`/models/audio/` 公开对比页、AI 站 P23 页面的“四模型对比”模块；每模型按盲测择优给出 5 个不同 brief 的入围 demo（不凑数），ACE-Step 的入围/达标结果另做免费 BGM 支线。
- **边界**：本页只做静态试听与教程，不提供在线生成；附条件模型样本页均标署名与许可，不进免费素材包；若某 brief 的某模型发生人声泄漏或崩坏，在数据中如实标 `rejected` 与原因。


<!-- BENCH-RESULTS -->
**2026-12-30 实跑结果回填（无人声四模型：AI 多维自动检测 + 规则评分，不是真人听感评审）**：① ACE-Step 1.5 XL Turbo、② MiniMax Music 3、③ ACE Music V1 Flash、④ **Stable Audio 3 Medium**（`stable_audio_3_medium.safetensors`，8 步 lcm/simple CFG 1）在 B01–B10 共 10 个无人声 brief × 3 seed = 120 个任务全部实跑；本区第 4 模型不使用 Medium Base，2026-12-29 的 Base 旧数据只归档在 `legacy-medium-base-2026-12-29/`。raw 先记录峰值/削波，再统一两遍 loudnorm 到目标响度（片头/广告/活动 -14 LUFS，其余 -16 LUFS，真峰值上限 -1.5 dBTP）入 48kHz/24-bit WAV 母带后检测与试听；评分基于母带。

- **自动评分总览**：ACE-Step 1.5 XL Turbo（均分 4.74，QC 通过 30/30，ASR 人声命中 0 条）；MiniMax Music 3（均分 4.48，QC 通过 21/30，ASR 人声命中 9 条）；ACE Music V1 Flash（均分 4.51，QC 通过 30/30，ASR 人声命中 0 条）；Stable Audio 3 Medium（均分 4.50，QC 通过 30/30，ASR 人声命中 0 条）。
- **逐 brief 最高分推荐（同 brief 四模型对比，不分总冠军）**：B01 品牌片头 / 声标→ACE-Step 1.5 XL Turbo（4.80）；B02 播客片头 / 片尾→ACE-Step 1.5 XL Turbo（4.74）；B03 课程 / 讲解背景床→ACE-Step 1.5 XL Turbo（4.83）；B04 产品广告配乐→ACE-Step 1.5 XL Turbo（4.80）；B05 纪录 / 人文情绪→ACE-Step 1.5 XL Turbo（4.83）；B06 游戏循环 BGM→ACE-Step 1.5 XL Turbo（4.32）；B07 活动快剪配乐→ACE-Step 1.5 XL Turbo（4.76）；B08 公益宣传配乐→ACE-Step 1.5 XL Turbo（4.73）；B09 有声书 / 冥想氛围床→ACE-Step 1.5 XL Turbo（4.79）；B10 竖屏短剧情绪段→ACE-Step 1.5 XL Turbo（4.76）。
- **逐 brief 试听、每模型 5 个入围 demo、选型矩阵与许可署名模板**：见 [/models/audio/](/models/audio/)；逐任务指标见 `generator/v5/audio-benchmark/audio-benchmark.json` 与 `audio-analysis.json`；母带记录 `mastering.json`；本地匿名盲测台 `generator/v5/audio-benchmark/blind-test.html`。
- **免费素材边界**：只有 ACE-Step 1.5（MIT）输出可进 CC BY 4.0 免费素材包；MiniMax Music 3、ACE Music V1 Flash、Stable Audio 3 Medium 三套附条件模型输出仅用于 TVCN 自产样片与对比页，0 次进入免费素材包；本页不提供在线生成服务。
<!-- /BENCH-RESULTS -->

## 8. 完整案例复盘：B03 75 秒讲解背景床

- **背景**：微课/讲解视频需要 75 秒低干扰背景床，旁白在中景说话，要求无强旋律、无鼓点冲击、可无缝送入下一段。
- **输入 brief**：见 `generator/v5/audio-benchmark/briefs.json` 的 B03；中英同义，明确 86 BPM、C 大调、4/4、极简氛围电子、无主导旋律、中频留白、循环友好。
- **候选与参数**：四模型同 brief 各 3 seed：ACE-Step 8 步 euler/simple CFG1，歌词位 `[instrumental]`；MiniMax 30 步 euler/simple CFG1.7 top_k 50，空歌词；ACE Flash 15 步 ab3/simple CFG1，空歌词；Stable Audio 3 Medium 8 步 lcm/simple CFG1，negative 含 vocals/singing/speech 等。
- **失败与否决**：raw 先如实记录峰值与削波；统一母带后仍出现明显人声/哼唱、削波（真峰值高于 −1 dBTP）、时长不足、低频糊成一片或主旋律抢旁白者直接 `rejected`；具体每模型被否决曲目与原因记录在 `audio-benchmark.json` 的 `tasks` 与 `scores`。
- **最终交付**：每模型取该 brief 最高分一曲入对比页；TVCN 自产示例按盲测结果选该用途推荐模型；ACE-Step 若达 QC 标准，截取 15–30 秒干净段落做免费 BGM 候选（单独 QC 后入 M03/M11 包）。
- **耗时与硬件**：RTX 5090 Laptop 24GB，ComfyUI 0.50.0，单任务串行；实际每任务耗时写在 `runs.json` 的 `elapsedSec`（以实跑为准，不编造）。
- **可复用经验**：低干扰床不要写“史诗/燃”，要写“no dominant lead melody, steady dynamics, midrange pocket for narration”；negative 必须包含 humming 与 vocal chops；首尾各留 50–150ms 干净淡入淡出更易剪。

## 9. 失败修复手册

| 症状 | 根因 | 检测方法 | 修复 / 重跑策略 | 何时放弃 |
| --- | --- | --- | --- | --- |
| 出现哼唱、la-la、念白或人声切片 | 模型默认偏歌曲；prompt 未禁止或歌词位为空不等于无人声 | faster-whisper 回核 + 频谱 300–3400 Hz 共振峰 + 人工/AI 试听 | prompt 强调 instrumental only/no vocals/no lyrics/no speech/no choir/no humming；negative 加 vocals, singing, speech, choir, humming；仍漏则换 seed 或换模型 | 同一模型 3 seed 均漏人声则弃用该模型该 brief |
| 低频糊、旁白进不来 | 铺底过厚、200–800 Hz 拥挤 | ffmpeg 频谱图 + 对比旁白试混 | 减 pad/ bass 音量，加 “sparse midrange pocket for voice-over”，高通 60–80 Hz 清理次低频 | 三次重跑仍浑浊则换极简 brief |
| 响度忽大忽小或爆音 | 多段生成拼接、未统一响度 | ffprobe peak + loudnorm 实测；看削波采样 | 先修剪再两遍 loudnorm 到 −16 LUFS，真峰值 ≤ −1 dBTP；WAV 母带另转 320k MP3 | 不可修复的重度削波直接弃用 |
| 开头/结尾突然截断 | 生成边界未留白 | 看波形首尾 100ms | 裁掉首尾异常，加 50–300ms 淡入/淡出 | 首尾均截断且无法补则重跑 |
| LOOP 接缝掉拍/突变 | 首尾和声或节奏状态不同 | 首尾各 100ms 做 RMS/波形接缝检查；循环播放 3 次 | 用 8 小节闭环 prompt；80ms 交叉淡化；必要时剪到同一鼓点循环 | 2 次裁切仍不齐则放弃 LOOP 版，只交普通 BGM |
| 长曲后段漂移/失焦 | 长时生成稳定性有限 | 每 30 秒抽检能量/主题；ASR 无语音 | 截取前 60–120 秒稳定段落；或分段生成后交叉淡化 | 后段明显崩坏就只交短版，不冒充完整长曲 |
| 生成被截短或时长不足 | 模型最大时长限制或提前结束 | ffprobe 实测时长与请求时长对比 | 缩短目标或改模型上限内；交付文档写实测时长不写请求时长 | 缺口 > 20% 则重跑 |
| 风格不对（太燃/太甜/太吵） | prompt 抽象词过多、缺具体乐器与用途 | 对照 brief 逐项核 | 改写成具体乐器+BPM+调性+结构；negative 加 drums/lead melody 等 | 两轮仍偏题则换模型或重写 brief |
| 附条件模型被误放进免费包 | 未按来源模型过滤 | 跑 `audit-model-license` 与 `audit-free-assets` | 免费包只允许 ACE-Step；页面/元数据写明限制并移除 | 发现混入立即回滚该包并重发审计 |
| 署名/许可缺项 | 发布页漏写 | 对照四模型许可表逐项勾 | MiniMax 显示 `MiniMax-Music3`；ACE Flash 显示 `ACE Music` 并链接；Stable 显示 `Powered by Stability AI`；全部披露 AI 生成 | 未补齐前不公开该模型样本 |

## 10. 质量交片核对表

**必须过**：四模型登记与就绪状态真实；无人声（ASR 无 speech + 频谱/听感复核）；目标时长实测达标（短曲 ±1s、长曲 ±3s）；峰值 ≤ −1 dBTP、无削波、响度达标；首尾干净（循环版首尾 100ms 接缝通过）；无版权旋律/真人歌手模仿；模型署名、许可与 AI 披露写入页面和元数据；附条件模型 0 次进入免费素材包；盲测数据中每个入选样本有 8 维评分与理由。
**可选优化**：立体声宽度、分轨式结构、额外 9:16 可视化、多语 cue sheet、BGM 情绪变体。**AI 多维审核**：覆盖完整性、许可、无人声、链接与性能由 `verify:full` 自动检查；试听判断为 AI 走查，不是真人听感测试，页面如实标注。

## 11. 模板与复现包

- `generator/v5/audio-benchmark/briefs.json`：10 个双语 brief、统一 negative、四模型参数与 seed 表；
- `generator/v5/audio-benchmark/run-benchmark.mjs`：ComfyUI 批量生成与断点续跑脚本；
- `generator/v5/audio-benchmark/run-benchmark.mjs`（四模型 ComfyUI 实跑与断点续跑）、`master_audio.py`（raw 峰值记录 + 两遍 loudnorm 统一母带）、`analyze_audio.py`（ffprobe/ebur128/频谱/ASR/8 维 AI 规则评分）、`build-audio-pages.mjs`（公开对比页、试听转码与本地盲测台）；
- 复现包 `content/local-ai-video-production/pipelines/repro/instrumental-score/`（含 README、brief 模板、ComfyUI 四工作流、cue sheet 模板、许可/署名模板、检查清单）；
- 提示：替换 brief 中的用途/时长/BPM/乐器即可复用；模型权重与输出音频不上传 Git，只登记哈希与 Release 清单。

## 12. 相关素材与下一步

- 免费素材用途：M03 知识与课程、M05 有声书与冥想、M07 存量再加工、M10 健康生活方式（只使用 ACE-Step 零条件分支；真实包状态以素材站为准）。
- 管线下游：P8 音乐 MV（有人声歌曲）、P21 有声书/音频剧（章节 + 配乐床）、P9 知识教程（背景床）、P18 活动快剪。
- 下一步：打开 `/models/audio/` 看四模型对比与署名；去 `/finder/s56/` 看 S56 场景页；去 `/formats/instrumental-score/` 看片型清单；下载复现包后先跑 B01 12 秒 smoke，再跑自己的 brief。

## 参考来源与模型许可链接

- ACE-Step 1.5 XL Turbo（MIT）：<https://github.com/ace-step/ACE-Step>
- MiniMax Music 3（MiniMax-Music3 Community License）：<https://huggingface.co/MiniMaxAI/MiniMax-Music3>
- ACE Music V1 Flash（ACE Music v1 Flash Community License）：<https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash> · <https://acemusic.ai>
- Stable Audio 3 Medium（Stability AI Community License + Gemma Terms）：<https://huggingface.co/stabilityai/stable-audio-3-medium>
- 站内四模型对比、逐 brief 试听与许可登记：[/models/audio/](/models/audio/)；模型许可登记表：`generator/v5/data/model-license-registry.json`。

> 状态说明：四模型均于 2026-12-29 在本机加载并通过 10 秒 smoke；全量盲测与聚合数据随本轮本地工作写入，所有时长、响度、耗时与评分均以生成后的实测数据为准；本页不声称真人试听或母语人工审校。