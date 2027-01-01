# TVCN 本地 AI 视频管线库（P0–P14）

15 条本地 AI 视频管线，按片型从立项（00）走到交付归档（09）；每条管线含 10 个工位的候选短名单、本管线主选、零条件降级、取舍理由与验收门槛。

许可第一门槛：**可免费商用**（允许年营收、地域、署名、AI 标识等附条件，但必须逐项登记并满足）；范围内按画质与效果优先；同档按管线适配度与社区口碑取舍；非商用/研究许可禁用，许可不明暂缓。

| 管线 | 片型 | 本地实跑状态 | 中文页 | English |
| --- | --- | --- | --- | --- |
| P0 | 叙事短片 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/narrative-short/) | [Read](/en/pipelines/narrative-short/) |
| P1 | 风景 / 氛围 / 旅拍 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/scenery-atmosphere/) | [Read](/en/pipelines/scenery-atmosphere/) |
| P2 | 企业 / 品牌 / 机构形象 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/brand-corporate/) | [Read](/en/pipelines/brand-corporate/) |
| P3 | 产品展示 / 电商广告 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/product-ecommerce/) | [Read](/en/pipelines/product-ecommerce/) |
| P4 | 口播 / 数字人 / UGC 带货 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/talking-head-ugc/) | [Read](/en/pipelines/talking-head-ugc/) |
| P5 | 竖屏微短剧 / 连载 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/vertical-drama/) | [Read](/en/pipelines/vertical-drama/) |
| P6 | 儿童 / 亲子 / 绘本故事 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/kids-storybook/) | [Read](/en/pipelines/kids-storybook/) |
| P7 | 动画短片 / 动态漫画 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/animation-comic/) | [Read](/en/pipelines/animation-comic/) |
| P8 | MV / 音乐视觉 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/music-video/) | [Read](/en/pipelines/music-video/) |
| P9 | 知识讲解 / 教程 / 科普 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/explainer-tutorial/) | [Read](/en/pipelines/explainer-tutorial/) |
| P10 | 人文纪录 / 历史档案 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/documentary-archive/) | [Read](/en/pipelines/documentary-archive/) |
| P11 | 照片叙事 / 纪念相册 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/photo-memoir/) | [Read](/en/pipelines/photo-memoir/) |
| P12 | 动态图形 / 抽象概念 / LOOP | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照（主路为 FFmpeg + SVG，样片为 Qwen 锚点 + 双旗舰镜头证据） | [阅读](/pipelines/motion-graphics-loop/) | [Read](/en/pipelines/motion-graphics-loop/) |
| P13 | 游戏 / App / 科技概念预告 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/game-tech-trailer/) | [Read](/en/pipelines/game-tech-trailer/) |
| P14 | 公益 / 安全 / 政策宣传 | 已实跑 · 主片 + 5 分支 + 双旗舰 A/B + 3 张图像对照 | [阅读](/pipelines/public-service/) | [Read](/en/pipelines/public-service/) |

在线入口：https://ai.tvcn.org/pipelines/ （中文） / https://ai.tvcn.org/en/pipelines/ （English）
模型对照中心：https://ai.tvcn.org/pipelines/compare/ · 模型全景：https://ai.tvcn.org/models/

配套通用教材：Studio《渡口的灯》10 工位（`studio/zh/`、`studio/en/`）；选型与硬件档位见 `studio/zh/choose.md`；许可登记见主站 `generator/v5/data/local-model-license-registry.json`。

## 本地实跑资产（2026-12-28）

- `pipelines/assets/P{id}-{slug}/`（不随内容仓提交，约 665 MB / 181 文件）：15 条管线共 106 个 MP4（75 个分支成片 + 30 个 5 秒同首帧 A/B 锚点片段 `compare/ltx.mp4`、`compare/wan-5b.mp4` + P0 的 1 个 16.8 秒中文标准证据剪辑 `evidence-16s.mp4`；2027-01-01 起全部公开文件不含 H3 镜头）、15 张 Qwen-Image 2512 锚点、15 张海报、45 张真实图像对照样图（Qwen-Image 2512 / Z-Image Turbo / MOSS-Image）。P0 主片沿用 Studio 50 秒《渡口的灯》完整基线，其余 14 条主片为 16.8 秒标准证据剪辑。样片通过 [AI 做视频站](https://ai.tvcn.org/pipelines/) 与 [GitHub Release](https://github.com/tvcn/ai-video/releases/tag/ai-pipelines-2026-12-28) 提供。
- 每条管线的 5 个分支文件：`main.mp4`、`main-en.mp4`、`branch-alt.mp4`、`branch-vertical.mp4`、`branch-zero.mp4`；其中 P0 另存 `evidence-16s.mp4`（同管线 16.8 秒中文标准证据剪辑，不单独在页面重复展示）。
- 实跑模型：视频 LTX-2.5 与零条件 Wan 2.2 5B（同锚点、同 brief A/B；2027-01-01 重跑替换原 MiniMax H3 对照与镜头）；图像 Qwen-Image 2512（锚点）、Z-Image Turbo 与 MOSS-Image（分镜对照，已实跑）；文本/旁白 Qwen3-TTS 0.6B（中文/英文，各 14 条，P8 MV 无旁白）；音乐 ACE-Step 1.5 XL（15 条配乐 + P8 34 秒原创歌曲）；合成 FFmpeg + ASS 字幕。
- 诚实边界：MiniMax H3-Image、FLUX 3 Klein、Z-Image Base 本机缺权重，标 `weight_missing`、不出假图；Qwen3-ForcedAligner 0.6B 已装并实测，旁白/对白可用、48 秒演唱人声退化，P8 歌词字幕仅做 5 个段落块、不冒充逐句同步；P8 完整成片为 48 秒（8 条 LTX-2.5 镜头，F4/F6 于 2027-01-01 重跑），旧 H3 成片已归档；P12 生产主路为程序化 FFmpeg + SVG，公开 16.8 秒样片如实标为 LTX-2.5 / Wan 2.2 5B 风格对照。
- 逐条验收结果见 `docs/本地AI视频管线实跑验收报告-2026-12-28.md`。