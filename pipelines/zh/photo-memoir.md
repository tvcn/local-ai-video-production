---
title: "照片叙事 / 纪念相册：本地 AI 视频管线（P11）"
summary: "原图优先、绝不重画人脸：用原照片、SeedVR2 轻度修复、2.5D 相册运镜、克制旁白与授权音乐做成 2–6 分钟婚礼/家庭/成长纪念片。"
lang: zh
slug: pipeline-photo-memoir
section: pipelines
type: pipeline
pipeline_id: P11
pipeline_order: 11
pipeline_slug: photo-memoir
pipeline_group: narrative
pipeline_status: evidence
premium_stack: "原照片 + SeedVR2 轻度修复 + SeedVR2 放大 + BiRefNet 抠图 + FFmpeg 2.5D 运镜 + Qwen3-TTS 0.6B 轻旁白 + ACE-Step 1.5 定制配乐。"
zero_stack: "FFmpeg 2.5D 运镜 + SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5；Wan 2.2 5B 仅做窗帘/树叶/光尘等背景微动。"
budget_stack: "B 档：SeedVR2 + SeedVR2 CPU/轻量 + FFmpeg；C 档：手机/电脑照片幻灯 + 2D 平移动效 + 授权音乐，零生成。"
license_note: "SeedVR2（Apache-2.0）、SeedVR2（BSD-3）、BiRefNet（MIT）、ACE-Step 1.5（MIT）可商用；音乐要原创或授权；DeepSeek/Qwen3-TTS 只用已授权音色或本人声音；LTX 若用于背景需 <US$10M 与 AI 披露。"
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "管线 P11 · 照片叙事 / 纪念相册"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-documentary-archive","ai.pipeline-motion-graphics-loop"]
---
## 先看结论：照片叙事 / 纪念相册怎么从立项走到交付

家庭纪念片的第一底线是“像本人”，第二底线是“家人看了不掉泪也不尴尬”。照片本身已经是主角，任何生成人脸都会把真实感变成恐怖谷。最稳的本地路线是 FFmpeg/Ken Burns 2.5D 运镜与轻度修复，Wan/LTX 只做背景和非人物环境动效。

- **A 档主选（满足条件）**：原照片 + SeedVR2 轻度修复 + SeedVR2 放大 + BiRefNet 抠图 + FFmpeg 2.5D 运镜 + Qwen3-TTS 0.6B 轻旁白 + ACE-Step 1.5 定制配乐。
- **零条件降级**：FFmpeg 2.5D 运镜 + SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5；Wan 2.2 5B 仅做窗帘/树叶/光尘等背景微动。
- **B / C 档路线**：B 档：SeedVR2 + SeedVR2 CPU/轻量 + FFmpeg；C 档：手机/电脑照片幻灯 + 2D 平移动效 + 授权音乐，零生成。
- **许可与市场提醒**：SeedVR2（Apache-2.0）、SeedVR2（BSD-3）、BiRefNet（MIT）、ACE-Step 1.5（MIT）可商用；音乐要原创或授权；DeepSeek/Qwen3-TTS 只用已授权音色或本人声音；LTX 若用于背景需 <US$10M 与 AI 披露。

**适合**：婚礼回放、家庭周年、成长记录、毕业/退休纪念、逝者追思短片。**不适合**：把模糊旧照“AI 换脸修复”成陌生人；用朋友照片制作未授权纪念片；公众人物或客户隐私照片。**前提**：先确认每张照片涉及人物的授权与隐私，儿童照片尤其谨慎；原图永不覆盖。

## 开工顺序：5 步走到第一条可审片

1. 先确认人物关系与时间线，列照片授权/隐私检查：照片里是谁、是否同意使用、儿童与已故者如何处理。
2. 选 10–20 张关键照片，按“起点→3–5 个人生节点→现在回望→致未来”排顺序，每张写清为什么在这里。
3. 写克制旁白或只打字幕；人名/日期/地点逐字核对；音乐先定授权，或明确由 ACE-Step 1.5 原创。
4. 原图只读备份；SeedVR2 轻度修复、SeedVR2 放大、BiRefNet 抠图做拼版；照片只用 2.5D 平移/缩放，不生成人脸。
5. 每张照片停留 2.5–5 秒，重点照片更久；统一 1080p/4K 与响度，交付原图、修复版、成片三套并让家人复核。

## 10 个工位逐站选型（候选 → 主选 → 备选 → 理由与验收）

> 读法：主选前提默认是发布主体年营收与分发市场满足该模型的附条件许可；不满足就直接走备选/降级，不要先出片再补授权。每个工位结束后，用最后一列写清“什么算过关”再进入下一站。

| 工位 | 候选短名单 | 本管线主选 | 备选 / 降级 | 理由与验收 |
| --- | --- | --- | --- | --- |
| 00 立项 | 手工模板；Qwen3；照片/音乐/肖像授权表；许可表 | 手工：人物关系/时间线 + 照片授权/隐私检查 | Qwen3 8B 查漏 | 先确认照片中每人的授权/是否已故/是否公开；婚礼/家庭/儿童照片尤其注意隐私；音乐先定授权 |
| 01 故事 | 人工时间线/情感线；Qwen3 14B/8B；Qwen2.5 | 人工：起点→3–5 个人生节点→现在回望→致未来/某人 | Qwen3 14B 备选文案 | 少即是多：选 10–20 张关键照片，不堆图；每张照片有“为什么在这里” |
| 02 剧本 | 旁白/字幕文案；Qwen3；Qwen3-TTS 试读 | 人工旁白/字幕稿 + TTS 试读 | Qwen3 8B 润色；CosyVoice 3 英文 | 私人叙事克制，不要假煽情；人名/日期/地点逐字核对；可只配字幕无旁白 |
| 03 分镜 | 时间线照片节点表；Qwen3；Qwen2.5 | 手工照片节点表：照片选择、顺序、景别（全图/局部）、动效类型 | Qwen3 8B 补文案 | 照片顺序=时间/情绪线；先做“全图—细节—合影”节奏；给音乐段落留白 |
| 04 关键帧 | 原照片；SeedVR2；SeedVR2；BiRefNet；Qwen-Image 2512（仅背景/氛围示意） | **原图优先**：SeedVR2 轻度修复 + SeedVR2 放大 + BiRefNet 抠图做相册拼版 | Qwen-Image 2512 生成纸张/桌面/虚化背景（不生成人物） | **真人相似度第一：绝不重画人脸**；只做去噪/修复/轻度上色（若客户同意并标注）、放大、抠图；保留原图与修复版对照 |
| 05 声音 | Qwen3-TTS 0.6B；VoxCPM2；CosyVoice 3；ACE-Step 1.5/XL；Stable Audio 3（<$1M）；MOSS-SoundEffect；faster-whisper | Qwen3-TTS 0.6B（本人授权音色更佳）；ACE-Step 1.5 定制配乐；MOSS 环境声 | VoxCPM2；CosyVoice 3 英文；Stable Audio 3（<$1M 且注册）；授权歌曲 | 音乐服务情绪但不盖照片叙事；旁白轻；老照片翻页/风声音效克制；音乐授权先于剪辑 |
| 06 镜头生成 | FFmpeg 2.5D 视差/Ken Burns；Wan 2.2 5B（极轻动效）；LTX-2.5（背景氛围）；Kandinsky 6.0（不首选） | **FFmpeg 2.5D 相册运镜为主**（100% 保真）；Wan 2.2 5B 只做背景/极轻环境动效 | LTX-2.5（A 背景空镜）；不使用人脸生成/换脸 | 家庭纪念片第一底线是“像本人”；Wan/LTX 只用于背景或非人物物件（窗帘/树叶/光尘），人像用真实像素 |
| 07 剪辑 | FFmpeg；Kdenlive/Shotcut；Blender（相册 3D 翻页可选） | FFmpeg/Kdenlive 相册时间线 + 音乐卡点 | Blender 相册 3D 翻页 | 每张照片停留 2.5–5 秒，重点照片更久；不频繁缩放；文字/日期简洁 |
| 08 导出 | faster-whisper；FFmpeg loudnorm；Inkscape 标题/日期；OFL 字体 | FFmpeg 字幕/日期 + 响度；1080p/4K 可选 | SeedVR2 单张修复；多版本 | 照片不拉伸不变形；人物名字/结婚日期等零错；老照片标修复说明；音乐授权入账 |
| 09 交付 | 归档脚本；原图/修复版/成片三套；许可台账；decision-log | 六件套 + 原图只读备份 + 修复版 + 照片授权表 + 工程文件 | 印刷版/竖屏分享版 | 原图永不覆盖；修复只生成新文件；交付前家人复核人名/顺序；删除/隐私撤回可执行 |

## 真实样例：怎样判断这条管线做对了

比如一条 4 分钟的 30 年家庭相册：从 1988 年一张黑白合影开始，经过毕业、婚礼、孩子出生、搬家 4 个节点，最后回到现在的全家福；选 18 张照片，每张平均 4 秒；老照片只做去噪、去划痕与 2 倍放大；旁白 9 句由女儿本人录音；ACE-Step 1.5 生成 1 条钢琴配乐并做淡入淡出；交付原图 18 张、修复版 6 张与成片 MP4。

## 常见失败、错误与修复

| 症状 | 原因 | 先改什么 | 再改什么 |
| --- | --- | --- | --- |
| 亲人说“这不是我/不像妈妈” | 用生成模型重画人脸或过度美颜 | 撤回生成版，回到原图 + 轻度修复 | 只用 2.5D 运镜，保留原图像素 |
| 照片被拉伸变形或顺序讲不通 | 统一套 16:9 裁切，没有按时间线审片 | 按原比例做背景留白或拼版 | 家人逐页核对顺序、人名和日期 |
| 音乐煽情过度或版权不明 | 直接用了来路不明的“催泪神曲” | 换 ACE-Step 1.5 原创或已授权音乐 | 音乐降 3–6 dB，让照片自己说话 |

## 验收清单

- [ ] 原图只读备份，修复版另存，原图未被覆盖
- [ ] 所有人像均保真，无 AI 重画/换脸
- [ ] 人名、日期、地点、顺序经家人复核
- [ ] 每张照片比例不变形，修复有前后对照
- [ ] 音乐与声音授权明确，旁白无假煽情
- [ ] 交付原图、修复版、成片与照片授权表

## 参考来源与下一步

- SeedVR2 项目页：https://github.com/ByteDance-Seed/SeedVR
- SeedVR2 官方仓库：https://github.com/xinntao/SeedVR2
- ACE-Step 官方仓库：https://github.com/ace-step/ACE-Step
- Qwen3-TTS 官方仓库：https://github.com/QwenLM/Qwen3-TTS
- 模型许可总表：[本地模型与许可见证](/models/) · 管线总入口：[23 条管线与选型器](/pipelines/)

> 状态说明：本页已附本地实跑记录与可公开样片/分支（H3 主片按地域条款隔离的管线以公开分支与说明为准；主样片默认 16.8 秒标准证据剪辑，另见同首帧 5 秒 A/B 与图像模型分镜对照，P8 另有原创歌曲）；页面不把证据样片写成完整成片或实拍，完整成片与待补边界见本页与成片库标注。
