---
title: "本地模型与许可矩阵：先过免费商用门槛，再按质量选"
summary: "本地 AI 出片选型矩阵（2026-12-28 口径）：第一门槛是“可免费商用”——允许年营收、地域、署名、AI 标识等附条件，但须逐项登记核对；在此范围内按画质/效果优先，同档看管线适配度、社区口碑与限制更少，Apache-2.0 / MIT 作零条件降级；非商用/研究许可禁用。视频 LTX-2.5（本片主选、附条件）与 Wan 2.2 5B（零条件兜底），允许市场可用 MiniMax H3；图像 Qwen-Image 2512；旁白 Qwen3-TTS 0.6B CustomVoice；配乐 ACE-Step 1.5（MIT）；字幕 faster-whisper；附 24GB 参考机实测耗时、显存与禁用名单。"
lang: zh
slug: studio-stack-models
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "本地栈 · MODELS"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"产出":"一张属于你的下载清单：每类模型选 1 个主用 + 1 个备选，标注量化、磁盘、显存与许可","时间":"选型 10 分钟；下载 30–120 分钟（看带宽）","花费":"0 元；只花磁盘与电费","难度":"中级：要看得懂参数量、量化和许可名","不适合":"不愿意核对许可就想商用的用户"}
related: [ai.studio-stack-hardware, ai.studio-stack-licenses, ai.studio-benchmarks, ai.studio-video]
---

## 先看结论：许可一票否决，质量只在过门槛的模型里排

本地 AI 出片选型最容易犯的错，是只看画质不看许可，或者把“附条件免费商用”当成“无条件的随便商用”。正确顺序只有一条：

1. **第一关·许可**：只选**可免费商用**的模型（允许年营收、地域、署名、AI 标识等附条件，但须逐项登记核对）；过门槛后在范围内按画质/效果优先，同档看管线适配度与社区口碑，**Apache-2.0 / MIT / CC0** 作零条件降级；非商用/研究许可（FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS / ChatTTS、MusicGen）直接禁用。
2. **第二关·质量**：过门槛后选画质、稳定性、可控性最好的；同质量选限制更少、显存更低的。
3. **第三关·附条件条款**：营收门槛、地域排除、UI 署名、AI 披露等附条件免费商用条款，逐项核对、确认适用主体并明确接受后使用，在 `license-ledger.csv` 写清条款、链接、核验日期与证据。

**《渡口的灯》实跑组合**（已如实登记）：图像 Qwen-Image 2512（Apache-2.0）· 视频 LTX-2.5（合并年营收 <US$10M、不得直接竞争、按要求 AI 披露，附条件免费商用）· 旁白 Qwen3-TTS 0.6B CustomVoice（Apache-2.0）· 配乐 ACE-Step 1.5 turbo（MIT）· 环境声/音效 numpy/scipy 自制 · ASR faster-whisper small（MIT）· 字体 LXGW WenKai Medium（OFL 1.1）。**要求零条件的新项目：视频改用 Wan 2.2 5B（Apache-2.0）；非美欧英韩发布且年营收 <US$20M 的原生对白项目可把 MiniMax H3 列为附条件候选（需署名 “Powered by MiniMax H3”）。**

<figure class="studio-figure" data-studio-figure="model-matrix">
  <img src="/assets/studio/diagrams/model-matrix.svg" alt="本地模型矩阵：图像 Qwen-Image 2512、视频 LTX-2.5 与 Wan 2.2 5B、旁白 Qwen3-TTS、配乐 ACE-Step 1.5、ASR faster-whisper，以及非商用模型禁用名单" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>图 1 · 按工位选模型：绿色为已过门槛，橙/红为附条件或禁用 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 分类模型矩阵

| 工位 | 主用（参考机实跑） | 许可 | 参考机实测 | 备选 / 兜底 | 不选 / 禁用 |
|---|---|---|---|---|---|
| 04 关键帧 | **Qwen-Image 2512**（文生图，横屏 1280×720） | Apache-2.0（零条件） | 19 任务 157.8 秒（单任务 6.0–20.2 秒），峰值 23,678 MiB | 显存不足走 B/C 档降分辨率或云补位；多参考且营收 <US$5M 可评估 FLUX 3 Klein（附条件） | FLUX.1 dev（非商用）、FLUX.2 klein 9B（FLUX NCL）、Qwen-Image 2.1（研究许可） |
| 06 镜头（本片） | **LTX-2.5**（图生视频 1280×704 / 121 帧 / 24fps） | LTX 开放模型许可（附条件免费商用）：合并年营收 <US$10M；不得直接竞争；按要求 AI 披露 | 25 条 take 执行 1,566.1 秒（单条 58.4–78.2 秒），峰值 23,936 MiB | 零条件改 Wan 2.2 5B | 任何非商用/研究许可的视频权重 |
| 06 镜头（零条件） | **Wan 2.2 5B**（图生视频，Apache-2.0） | Apache-2.0（零条件） | 本片未启用（选它时需自己实测） | 12–16GB 显存档的 B 档首选，576p / 720p 起步 | — |
| 06 对白/口型（允许市场） | MiniMax H3（仅在非美欧英韩、营收 <US$20M） | MiniMax H3 社区许可（附条件）：排除美国/欧盟/英国/韩国；须署名 “Powered by MiniMax H3” | 本片无对白、面向全球，未使用；按管线需要另测 | 零条件替代 Wan 2.2 S2V-14B / Kandinsky 6.0 | 面向美欧英韩发布时禁用 H3 免费条款 |
| 01 故事（可选） | Qwen2.5 14B Q4_K_M / 7B Q4_K_M（Ollama） | Apache-2.0（零条件） | 主样片《渡口的灯》人工定稿，**未调用 LLM** | 7B 省显存，14B 更稳 | 任何非商用文本权重 |
| 05 旁白 | **Qwen3-TTS 0.6B CustomVoice**（speaker=Uncle_Fu，CPU） | Apache-2.0（零条件） | 15 条 take 245.9 秒（CPU） | CPU 可跑，无独显也能用 | F5-TTS / ChatTTS（NC）；未经授权的他人音色 |
| 05 配乐 | **ACE-Step 1.5 turbo**（50 秒纯音乐，2 选 1） | MIT（零条件） | 2 条 20.3 秒，峰值 14,600 MiB | 不配乐，只留环境声也可 | MusicGen（权重非商用） |
| 05 环境/音效 | numpy + scipy 自制 | 自制（项目原创） | 50 秒动态天气床 + 10 个动作音效 | res.tvcn.org 的 CC0 素材并留证 | 来源不明的“免费音效包” |
| 05/08 回听 | faster-whisper small（CPU int8） | MIT（零条件） | 15 条 take 27.3 秒；成片转写 3.41 秒 | 仅回听核对，不入成片 | 商用不明 ASR 权重 |
| 08 字幕字体 | LXGW WenKai Medium v1.530 | SIL OFL 1.1（零条件） | 5 条字幕 + 片头标题渲染正常 | 思源黑体（OFL） | 版权不明的商业字体 |

## 量化与显存口径

| 精度/格式 | 含义 | 相对显存 | 备注 |
|---|---|---|---|
| FP16 / BF16 | 16 位半精度 | 100%（基准） | 24GB 卡跑大模型通常不够 |
| FP8 | 8 位浮点 | 约 50–55% | 40 系 / 50 系可用 |
| INT8 | 8 位整数 | 约 50% | 兼容面广，画质接近 FP8 |
| NVFP4 | 4 位 + 缩放因子 | 约 25–30% | 40 系/50 系原生支持最好；LTX-2.5、Qwen-Image 2512、Wan 5B 在参考机用这类低比特权重 |
| GGUF Q4_K_M | 4 位量化（文本 LLM） | 7B 约 5GB；14B 约 9–10GB | 文本可选，不影响主片出图 |

**显存预算以 `nvidia-smi` 的 MiB 实测为准**：参考机标称 24,463 MiB，Qwen-Image 2512 峰值 23,678 MiB、LTX-2.5 峰值 23,936 MiB，只剩 500–600 MiB 余量；出片时不要同时开图像与视频工作流。

## 完整代入例：《渡口的灯》用了什么、没用什么

| 模型 / 工具 | 在《渡口的灯》里做了什么 | 许可登记 | 是否进成片 |
|---|---|---|---|
| Qwen-Image 2512 | 5 张角色/场景/道具板 + 10 张终选首帧 + 4 张 q2 重跑（19 任务） | Apache-2.0 | 是（10 张首帧） |
| LTX-2.5 | 10 镜 × 2–3 条 = 25 条 1280×704 take，选 10 条 | 社区许可：年营收约 <US$10M 免费商用、不得直接竞争；台账已登记 | 是（10 条镜头） |
| Qwen3-TTS 0.6B CustomVoice | 5 句旁白 × 3 take = 15 条，选 5 条 | Apache-2.0 | 是（5 句旁白） |
| ACE-Step 1.5 turbo | 2 条 50 秒配乐，选 take1 | MIT | 是（bgm.wav） |
| numpy / scipy 自制 | 50 秒动态天气床 + 10 个动作音效 | 自制 | 是（amb + sfx） |
| faster-whisper small | 逐条 take 与成片 ASR 回核 | MIT | 否（只做质检） |
| LXGW WenKai Medium | 片头标题与 5 条字幕 | SIL OFL 1.1 | 是（烧录字幕） |
| MiniMax H3 | 本地对照观察，不公开输出 | 未入片 | 否 |
| Wan 2.2 5B | 兜底候选，本片未启用 | Apache-2.0 | 否 |
| Qwen2.5 | 文本备选，本片人工定稿未调用 | Apache-2.0 | 否 |

## 验收清单

- [ ] 每类模型只留 1 个主用 + 1 个备选，写清模型名、版本、许可名与链接
- [ ] 商用项目里没有 FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS、ChatTTS、MusicGen
- [ ] 可免费商用的模型过门槛；零条件与附条件分开，营收/地域/署名/AI 披露条款已逐项登记到台账
- [ ] LTX-2.5 的合并年营收 <US$10M、“不得直接竞争”与 AI 披露已如实写明；要求零条件的项目已换 Wan 2.2 5B
- [ ] 音色来源有授权说明，不克隆未经授权的他人声音
- [ ] 已记录至少 1 条本机实测（耗时、峰值显存），不是只抄参考机数字
- [ ] 显存预算来自 `nvidia-smi` 实测 MiB，留有 1GB 左右余量

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 商用成片用了非商用模型 | 下载时只看画质，没看模型卡 | 按[许可与合规](/studio/stack/licenses/)逐项核对 | 换 Apache-2.0 模型重出该工位，旧输出不入交付 |
| 把 LTX-2.5 当零条件模型 | 只看“免费商用”标题，没读附条件条款 | 补记年营收门槛、“不得直接竞争”与 AI 披露 | 超过门槛或要零条件就换 Wan 2.2 5B |
| 24GB 显存 OOM | 图像与视频模型同时驻留 | 关掉闲置工作流，重启 ComfyUI | 降分辨率或换低比特量化版本，记 `peak_vram_mib` |
| 旁白声音像某位名人 | 用了未经授权的参考音频 | 立刻停用并删除该 take | 改用授权的 CustomVoice 说话人或自己录音 |
| 关键帧单张能出，批量就失败 | 忽略显存峰值与任务间隔 | 单任务排队，避免并发 | 用批处理脚本记每次耗时与峰值显存 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| A 档模型全集下载 | 约 120–160GB 磁盘（主用 + 对照；按实际模型卡为准） |
| B 档模型下载 | 约 35–40GB 磁盘（Qwen 7B + Wan 2.2 5B + 声音） |
| 《渡口的灯》模型许可费用 | 0 元（LTX-2.5 满足附条件条款可免费商用，已登记；其余 Apache-2.0 / MIT / OFL / 自制） |
| GPU 纯执行合计 | 1,744.2 秒 ≈ 29.1 分钟 |

## 参考来源与下一步

- Wan 2.2 官方仓库（Apache-2.0）：https://github.com/Wan-Video/Wan2.2
- Qwen-Image 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen3-TTS
- ACE-Step 官方仓库（MIT）：https://github.com/ace-step/ACE-Step
- LTX-Video 官方仓库：https://github.com/Lightricks/LTX-Video

下一步：[许可与合规](/studio/stack/licenses/) 逐条核对条款，或回[工位 04 关键帧](/studio/keyframes/)开始下载。