---
title: "许可与合规：模型、字体、音乐、音效四本台账怎么记"
summary: "本地 AI 出片的许可与合规操作页：按 2026-12-28 最新口径，先过“可免费商用”硬门槛（允许年营收、地域、署名、AI 标识等附条件，但必须逐项登记核对），再在范围内按画质/效果优先、同档看管线适配度与社区口碑；Apache-2.0 / MIT / BSD / CC0 作零条件降级，非商用/研究许可禁用。逐条写清 LTX-2.5、MiniMax H3、FLUX 3 Klein、Stable Audio 3、HunyuanVideo 1.5 等附条件条款与禁用清单；附《渡口的灯》逐项台账、license-ledger.csv 模板与发布前复核清单。"
lang: zh
slug: studio-stack-licenses
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "本地栈 · LICENSES"
updated: 2026-12-28
last_verified: '2026-12-28'
review_due: '2027-06-28'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "check"
task: {"产出":"一份填好的 license-ledger.csv：每个模型、工具、素材、声音都有许可名称、附条件、证据文件与风险等级","时间":"首次建台账 30 分钟；之后每加一项 2 分钟","花费":"0 元","难度":"中级：要会读 LICENSE 原文与模型卡","不适合":"想跳过这一步直接商用发布的人"}
related: [ai.studio-stack-models, ai.studio-deliver, ai.studio-downloads, ai.studio-stack-install]
---

## 先看结论：先过“可免费商用”门槛，再比画质与适配度

许可不是交付前补的一张表，而是**下载模型前就要过的第一关**。顺序固定：**可免费商用**（允许附条件，但必须逐项核对登记）→ 范围内按画质/效果优先 → 同档画质看具体管线适配度、社区口碑与限制更少。Apache-2.0 / MIT / BSD 模型全程保留为零条件降级；非商用/研究许可直接禁用；许可不明或条款冲突的模型暂缓入库。完整选型过程见[本地模型矩阵](/studio/stack/models/)与[15 条本地 AI 视频管线](/pipelines/)。

- **零条件桶（首选降级）**：Apache-2.0 / MIT / BSD / CC0——保留版权与许可声明即可，无营收、地域、署名门槛，如 Qwen-Image 2512、Qwen3-TTS、ACE-Step 1.5（MIT）、Wan 2.2、Kandinsky 6.0（MIT）。
- **附条件免费商用桶**：LTX-2.5（年营收 <US$10M、不直接竞争、AI 披露）、MiniMax H3（非美欧英韩、年营收 <US$20M、署名 “Powered by MiniMax H3”）、FLUX 3 Klein（年营收 <US$5M、内容审核、AI 披露）、Stable Audio 3（<US$1M、注册登记）、HunyuanVideo 1.5（排除欧盟/英国/韩国）等——逐项登记后可用，条件不满足时换同档零条件模型。
- **禁用（非商用 / 研究许可）**：FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS / ChatTTS、MusicGen；商用项目不用，已生成的替换重做。
- **工具单列**：FFmpeg、Blender、Inkscape、ComfyUI 是软件工具，按 GPL/LGPL 等遵守分发义务，不按“模型许可”管理，也不主张成片版权。
- **声音和字体另记一本账**：只用明确授权的合成音色或本人录音；字幕字体用开源 OFL 字体（本片 LXGW WenKai Medium，OFL 1.1），不用版权不明的商业字体。

<figure class="studio-figure" data-studio-figure="license-flow">
  <img src="/assets/studio/diagrams/license-flow.svg" alt="许可判定流程：先排除非商用与研究许可，再看能否免费商用，区分无附加条件与附条件，最后登记到 license-ledger.csv" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>图 1 · 许可判定：先排除非商用/研究许可，再区分零条件与附条件 <span class="media-credit">TVCN 原创图解 · CC BY-SA 4.0</span></figcaption>
</figure>

## 四类许可分级

| 分级 | 判定 | 典型许可 / 模型 | 商用口径 |
|---|---|---|---|
| ① 零条件免费商用 | Apache-2.0 / MIT / BSD / CC0，无营收、地域、署名门槛 | Qwen-Image 2512 / Edit 2511 / Layered、Qwen3-TTS、ACE-Step 1.5（MIT）、Wan 2.2 5B / S2V-14B、Kandinsky 6.0（MIT）、Z-Image、faster-whisper、numpy/scipy 自制 | 保留版权与许可声明即可；适合作任何市场的零降级 |
| ② 附条件·营收门槛 | 免费但带年营收或竞争限制 | LTX-2.5（<US$10M，不得直接竞争，全球无地域排除）、FLUX 3 Klein（<US$5M，内容审核）、Stable Audio 3（<US$1M，注册登记） | 登记主体营收判断依据、条件、许可链接、核验日期；超限则换零条件或付费授权 |
| ③ 附条件·地域 / 署名 | 排除部分地域，或要求显著署名、AI 披露 | MiniMax H3 / H3-Image（非美欧英韩、<US$20M、署名 “Powered by MiniMax H3”）、HunyuanVideo 1.5 / HunyuanImage 3.0（非欧盟/英/韩）、MiniMax Music 3（<US$20M、署名）、IndexTTS2（需商用登记/授权） | 逐条核对发布市场、主体营收与署名位置；任一不满足即改用零地域排除路线 |
| ④ 非商用 / 研究许可 | 只能学习、研究或非商用 | FLUX.1 dev、FLUX.2 klein 9B、Qwen-Image 2.1、F5-TTS、ChatTTS、MusicGen | 商用项目直接不用；已生成的替换重做 |

**容易混淆的三点**：FLUX.2 klein 4B 与 9B 不是一个许可（4B 是 Apache-2.0，9B 是 FLUX NCL 非商用）；FLUX 3 Klein 是附条件商用模型，不要与上面两个禁用项混为一谈；MiniMax H3 是“附条件免费商用”，不是“本地跑就能任意公开”——面向美国、欧盟、英国、韩国发布或年营收超过 US$20M 时，改用 LTX-2.5、Wan 2.2 S2V-14B 或 Kandinsky 6.0。全部登记与门禁以 `generator/v5/data/local-model-license-registry.json` 为唯一真源。

## 《渡口的灯》逐项许可台账（已写入 `license-ledger.csv`）

| 资产角色 | 资产 / 模型 | 版本 / 文件 | 许可 | 商用口径 |
|---|---|---|---|---|
| 成片·视觉生成 | LTX-2.5 i2v | `ltx25-i2v-1280x704-5s.json` · 1280×704 / 24fps / 121 帧 / 5s | LTX 开放模型许可（附条件免费商用） | 主体合并年营收 <US$10M、不得直接竞争、按要求 AI 披露；全球无地域排除；本片已登记 |
| 关键帧与板 | Qwen-Image 2512 | `qwen-image-2512-t2i-1280x720.json` | Apache-2.0 | 零条件免费商用，保留许可声明；输出为 AI 生成 |
| 旁白 | Qwen3-TTS 0.6B CustomVoice | speaker Uncle_Fu · CPU | Apache-2.0 | 零条件免费商用；合成音，不是真人配音；未克隆真人声线 |
| 配乐 | ACE-Step 1.5 turbo | `bgm.wav`（take1） · 50s · D minor 66bpm | MIT | 零条件免费商用；prompt 指定 instrumental / no vocals |
| 环境声 + 10 音效 | 自制程序化音频 | `amb_weather.wav` + `sfx_*.wav` × 10 | 项目原创 | 可商用；numpy/scipy 合成，无第三方采样 |
| 回听 ASR | faster-whisper small | CPU int8 | MIT | 仅听写自检，不进入成片 |
| 片头 / 字幕字体 | LXGW WenKai Medium | v1.530 | SIL OFL 1.1 | 免费商用、可嵌入/渲染；再分发字体文件保留 OFL 文本 |
| 文本（故事/剧本/分镜） | 《渡口的灯》原创 | `00_brief/… 03_storyboard/…` | 项目原创 | 人物场景虚构，未用第三方小说/剧本 |
| 工具 | ComfyUI / FFmpeg / Node.js | 0.50.0 / 9.0.1 / v26.8.1 | GPL-3.0 / LGPL-GPL / MIT | 工具许可不主张成片版权；分发工具本体须遵守各自许可 |
| 对照与备选（未入片） | MiniMax H3 / Wan 2.2 | 本片未使用、未进成片 | H3 为附条件社区许可；Wan 2.2 为 Apache-2.0 | 本片无对白、面向全球发布，不启用 H3 免费条款；Wan 2.2 为零条件兜底 |

## 可复制模板：`license-ledger.csv`

```csv
asset_role,asset_or_model,version_or_file,license,commercial_use,limits_or_notes,evidence
成片·视觉生成,LTX-2.5 i2v,ltx25-i2v-1280x704-5s.json,LTX 开放模型许可（附条件免费商用）,实体合并年营收 <US$10M 可免费商用,不得直接竞争；按要求 AI 披露；全球无地域排除；已登记,workflows/ltx25-i2v-1280x704-5s.json
关键帧/角色与场景板,Qwen-Image 2512,qwen-image-2512-t2i-1280x720.json,Apache-2.0,免费商用,零条件；保留许可与版权声明；输出为 AI 生成,workflows/qwen-image-2512-t2i-1280x720.json
旁白 TTS,Qwen3-TTS 0.6B CustomVoice,Qwen3-TTS-12Hz-0.6B-CustomVoice · Uncle_Fu · CPU,Apache-2.0,免费商用,零条件；合成音；未克隆真人声线,10_logs/tts-log.json
配乐 BGM,ACE-Step 1.5 turbo,bgm.wav · take1 · 50s,MIT,免费商用,零条件；instrumental no vocals,10_logs/bgm-log.json
环境声与音效,自制程序化音频,amb_weather.wav + sfx_*.wav × 10,项目原创,可商用,numpy/scipy 合成，无第三方采样,10_logs/make_audio_assets.py
回听 ASR,faster-whisper small,CPU int8,MIT,免费商用,仅听写自检，不入成片,10_logs/asr-result.json
字幕字体,LXGW WenKai Medium,v1.530,SIL OFL 1.1,免费商用、可嵌入,再分发保留 OFL 文本,10_logs/fonts/LXGWWenKai-Medium.ttf
```

## 发布前复核清单（按顺序做）

1. **列出成片实际用到的每一个模型/素材/工具**：只列进了成片和交付包的；对照模型与工具各单独一栏写清“未入片”或“工具”。
2. **打开上游许可原文**：不只看模型卡摘要；记录许可名、链接、读取日期、版本/文件名，并确认没有“研究/非商用/仅限评估”字样。
3. **逐项核对附条件**：LTX-2.5 写“实体合并年营收判断依据 + 不得直接竞争 + AI 披露”；H3 写“发布市场不在美欧英韩 + 营收 <US$20M + 片尾与说明标注 Powered by MiniMax H3”；FLUX 3 Klein 写“营收 <US$5M + 人工/内容审核”；任何一条不满足就换零条件或同档合适模型。
4. **核对字体、音色与肖像**：字幕/标题字体是 OFL 或已授权；TTS 用明确授权的说话人或自己的声音，克隆须有被克隆人书面同意；人物肖像与品牌素材有授权。
5. **保存证据**：`license-ledger.csv` 的 `evidence` 列写文件路径或 URL；原始许可文本放进 `10_logs/licenses/`。
6. **成片元数据与披露**：按发布平台要求标注 AI 生成；附条件模型的署名按要求放到片尾与说明；版权与许可声明保留在交付文档里。

## 常见失败与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
|---|---|---|---|
| 成片用了非商用权重被下架 | 下载时没读模型卡 | 打开许可原文确认是否 NC/研究许可 | 换 Apache-2.0/MIT 模型重出该工位，旧输出删除不入包 |
| 以为 LTX-2.5 是零条件许可 | 只记住“<US$10M 免费商用” | 补读“不得直接竞争”和 AI 披露条款 | 台账补齐；要求零条件、不满足条款或超营收门槛时改 Wan 2.2 5B |
| 面向美欧英韩发布却用了 H3 | 把“本地能跑”当“全球可发” | 从该市场版成片撤下 H3 输出，改用 LTX-2.5 / Wan 2.2 S2V / Kandinsky 6.0 | 台账写明发布市场与替代路线 |
| 超过营收门槛仍用附条件模型 | 没核对主体与关联方合并营收 | 按许可口径重算营收并留证据 | 换零条件模型，或购买正式商用授权 |
| 字幕字体侵权 | 用了系统商业字体或网上下的字体 | 换 LXGW WenKai / 思源黑体（OFL） | 重新烧录字幕并重跑 QC |
| 音效来自不明“免费包” | 来源页没写 CC0/CC-BY | 找原始许可页留证 | 找不到就删掉，用 numpy/scipy 自制替代 |

## 成本与耗时

| 项 | 参考值 |
|---|---|
| 首次建台账 | 约 30 分钟 |
| 每新增一项模型/素材 | 约 2 分钟 |
| 本片许可费用 | 0 元（LTX-2.5 条件内；其余 Apache-2.0 / MIT / OFL / 自制） |
| 违规代价 | 下架重做 + 失去商用授权，远高于登记时间 |

## 参考来源与下一步

- Apache License 2.0：https://www.apache.org/licenses/LICENSE-2.0
- SIL Open Font License 1.1：https://openfontlicense.org/
- LTX 模型许可：https://ltx.io/model/license
- MiniMax H3 官方发布与许可说明：https://www.minimaxi.com/news/minimax-h3-open-source
- Wan 2.2 官方仓库（Apache-2.0）：https://github.com/Wan-Video/Wan2.2
- Qwen-Image 官方仓库（Apache-2.0）：https://github.com/QwenLM/Qwen-Image
- ACE-Step 官方仓库（MIT）：https://github.com/ace-step/ACE-Step
- LXGW WenKai 官方仓库（OFL 1.1）：https://github.com/lxgw/LxgwWenKai

下一步：把台账带进[工位 09 交付与归档](/studio/deliver/)，或回看[本地模型矩阵](/studio/stack/models/)与[15 条管线选型](/pipelines/)。