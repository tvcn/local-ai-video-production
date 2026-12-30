---
title: "Audio models & scoped comparison: 3 vocal models (ACE-Step / MiniMax Music 3 / ACE Music V1 Flash) + 4 instrumental models (incl. Stable Audio 3 Medium)"
summary: "Local runs per 2026-12-30 scope: V01–V08 vocal 3 models on shared lyrics (72 candidates) and B01–B10 instrumental 4 models with Stable Audio 3 Medium (120 candidates); model cards, licences/credits, dual-scope listening, 8-dim automated scoring, selection matrices and free-pack boundary."
lang: en
slug: "models-audio"
section: "models"
formats: [instrumental-score, music-video, audiobook-audio-drama, explainer-tutorial, podcast-interview]
stages: [sound, editing, finish, delivery]
type: "ai"
level: "advanced"
deep_minutes: 22
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/models/audio/"
legacy_path: "/en/models/audio/"
translation_key: "ai.models-audio"
hero_eyebrow: "Models / Audio models & scoped comparison"
updated: 2026-12-30
review_due: '2027-06-30'
source_kind: sourced
last_verified: '2026-12-30'
task: {"Output":"Dual-scope comparison (3 vocal + 4 instrumental models) + 5 shortlisted demos per model + selection matrices + free-pack boundary"}
meta: ["Audio models & scoped comparison", "TVCN AI Desk", "Edited 2026-12-30"]
---

> **Honesty boundary**: local runs plus **AI multi-dimensional automated checks and rule-based scoring**, not a human listening panel. Previews are 320 kbps MP3 from uniformly mastered WAVs; raw vs master peak/clipping differences are preserved in the data. Scope as of 2026-12-30: **vocal songs use ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash on the same original lyrics with 3 seeds each (V01–V08, 72 candidates); instrumental music uses ①/②/③ + ④ Stable Audio 3 Medium with 3 seeds each (B01–B10, 120 candidates)**; the 4th-model checkpoint is fixed to `stable_audio_3_medium.safetensors`, not Medium Base. The two scopes are ranked separately and never mixed.

## One-page verdict: which model for which job

- **Vocal songs (P8 etc.)**: ①/②/③ only; all 8 briefs were generated with the same original lyrics and 3 seeds per model — audition per brief below without pre-eliminating any model. Stable Audio 3 Medium is instrumental-only and not part of vocal comparison.
- **Instrumental score / BGM / LOOP (P23 etc.)**: ①/②/③ + ④ **Stable Audio 3 Medium** on the same brief, 4th model fixed to `stable_audio_3_medium.safetensors` (8 steps lcm, CFG 1), no Medium Base; choose per brief with no single overall champion.
- **Free / CC BY 4.0 free packs only**: **ACE-Step 1.5 XL Turbo (MIT)** is the only eligible model; outputs from the three conditional models never enter free packs.
- **Conditional red lines**: MiniMax Music 3 (revenue < US$20M, display `MiniMax-Music3`), ACE Music V1 Flash (revenue < US$500K, display `ACE Music` linked to https://acemusic.ai, no generation-first online service), Stable Audio 3 Medium (revenue < US$1M, register, display `Powered by Stability AI`, Gemma Terms). TVCN publishes static samples and tutorials only and offers no online prompt-to-music service.

## Four model cards & licence conditions

| Model | Comparison scope | Licence | Run config | Mandatory credit / conditions | Public & free-pack boundary |
| --- | --- | --- | --- | --- | --- |
| **ACE-Step 1.5 XL Turbo** | Vocal: supported / Instrumental: supported | [MIT](https://github.com/ace-step/ACE-Step) | Vocal: 8 steps · euler/simple · CFG 1 · original lyrics + language=zh/en; instrumental: same params · lyrics slot [instrumental]; weights `acestep_v1.5_xl_turbo_bf16.safetensors` | Zero-condition: free commercial use, public samples and CC BY 4.0 free packs; no mandatory model credit (AI disclosure still required). | Global public use, commercial use, eligible for free packs |
| **MiniMax Music 3** (display `MiniMax-Music3`) | Vocal: supported / Instrumental: supported | [MiniMax-Music3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-Music3) | Vocal: 30 steps · euler/simple · CFG 1.7 · top_k 50 · original lyrics; instrumental: same params · empty lyrics; weights `minimax_music3_dit_int8_convrot.safetensors` | Annual revenue < US$20M; prominently display <strong>MiniMax-Music3</strong>; disclose AI generation; no online generation service (TVCN publishes static samples only). No geographic exclusion. | TVCN self-produced samples and comparison pages only; never in CC BY 4.0 free packs |
| **ACE Music V1 Flash** (display `ACE Music`) | Vocal: supported / Instrumental: supported | [ACE Music v1 Flash Community License](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) | Vocal: 15 steps · ab3/simple · CFG 1 · original lyrics; instrumental: same params · empty lyrics; weights `ace_music_v1_flash_int8_convrot.safetensors` | Trailing-12-month revenue < US$500K; display <strong>ACE Music</strong> linked to <a href="https://acemusic.ai" target="_blank" rel="noopener">https://acemusic.ai</a>; no generation-first online service/API/SDK; no training other models; no imitating real singers; no geographic exclusion. | TVCN self-produced samples and comparison pages only; never in CC BY 4.0 free packs |
| **Stable Audio 3 Medium** (display `Powered by Stability AI`) | Vocal: not supported / Instrumental: supported (4th model) | [Stability AI Community License + Gemma Terms](https://huggingface.co/stabilityai/stable-audio-3-medium) | 8 steps · lcm/simple · CFG 1 · negative bans vocals/singing/speech; instrumental only (not part of vocal comparison); weights `stable_audio_3_medium.safetensors` | Annual revenue < US$1M; commercial use requires Stability AI registration; prominently display <strong>Powered by Stability AI</strong> and disclose AI generation; T5Gemma text encoder subject to Gemma Terms; no geographic exclusion. | TVCN self-produced samples and comparison pages only; never in CC BY 4.0 free packs; instrumental only; 4th-model checkpoint is stable_audio_3_medium.safetensors (not Medium Base) |

## I. Vocal songs — three-model comparison (P8: ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash)

**Scope**: V01–V08 = 8 original song briefs × 3 models × 3 seeds = **72 candidates**; same original lyrics, genre/BPM/structure/target duration. Lyrics are original to this comparison and imitate no real singer or existing song. 8 dimensions = 6 shared (musicality, scene fit, mix & production, start/end & editability, technical compliance, licence & release fit) + **vocal performance (ASR/lyric recall)** + **song structure & hook**.

| Model | Licence | Avg score (0–5) | Avg task time (s) | ASR missed/anomalous | QC-passed tasks | Free packs |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | MIT | 4.47 | 9.50 | 4 | 20/24 | Eligible |
| MiniMax Music 3 | MiniMax-Music3 Community License | 4.53 | 55.00 | 0 | 24/24 | Not allowed |
| ACE Music V1 Flash | ACE Music v1 Flash Community License | 4.45 | 17.10 | 1 | 23/24 | Not allowed |

- **ACE-Step 1.5 XL Turbo**: Zero-condition default: all 8 vocal briefs are free-pack eligible; 8/8 pass QC, 4 ASR misses; top for V03. MIT with no mandatory model credit — the only source for free-pack vocal assets.
- **MiniMax Music 3**: Conditional candidate: 8/8 pass QC, 0 ASR misses; top for V01, V02, V04, V05, V06, V07. TVCN self-produced samples/comparison only; check revenue threshold and credit before commercial use; never in free packs.
- **ACE Music V1 Flash**: Conditional candidate: 8/8 pass QC, 1 ASR misses; top for V08. TVCN self-produced samples/comparison only; check revenue threshold and credit before commercial use; never in free packs.

### Vocal selection matrix (top per brief, no overall champion)

| Brief | Use | Recommended model | Score | QC | Why |
| --- | --- | --- | --- | --- | --- |
| V01 | Pop ballad (Mandarin, 60s) | MiniMax Music 3 (`MiniMax-Music3`) | 4.58 | Pass | Highest score for this brief; conditional, TVCN self-produced samples only |
| V02 | Campus folk (Mandarin, 75s) | MiniMax Music 3 (`MiniMax-Music3`) | 4.54 | Pass | Highest score for this brief; conditional, TVCN self-produced samples only |
| V03 | Guofeng pop (Mandarin, 75s) | ACE-Step 1.5 XL Turbo | 4.65 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| V04 | Anthem rock (Mandarin, 60s) | MiniMax Music 3 (`MiniMax-Music3`) | 4.56 | Pass | Highest score for this brief; conditional, TVCN self-produced samples only |
| V05 | Electronic dance (English, 60s) | MiniMax Music 3 (`MiniMax-Music3`) | 4.50 | Pass | Highest score for this brief; conditional, TVCN self-produced samples only |
| V06 | Children's picture-book song (Mandarin, 30s) | MiniMax Music 3 (`MiniMax-Music3`) | 4.48 | Pass | Highest score for this brief; conditional, TVCN self-produced samples only |
| V07 | Brand jingle (bilingual, 30s) | MiniMax Music 3 (`MiniMax-Music3`) | 4.54 | Pass | Highest score for this brief; conditional, TVCN self-produced samples only |
| V08 | Public-good anthem (Mandarin, 75s) | ACE Music V1 Flash (`ACE Music`) | 4.50 | Pass | Highest score for this brief; conditional, TVCN self-produced samples only |

> How to read: this is a ranking from automated checks (including lyric recall), not a substitute for human listening; winners differ by brief. Audition 2–3 candidates for your use before deciding.

### Vocal per-brief listening & data (best seed per cell; all 3 seeds in data and blind console)

#### V01 · Pop ballad (60s · 76 BPM · G major · zh · warm male vocal)

**Brief**: Original Mandarin pop ballad with piano and strings, restrained verses and an opening chorus; the same original lyrics and three seeds are shared across three models to compare melody, emotion and Mandarin diction.

**Original lyrics**: the original Mandarin lyrics for V01 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 6307 | 4.56 | Pass | 60.00 | -14.00 | -2.20 | 23.41 | 30% (17/57) | 3.34 | 8.00 |
| MiniMax Music 3 | 6307 | 4.58 | Pass | 59.99 | -14.30 | -1.40 | 51.91 | 77% (44/57) | 4.50 | 56.50 |
| ACE Music V1 Flash | 5203 | 4.54 | Pass | 60.00 | -14.10 | -1.50 | 49.79 | 58% (33/57) | 4.25 | 16.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/acestep/v01-6307.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v01-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v01-5203.mp3"></audio></div>

**Top for this brief**: MiniMax Music 3 (seed 6307, score 4.58).

#### V02 · Campus folk (75s · 96 BPM · D major · zh · warm young male vocal)

**Brief**: Original Mandarin campus folk song led by acoustic guitar, relaxed and sincere, with a chorus that invites group singing; compare storytelling, naturalness and harmony.

**Original lyrics**: the original Mandarin lyrics for V02 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.47 | Pass | 75.00 | -13.90 | -1.50 | 61.44 | 18% (16/89) | 3.33 | 8.00 |
| MiniMax Music 3 | 6307 | 4.54 | Pass | 74.99 | -13.90 | -1.40 | 70.77 | 75% (67/89) | 4.48 | 72.20 |
| ACE Music V1 Flash | 5203 | 4.53 | Pass | 75.00 | -13.90 | -1.60 | 74.58 | 70% (62/89) | 4.41 | 20.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/v02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v02-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v02-5203.mp3"></audio></div>

**Top for this brief**: MiniMax Music 3 (seed 6307, score 4.54).

#### V03 · Guofeng pop (75s · 84 BPM · A minor · zh · gentle female vocal)

**Brief**: Original Mandarin guofeng pop with pentatonic melody, guzheng, bamboo flute, erhu and warm strings, elegant and restrained; compare Mandarin diction, stylistic accuracy and atmosphere.

**Original lyrics**: the original Mandarin lyrics for V03 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.65 | Pass | 75.00 | -13.80 | -1.50 | 27.16 | 33% (30/91) | 3.28 | 12.00 |
| MiniMax Music 3 | 6307 | 4.51 | Pass | 74.99 | -14.00 | -1.40 | 47.99 | 39% (35/91) | 4.00 | 72.20 |
| ACE Music V1 Flash | 6307 | 4.51 | Pass | 75.00 | -13.90 | -1.50 | 41.82 | 34% (31/91) | 3.94 | 20.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/v03-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v03-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v03-6307.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 5203, score 4.65).

#### V04 · Anthem rock (60s · 132 BPM · E minor · zh · passionate male vocal)

**Brief**: Original Mandarin anthemic rock with live drums and distorted guitars, driving energy and an explosive chorus; compare dynamics, power and song structure.

**Original lyrics**: the original Mandarin lyrics for V04 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 6307 | 4.54 | Pass | 60.00 | -13.90 | -2.80 | 17.52 | 25% (19/76) | 2.73 | 8.00 |
| MiniMax Music 3 | 4101 | 4.56 | Pass | 59.99 | -13.90 | -1.50 | 44.30 | 67% (51/76) | 4.37 | 52.20 |
| ACE Music V1 Flash | 5203 | 4.22 | Pass | 60.00 | -14.00 | -1.50 | 25.63 | 12% (9/76) | 2.83 | 16.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/acestep/v04-6307.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/v04-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v04-5203.mp3"></audio></div>

**Top for this brief**: MiniMax Music 3 (seed 4101, score 4.56).

#### V05 · Electronic dance (60s · 124 BPM · A minor · en · bright female vocal)

**Brief**: Original English electronic dance song with synths, four-on-the-floor beat and a clear hook; compare rhythm, hook and modern production.

**Original lyrics**: the original Mandarin lyrics for V05 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.40 | Pass | 60.00 | -14.00 | -2.00 | 14.48 | 24% (9/38) | 2.54 | 8.00 |
| MiniMax Music 3 | 4101 | 4.50 | Pass | 59.99 | -14.00 | -1.30 | 38.01 | 29% (11/38) | 3.88 | 48.10 |
| ACE Music V1 Flash | 4101 | 4.41 | Pass | 60.00 | -14.00 | -1.50 | 35.12 | 40% (15/38) | 4.01 | 16.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/v05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/v05-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v05-4101.mp3"></audio></div>

**Top for this brief**: MiniMax Music 3 (seed 4101, score 4.50).

#### V06 · Children's picture-book song (30s · 108 BPM · C major · zh · playful warm female vocal)

**Brief**: Original Mandarin children's picture-book song, simple and repetitive, warm and playful, clear diction and no scary elements; compare friendliness, sing-along quality and suitability for young children.

**Original lyrics**: the original Mandarin lyrics for V06 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.40 | Pass | 30.00 | -14.00 | -1.50 | 8.64 | 0% (0/38) | 2.19 | 4.00 |
| MiniMax Music 3 | 5203 | 4.48 | Pass | 29.99 | -13.80 | -1.50 | 23.32 | 53% (20/38) | 3.78 | 28.10 |
| ACE Music V1 Flash | 6307 | 4.46 | Pass | 30.00 | -14.00 | -1.50 | 18.91 | 29% (11/38) | 3.88 | 12.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/v06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/v06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v06-6307.mp3"></audio></div>

**Top for this brief**: MiniMax Music 3 (seed 5203, score 4.48).

#### V07 · Brand jingle (bilingual) (30s · 120 BPM · F major · zh+en · bright female and male call-and-response vocal)

**Brief**: 30-second bilingual Chinese-English brand jingle with a short memorable hook, clean ending and a cuttable 15-second version; compare short-form structure, brand feel and bilingual diction.

**Original lyrics**: the original Mandarin lyrics for V07 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.26 | Pass | 30.00 | -13.80 | -3.20 | 1.22 | 1% (1/48) | 1.36 | 16.10 |
| MiniMax Music 3 | 6307 | 4.54 | Pass | 29.99 | -14.00 | -1.50 | 19.77 | 53% (29/48) | 4.19 | 24.10 |
| ACE Music V1 Flash | 6307 | 4.42 | Pass | 30.00 | -14.00 | -1.50 | 17.43 | 34% (26/48) | 3.54 | 12.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/v07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v07-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v07-6307.mp3"></audio></div>

**Top for this brief**: MiniMax Music 3 (seed 6307, score 4.54).

#### V08 · Public-good anthem (75s · 72 BPM · G major · zh · warm male and female duet)

**Brief**: Original Mandarin public-good anthem with warm piano and strings, restrained rather than manipulative; compare sincerity, emotional balance and finish.

**Original lyrics**: the original Mandarin lyrics for V08 are kept verbatim in `audio-benchmark.json` and `briefs-vocal.json`; audition the candidates above to judge diction and melody.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | ASR vocals (s) | Lyric recall | Vocal perf | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 6307 | 4.49 | Pass | 75.00 | -14.10 | -1.50 | 42.75 | 12% (10/85) | 3.25 | 12.10 |
| MiniMax Music 3 | 6307 | 4.49 | Pass | 74.99 | -13.90 | -1.50 | 73.75 | 48% (41/85) | 4.13 | 72.20 |
| ACE Music V1 Flash | 6307 | 4.50 | Pass | 75.00 | -13.80 | -1.50 | 68.58 | 56% (48/85) | 4.23 | 20.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/acestep/v08-6307.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/minimax/v08-6307.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/v08-6307.mp3"></audio></div>

**Top for this brief**: ACE Music V1 Flash (seed 6307, score 4.50).

## II. Instrumental — four-model comparison (P23: ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash / ④ Stable Audio 3 Medium)

**Scope**: B01–B10 = 10 instrumental briefs × 4 models × 3 seeds = **120 candidates**; the 4th model is fixed to **Stable Audio 3 Medium** (`stable_audio_3_medium.safetensors`, 8 steps lcm/simple CFG 1) and **never `stable_audio_3_medium_base.safetensors`**. The 2026-12-29 Medium Base run is kept only in `legacy-medium-base-2026-12-29/` as history and is not mixed into this page or scoring. 8 dimensions = 6 shared + **vocal purity** + **loop & long-run stability**.

| Model | Licence | Avg score (0–5) | Avg task time (s) | ASR speech-flagged tasks | QC-passed tasks | Free packs |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | MIT | 4.74 | 8.70 | 0 | 30/30 | Eligible |
| MiniMax Music 3 (display `MiniMax-Music3`) | MiniMax-Music3 Community License | 4.48 | 43.10 | 9 | 21/30 | Not allowed |
| ACE Music V1 Flash (display `ACE Music`) | ACE Music v1 Flash Community License | 4.51 | 17.80 | 0 | 30/30 | Not allowed |
| Stable Audio 3 Medium (display `Powered by Stability AI`) | Stability AI Community License + Gemma Terms | 4.50 | 4.70 | 0 | 30/30 | Not allowed |

- **ACE-Step 1.5 XL Turbo**: Zero-condition default: all 10 instrumental briefs are free-pack eligible; 10/10 pass QC, 0 ASR speech flags. The baseline and the only source for CC BY 4.0 free BGM.
- **MiniMax Music 3**: Conditional candidate: 9/10 pass QC, 9 ASR speech flags; top for no first place. TVCN self-produced samples only: check revenue threshold and credit before commercial use; never in free packs.
- **ACE Music V1 Flash**: Conditional candidate: 10/10 pass QC, 0 ASR speech flags; top for no first place. TVCN self-produced samples only: check revenue threshold and credit before commercial use; never in free packs.
- **Stable Audio 3 Medium**: 4th model is fixed to Stable Audio 3 Medium (8 steps/lcm/CFG 1, checkpoint `stable_audio_3_medium.safetensors`, not Medium Base): 10/10 pass QC, 0 ASR speech flags; top for no first place. Instrumental only, conditional, never in free packs.

### Instrumental selection matrix (top per brief, data-driven)

| Brief | Use | Recommended model | Score | QC | Why |
| --- | --- | --- | --- | --- | --- |
| B01 | Brand sting (5–15s) | ACE-Step 1.5 XL Turbo | 4.80 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B02 | Podcast opener / closer (15–30s) | ACE-Step 1.5 XL Turbo | 4.74 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B03 | Course / explainer bed (75s) | ACE-Step 1.5 XL Turbo | 4.83 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B04 | Product ad score (30s) | ACE-Step 1.5 XL Turbo | 4.80 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B05 | Documentary / human emotion (90s) | ACE-Step 1.5 XL Turbo | 4.83 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B06 | Game loop BGM (30s) | ACE-Step 1.5 XL Turbo | 4.32 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B07 | Event fast-cut score (50s) | ACE-Step 1.5 XL Turbo | 4.76 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B08 | Public-good score (60s) | ACE-Step 1.5 XL Turbo | 4.73 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B09 | Audiobook / meditation ambience bed (180s) | ACE-Step 1.5 XL Turbo | 4.79 | Pass | Highest score for this brief; zero-condition, free-pack eligible |
| B10 | Vertical drama emotion cue (40s) | ACE-Step 1.5 XL Turbo | 4.76 | Pass | Highest score for this brief; zero-condition, free-pack eligible |

> How to read: this is a ranking from automated checks and rule-based scoring, not proof that one model is always better; winners differ by brief. For real projects, audition 2–3 candidates for your use first.

### Instrumental per-brief listening & data (best seed per cell)

#### B01 · Brand opening sting

**Brief**: Light tech optimism with a memorable motif and a clean button ending within 12 seconds; no vocal texture. Target 12s · 104 BPM · D major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.80 | Pass | 12.00 | -14.00 | -2.30 | 0.00 / 222 | 0.00 | 8.10 |
| MiniMax Music 3 | 4101 | 4.58 | Pass | 11.99 | -14.30 | -1.80 | 0.00 / 8 | 0.00 | 16.10 |
| ACE Music V1 Flash | 5203 | 4.52 | Pass | 12.00 | -13.80 | -1.50 | 0.00 / 2 | 0.00 | 8.00 |
| Stable Audio 3 Medium | 4101 | 4.58 | Pass | 11.98 | -14.00 | -2.00 | -0.03 / 0 | 0.00 | 8.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b01-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b01-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.80).

#### B02 · Podcast opener / closer

**Brief**: Warm, uncluttered midrange and controlled bass so a host voice can enter cleanly after 20 seconds. Target 20s · 92 BPM · F major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.74 | Pass | 20.00 | -14.20 | -1.50 | 0.00 / 55 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.52 | Pass | 19.99 | -13.80 | -1.40 | 0.00 / 2 | 0.00 | 20.10 |
| ACE Music V1 Flash | 4101 | 4.48 | Pass | 20.00 | -14.00 | -1.50 | 0.00 / 94 | 0.00 | 12.00 |
| Stable Audio 3 Medium | 4101 | 4.52 | Pass | 19.97 | -14.30 | -1.50 | 0.00 / 39 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b02-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.74).

#### B03 · Explainer background bed

**Brief**: Low-distraction minimal bed with steady pulse and no dominant lead melody, easy to loop or cut under narration. Target 75s · 86 BPM · C major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | Pass | 75.00 | -15.90 | -3.60 | 0.00 / 5 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.66 | Pass | 74.99 | -16.10 | -1.50 | -0.36 / 0 | 4.80 | 60.10 |
| ACE Music V1 Flash | 4101 | 4.53 | Pass | 75.00 | -16.00 | -1.50 | -5.95 / 0 | 0.00 | 20.60 |
| Stable Audio 3 Medium | 4101 | 4.51 | Pass | 74.95 | -16.00 | -3.00 | -0.67 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b03-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b03-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.83).

#### B04 · Product ad score

**Brief**: Modern electronic commercial score with crisp beat, clear 30-second arc and confident final hit for product beats. Target 30s · 118 BPM · A minor / C major lift.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.80 | Pass | 30.00 | -14.00 | -2.70 | 0.00 / 32 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.58 | Pass | 29.99 | -14.50 | -1.40 | 0.00 / 1 | 0.00 | 20.50 |
| ACE Music V1 Flash | 6307 | 4.58 | Pass | 30.00 | -13.80 | -1.40 | 0.00 / 17 | 0.00 | 12.10 |
| Stable Audio 3 Medium | 5203 | 4.48 | Pass | 30.00 | -14.10 | -1.40 | -2.23 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b04-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b04-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b04-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b04-5203.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 5203, score 4.80).

#### B05 · Documentary emotional cue

**Brief**: Restrained piano and strings with breathing room and a 90-second emotional arc; sincere, never melodramatic. Target 90s · 68 BPM · E minor.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | Pass | 90.00 | -15.90 | -1.50 | -0.09 / 0 | 0.00 | 12.10 |
| MiniMax Music 3 | 5203 | 3.84 | Fail | 89.99 | -16.00 | -1.50 | -0.46 / 0 | 12.34 | 52.10 |
| ACE Music V1 Flash | 5203 | 4.66 | Pass | 90.00 | -16.00 | -2.10 | 0.00 / 34 | 0.00 | 24.10 |
| Stable Audio 3 Medium | 5203 | 4.61 | Pass | 90.00 | -15.70 | -1.50 | -0.42 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b05-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b05-5203.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.83).

**QC failures**: MiniMax Music 3: ASR speech / vocal leak.

#### B06 · Game loop BGM

**Brief**: 30-second seamless game loop with clear repeating structure, replayable energy and no fatiguing lead. Target 30s · 112 BPM · G major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.32 | Pass | 30.00 | -16.00 | -8.00 | -3.03 / 0 | 0.00 | 8.20 |
| MiniMax Music 3 | 5203 | 4.14 | Pass | 29.99 | -16.00 | -1.50 | -0.01 / 0 | 0.00 | 28.10 |
| ACE Music V1 Flash | 6307 | 4.10 | Pass | 30.00 | -16.00 | -2.00 | -0.17 / 0 | 0.00 | 12.10 |
| Stable Audio 3 Medium | 4101 | 4.10 | Pass | 30.00 | -16.00 | -1.50 | 0.00 / 18 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b06-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b06-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b06-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.32).

#### B07 · Event recap score

**Brief**: Bright, drum-forward recap cue with clean sync points and a 50-second energy build for event highlight edits. Target 50s · 124 BPM · D major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | Pass | 50.00 | -14.00 | -2.20 | 0.00 / 42 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | Pass | 49.99 | -14.20 | -1.40 | -0.01 / 0 | 0.00 | 36.10 |
| ACE Music V1 Flash | 5203 | 4.52 | Pass | 50.00 | -13.90 | -1.50 | -1.25 / 0 | 0.00 | 16.10 |
| Stable Audio 3 Medium | 6307 | 4.48 | Pass | 49.97 | -13.70 | -1.30 | 0.00 / 31 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b07-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/stable/b07-6307.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.76).

#### B08 · Public-good campaign score

**Brief**: Warm piano and strings, dignified and hopeful, restrained rather than manipulative, 60 seconds. Target 60s · 76 BPM · F major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.73 | Pass | 60.00 | -16.10 | -1.50 | -4.37 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.66 | Pass | 59.99 | -15.80 | -2.80 | 0.00 / 3 | 0.00 | 56.20 |
| ACE Music V1 Flash | 5203 | 4.66 | Pass | 60.00 | -15.90 | -2.20 | -0.81 / 0 | 0.00 | 16.10 |
| Stable Audio 3 Medium | 5203 | 4.66 | Pass | 60.00 | -16.00 | -2.60 | -3.40 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b08-5203.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 5203, score 4.73).

#### B09 · Audiobook / meditation ambient bed

**Brief**: Long-form ambient bed with no strong melody or pulse, stable for 3 minutes, no vocal leakage, safe at low volume under speech. Target 180s · 60 BPM · A minor.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.79 | Pass | 180.00 | -16.40 | -1.50 | 0.00 / 24927 | 0.00 | 20.20 |
| MiniMax Music 3 | 5203 | 4.66 | Pass | 179.99 | -15.70 | -1.50 | -0.08 / 0 | 0.00 | 128.40 |
| ACE Music V1 Flash | 4101 | 4.61 | Pass | 180.00 | -16.00 | -1.70 | -0.04 / 0 | 0.00 | 40.50 |
| Stable Audio 3 Medium | 6307 | 4.61 | Pass | 180.00 | -16.00 | -3.10 | -6.12 / 0 | 0.00 | 8.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b09-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/stable/b09-6307.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 5203, score 4.79).

#### B10 · Vertical drama tension cue

**Brief**: 40-second suspense-leaning drama cue with atmosphere and a clear turn, built for vertical micro-drama transitions and reveals. Target 40s · 96 BPM · C minor.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | Pass | 40.00 | -16.00 | -3.10 | -5.61 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | Pass | 40.00 | -16.10 | -1.50 | -2.65 / 0 | 0.00 | 36.10 |
| ACE Music V1 Flash | 6307 | 4.48 | Pass | 40.00 | -16.00 | -3.60 | 0.00 / 598 | 0.00 | 16.00 |
| Stable Audio 3 Medium | 4101 | 4.46 | Pass | 40.03 | -16.10 | -1.50 | -1.60 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b10-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b10-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.76).

## Five shortlisted demos per model (selected by blind-test scores)

**ACE-Step 1.5 XL Turbo** (vocal V series first): V03 Guofeng pop (Mandarin, 75s) (seed 5203, 4.65, QC pass); V01 Pop ballad (Mandarin, 60s) (seed 6307, 4.56, QC pass); V04 Anthem rock (Mandarin, 60s) (seed 6307, 4.54, QC pass); V08 Public-good anthem (Mandarin, 75s) (seed 6307, 4.49, QC pass); V02 Campus folk (Mandarin, 75s) (seed 4101, 4.47, QC pass).

**MiniMax Music 3** (vocal V series first): V01 Pop ballad (Mandarin, 60s) (seed 6307, 4.58, QC pass); V04 Anthem rock (Mandarin, 60s) (seed 4101, 4.56, QC pass); V02 Campus folk (Mandarin, 75s) (seed 6307, 4.54, QC pass); V07 Brand jingle (bilingual, 30s) (seed 6307, 4.54, QC pass); V03 Guofeng pop (Mandarin, 75s) (seed 6307, 4.51, QC pass).

**ACE Music V1 Flash** (vocal V series first): V01 Pop ballad (Mandarin, 60s) (seed 5203, 4.54, QC pass); V02 Campus folk (Mandarin, 75s) (seed 5203, 4.53, QC pass); V03 Guofeng pop (Mandarin, 75s) (seed 6307, 4.51, QC pass); V08 Public-good anthem (Mandarin, 75s) (seed 6307, 4.50, QC pass); V06 Children's picture-book song (Mandarin, 30s) (seed 6307, 4.46, QC pass).

**Stable Audio 3 Medium** (instrumental B series): B08 Public-good score (60s) (seed 5203, 4.66, QC pass); B05 Documentary / human emotion (90s) (seed 5203, 4.61, QC pass); B09 Audiobook / meditation ambience bed (180s) (seed 6307, 4.61, QC pass); B01 Brand sting (5–15s) (seed 4101, 4.58, QC pass); B02 Podcast opener / closer (15–30s) (seed 4101, 4.52, QC pass).

## Workflow: from brief to deliverable music

1. **Split the scope first**: sung lyrics go to P8 (①/②/③); instrumental score/BGM/LOOP goes to P23 (①/②/③/④ Stable Audio 3 Medium). TTS narration, dialogue and podcast speech are not part of the music “vocal” comparison.
2. **Write the brief and lyrics**: vocal needs original lyrics, language, genre, BPM, structure (verse/chorus/outro) and target duration; instrumental needs “instrumental only, no vocals, no lyrics, no speech” and a negative prompt.
3. **Pass the licence gate first**: only ACE-Step 1.5 (MIT) output may go into CC BY 4.0 free packs; MiniMax Music 3, ACE Music V1 Flash and Stable Audio 3 Medium stay in TVCN self-produced samples and this page.
4. **Run multiple models and seeds on the same brief**: same brief/lyrics and same seed list, 3 seeds each; record checkpoint, steps, CFG, sampler, runtime and retries; the 4th model must be `stable_audio_3_medium.safetensors`, never Medium Base.
5. **Uniform mastering and QC**: two-pass loudnorm to 48 kHz/24-bit WAV (-14 LUFS for vocal and instrumental stings/ads/events, -16 LUFS for other instrumentals, true peak ≤ -1.5 dBTP); vocal runs ASR/lyric recall, instrumental runs no-speech checks plus spectrum/loop-seam checks; raw peaks and clipping stay untouched in the data.
6. **Rank with the 8-dimension rule-based score per brief**: separate rankings per scope, never mixed; the ranking is an audition entry, so listen to 2–3 candidates before a real project decides, and deliver the cue sheet, credit template, AI-generation disclosure and licence note.

## Example and common failures (what to avoid)

- Example 1 (vocal): V07 bilingual 30-second brand jingle, three models on the same lyrics with 3 seeds each; each row shows lyric recall, vocal performance, LUFS and runtime for side-by-side audition.
- Example 2 (instrumental): B01 brand sting (12 s), four models × three seeds with Stable Audio 3 Medium fixed in the 4th column; compare master measurements and listening on the same brief.
- Failure 1 (ASR false positives): Whisper may hallucinate “you” or “Thank you.” on pure instrumentals; this page rechecks with noSpeechProb and a phrase blocklist and keeps 9 instrumental ASR speech flags honestly in the data.
- Failure 2 (missing/indistinct vocals): if ASR finds no intelligible vocals or lyric recall is low, QC is marked failed and the take is kept (5 misses now) — never substitute TTS or an instrumental for a vocal song.
- Failure 3 (raw clipping): some 16-bit FLAC files hit 0 dBFS, so raw comparisons distort; record raw peak/clipped samples first, then run two-pass loudnorm to target loudness and ≤ -1.5 dBTP — never describe a mastered fix as raw without clipping.
- Failure 4 (loops and copyright): loop versions must pass a 100 ms seam RMS check to avoid clicks; never imitate real singers or existing copyrighted melodies, and never mix conditional-model output into free packs.

## Licence & credit templates (copy-ready)

- ACE-Step (vocal or instrumental): `Music generated with TVCN / ACE-Step 1.5 (MIT) · AI-generated`
- MiniMax Music 3: `Music: MiniMax-Music3 · AI-generated`
- ACE Music V1 Flash: `Music: ACE Music (https://acemusic.ai) · AI-generated`
- Stable Audio 3 Medium: `Powered by Stability AI · AI-generated` (instrumental only)

**Free-pack red line**: CC BY 4.0 free packs accept ACE-Step 1.5 (MIT) output only; outputs from the three conditional models never enter free packs; all public samples carry AI-generation disclosure.

## Data, blind consoles & next steps

- Aggregate data: `generator/v5/audio-benchmark/audio-benchmark.json` (schema 2.0 with `scopes.vocal` 72 candidates and `scopes.instrumental` 120 candidates: per-task metrics, ASR, 8-dim scores, rankings); mastering logs: `mastering-vocal.json` / `mastering.json`.
- Local anonymous blind consoles: `generator/v5/audio-benchmark/blind-test.html` (instrumental four-model A/B/C/D) and `blind-test-vocal.html` (vocal three-model A/B/C); local self-test only, anonymous mapping stays off-site.
- Pipelines: [P8 MV / music visuals](/en/pipelines/music-video/) · [P23 instrumental score](/en/pipelines/instrumental-score/); format: [instrumental score](https://tvcn.org/en/formats/instrumental-score/); scene: [S56](https://tvcn.org/en/finder/s56/).
- Historical boundary: the 2026-12-29 Medium Base instrumental run is archived under `generator/v5/audio-benchmark/legacy-medium-base-2026-12-29/` as history only and is never presented as Medium results.
- All data comes from local runs on an RTX 5090 Laptop 24GB; no human listening panel or native-speaker review is claimed.
