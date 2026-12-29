---
related: [ai.start-route, ai.models, ai.tools]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "交付与导出：平台规格、压缩参数与文件命名"
summary: "成片做完只是半步，交付还要过平台规格、编码、字幕、命名和版权五道关。本页给 2026-12-18 核对的平台规格、本地 FFmpeg 实跑参数、双语 VTT 交付流程和 6 支完整成片案例。"
lang: zh
slug: "export"
section: "deliver"
formats: [narrative-short, brand-corporate, product-ecommerce, talking-head-ugc, vertical-drama, kids-storybook, animation-comic, music-video, explainer-tutorial, documentary-archive, photo-memoir, motion-graphics-loop, game-tech-trailer, public-service]
stages: [finish, delivery]
type: "ai"
level: "advanced"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/deliver/export/"
legacy_path: "/deliver/export/"
translation_key: "ai.deliver-export"
hero_eyebrow: "交付 / 导出与验收"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"产出":"可上传的 MP4 + 平台规格核对表 + 中/英 VTT + 许可与素材归档清单。","时间":"20–40 分钟（转码 + 抽检）","花费":"本地 ¥0；云端转码约 ¥0–30。","难度":"进阶","不适合":"还没定片长和平台就反复换导出参数；先在剪辑里锁定 1 个主版本。"}
meta: ["交付页","TVCN AI Desk","编辑 2026-12-29"]
---
## 先说结论：交付失败 \(90\%\) 来自三类小事

成片在本地播放正常，传到平台却糊、没声音、字幕不同步或被判重复？根源通常只有三类：码率/编码不对、音频与字幕没单独核对、文件名和许可记录缺失。先把这三件事做成固定模板，再谈创意。

本页和 [23 条管线](https://ai.tvcn.org/pipelines/) 的“交付归档”工位配套使用：管线页说每个片型要交什么，本页给通用规格、命令和核对清单。

## 平台规格速查（2026-12-18 核对）

| 平台/场景 | 画面 | 时长 | 画面码率 | 音频 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 横屏主片（站内/哔哩哔哩） | 1920×1080 · 16:9 | 30–90 秒 | 8–12 Mbps | AAC 192k 48kHz | 用 24fps 或 30fps 固定值，不混帧率 |
| 竖屏短剧（抖音/快手/视频号） | 1080×1920 · 9:16 | 30–60 秒 | 6–10 Mbps | AAC 192k 48kHz | 字幕放画面底部上方 12%–18%，避开按钮 |
| 短视频横屏（小红书/视频号） | 1920×1080 或 1080×1260 | 30–60 秒 | 6–10 Mbps | AAC 192k 48kHz | 同一片子横竖版分开导出，别裁安全区 |
| 品牌方投放大屏 | 1920×1080 | 30–60 秒 | 12–16 Mbps | AAC 192k 48kHz | 交付前按客户屏确认 sRGB 与黑场 |
| 网页演示/GitHub 预览 | 1280×720 或 1080×1920 | ≤60 秒 | 4–6 Mbps | AAC 128k 48kHz | 必须 `+faststart`，首屏秒开 |

平台规则会调整，上表只做核对基线；正式投放前在官方帮助页复核分辨率、画幅与广告标识。

## 编码与封装：本地实测通过的固定参数

本机 6 支完整成片（P3 中英版、P8 MV、P5 两集、P0 第二结局）全部用同一组参数导出，规格可用 `ffprobe` 复核：

```bash
ffmpeg -i in.mp4 -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,fps=24,format=yuv420p" \
  -c:v libx264 -preset fast -crf 19 -c:a aac -b:a 192k -ar 48000 \
  -movflags +faststart -metadata title="片名" out.mp4
```

- 视频：H.264（libx264）、CRF 19、yuv420p、24fps；不要用 CRF 28 追求小文件，AI 生成画面暗部噪点会被压成色块。
- 音频：AAC 192k、48kHz 立体声；多轨混音后用 `loudnorm=I=-16:TP=-1.5:LRA=11` 拉平响度。
- 字幕：VTT 与 ASS 都保留；MP4 内烧录中英字幕便于平台播放，同时外挂 `.zh.vtt` 和 `.en.vtt` 用于网页 `<track>` 与二次编辑。
- 命名：`项目-版本-语言-日期`（如 `P3-ferry-cold-brew-en.mp4`），同名配 `.jpg` 封面与 `.zh.vtt` / `.en.vtt`。

## 双语字幕与旁白：交付前必须量一次语音跨度

TTS 的 WAV 时长不等于语音起点。先用 Qwen3-ForcedAligner 0.6B 量出语音起止，再设字幕时间：

| 加工程序 | 产物 | 核对方法 |
| --- | --- | --- |
| 生成中文/英文 TTS WAV | 分句 wav | `ffprobe` 看采样率与总时长 |
| ForcedAligner 量语音跨度 | vo-timing.json | 本机 10 条旁白/对白实测：0.16 秒起音，末字约在时长前 0.3 秒收 |
| 写 ASS 字幕并烧录 | 内嵌字幕 MP4 | 抽 3 帧：首句、中段、末句无遮挡 |
| 导出 VTT | `.zh.vtt` / `.en.vtt` | 浏览器播放器加载后逐句点击验证 |
| 响度统一 | AAC 192k 音轨 | `ffmpeg -af loudnorm` 后重新听首尾淡入淡出 |

**重要边界**：ForcedAligner 对说话人声有效，对本机 P8 48 秒演唱歌曲实测退化（全 0 或单字跨 11 秒），所以该片改用 5 段歌词块字幕并明确标注非逐句同步；交付时不要把段落字幕写成逐句对齐。

## 交付包要包含什么

- [ ] 主片 MP4（按平台选横屏或竖屏主版本）与封面 JPG（1920×1080 或 1080×1920）。
- [ ] 中/英 VTT 字幕各一份；若只有中文旁白，英文 VTT 标为译文，不伪称英配。
- [ ] 平台规格核对表：分辨率、帧率、码率、时长、文件大小。
- [ ] 生成与素材台账：模型名、版本、seed、采样参数、prompt、生成日期；外部素材另附来源与许可。
- [ ] 模型许可表：Apache-2.0 / MIT 标无条件；LTX-2.5、MiniMax H3 等附条件模型逐项记录主体营收、地域、署名与披露。
- [ ] 一句话内容简介与 AI 生成披露文字。

## 实例：6 支成片如何过同一套 QC

[完整成片页](https://ai.tvcn.org/films/) 的 6 支本地成片全部按同一套参数交付：P3 中英双版各 38 秒（1920×1080）、P8《末班电车》48 秒（1920×1080，5 段歌词块字幕）、P5《回声邮局》第 1–2 集各 36 秒（1080×1920）、P0《渡口的灯》第二结局 64 秒（1920×1080，原 50 秒 + 14 秒新增）。每条都附 poster、zh/en VTT、模型清单和许可披露，可直接点开对照。

## 操作步骤：从工程到交付包

1. 锁定片长、画幅与主语言版本，暂停改剪辑；导出前确认没有 `<missing>` 素材或空轨。
2. 按上面的 FFmpeg 参数生成主片 MP4，再跑一遍 `ffprobe` 记录分辨率、帧率、时长与码率。
3. 生成封面：从成片抽一帧或单独导出，压缩到 200KB 以内，保持与视频同画幅比例。
4. 导出 zh/en 两份 VTT（没有英文音轨时标注 translation），逐句在浏览器播放器验证切换。
5. 把源镜头、音频、字幕、生成台账与许可表按项目文件夹归档；压缩前核对总大小与缺失文件。
6. 按上线平台再做一次“上传后回看”：检查缩略图、首帧、自动播放静音和字幕默认轨。
7. 保留一份未加片头卡的干净版，方便后续换平台或改字幕。

## 常见失败与排障

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 网页里要等整段下载才播放 | 没加 `-movflags +faststart` | 重新封装并检查 moov 在文件头 |
| 上传后画面糊、暗部成块 | 码率过低或 CRF 太高 | CRF 19 起步，按平台码率下限复核 |
| 旁白和字幕差半拍 | 直接拿 TTS 文件总时长排字幕 | 用 ForcedAligner 量语音跨度，留 0.15–0.3 秒余量 |
| 竖屏字幕被平台按钮挡住 | 底部安全区没留 | 字幕基线上移，抽真机截图核对 |
| 发布后收到重复/版权提示 | 只记录“AI 生成”，没留模型许可与外部素材来源 | 补齐许可表、生成日志与来源链接再申诉 |

## 时间与成本

| 环节 | 本地耗时 | 现金成本 |
| --- | --- | --- |
| 转码 + 封面 + VTT | 10–20 分钟 | ¥0 |
| 抽检与上传回看 | 10–20 分钟 | ¥0 |
| 云端转码/压制（可选） | 5–15 分钟 | 约 ¥0–30 |

## 参考来源

- [FFmpeg 官方文档：H.264 与 AAC 编码参数](https://ffmpeg.org/ffmpeg-codecs.html)
- [FFmpeg 官方文档：movflags faststart](https://ffmpeg.org/ffmpeg-formats.html)
- [WebVTT 规范（W3C）](https://www.w3.org/TR/webvtt1/)
- [Qwen3-ForcedAligner 官方仓库](https://github.com/QwenLM/Qwen3-ASR)

规格与平台政策沿用 2026-12-18 的核对基线，投放前请复核平台官方帮助页；生成与对齐数据来自 2026-12-29 本机实跑记录。