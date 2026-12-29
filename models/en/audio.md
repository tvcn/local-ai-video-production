---
title: "Audio models & four-way instrumental comparison: ACE-Step / MiniMax Music 3 / ACE Music V1 Flash / Stable Audio 3"
summary: "Four local music models on the same 10 instrumental briefs × 3 seeds: model cards, licence/credit conditions, per-brief listening, 8-dimension automated scoring, selection matrix and free-pack boundary."
lang: en
slug: "models-audio"
section: "models"
formats: [instrumental-score, music-video, audiobook-audio-drama, explainer-tutorial, podcast-interview]
stages: [sound, editing, finish, delivery]
type: "ai"
level: "advanced"
deep_minutes: 18
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/models/audio/"
legacy_path: "/en/models/audio/"
translation_key: "ai.models-audio"
hero_eyebrow: "Models / Audio models & 4-way comparison"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"4-model per-brief comparison + 5 shortlisted demos per model + selection matrix + free-pack boundary"}
meta: ["Audio models & 4-way comparison", "TVCN AI Desk", "Edited 2026-12-29"]
---

> **Honesty boundary**: this page reports local runs plus **AI multi-dimensional automated checks and rule-based scoring**, not a human listening panel. Previews are 320 kbps MP3 from uniformly mastered WAVs; raw vs master peak/clipping differences are preserved in the data. All four models used the same bilingual briefs and seed list (4101 / 5203 / 6307), three candidates each. Raw outputs that hit 0 dBFS in 16-bit FLAC (mainly ACE-Step) were mastered with two-pass loudnorm to target loudness and true peak ≤ −1.5 dBTP before preview.

## One-page verdict: which model for which job

- **Free / CC BY 4.0 free packs only**: **ACE-Step 1.5 XL Turbo (MIT)** is the only eligible model; outputs from the three conditional models never enter free packs.
- **TVCN self-produced samples / this comparison**: pick per brief from the highest score below, with no single overall champion; listen to all four side by side for the same brief.
- **Conditional red lines**: MiniMax Music 3 (revenue < US$20M, display `MiniMax-Music3`), ACE Music V1 Flash (revenue < US$500K, display `ACE Music` linked to https://acemusic.ai, no generation-first online service), Stable Audio 3 Medium Base (revenue < US$1M, register, display `Powered by Stability AI`, Gemma Terms). TVCN publishes static samples and tutorials only and offers no online prompt-to-music service.

## Four model cards & licence conditions

| Model | Licence | Run config | Mandatory credit / conditions | Public & free-pack boundary |
| --- | --- | --- | --- | --- |
| **ACE-Step 1.5 XL Turbo** | [MIT](https://github.com/ace-step/ACE-Step) | 8 steps · euler/simple · CFG 1 · lyrics slot [instrumental]; weights `acestep_v1.5_xl_turbo_bf16.safetensors` | Zero-condition: free commercial use, public samples and CC BY 4.0 free packs; no mandatory model credit (AI disclosure still required). | Global public use, commercial use, eligible for free packs |
| **MiniMax Music 3** (display `MiniMax-Music3`) | [MiniMax-Music3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-Music3) | 30 steps · euler/simple · CFG 1.7 · top_k 50 · empty lyrics; weights `minimax_music3_dit_int8_convrot.safetensors` | Annual revenue < US$20M; prominently display <strong>MiniMax-Music3</strong>; disclose AI generation; no online generation service (TVCN publishes static samples only). No geographic exclusion. | TVCN self-produced samples and comparison pages only; never in CC BY 4.0 free packs |
| **ACE Music V1 Flash** (display `ACE Music`) | [ACE Music v1 Flash Community License](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) | 15 steps · ab3/simple · CFG 1 · empty lyrics; weights `ace_music_v1_flash_int8_convrot.safetensors` | Trailing-12-month revenue < US$500K; display <strong>ACE Music</strong> linked to <a href="https://acemusic.ai" target="_blank" rel="noopener">https://acemusic.ai</a>; no generation-first online service/API/SDK; no training other models; no imitating real singers; no geographic exclusion. | TVCN self-produced samples and comparison pages only; never in CC BY 4.0 free packs |
| **Stable Audio 3 Medium Base** (display `Powered by Stability AI`) | [Stability AI Community License + Gemma Terms](https://huggingface.co/stabilityai/stable-audio-3-medium) | 50 steps · lcm/simple · CFG 7 · negative bans vocals/singing/speech; weights `stable_audio_3_medium_base.safetensors` | Annual revenue < US$1M; commercial use requires Stability AI registration; prominently display <strong>Powered by Stability AI</strong> and disclose AI generation; T5Gemma text encoder subject to Gemma Terms; no geographic exclusion. | TVCN self-produced samples and comparison pages only; never in CC BY 4.0 free packs; instrumental only |

## Automated score overview (mean of each model's best candidate per brief)

| Model | Licence | Avg score (0–5) | Avg task time (s) | ASR speech-flagged tasks | QC-passed tasks | Free packs |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | MIT | 4.74 | 9.00 | 0 | 30/30 | ✅ Eligible |
| MiniMax Music 3 (display `MiniMax-Music3`) | MiniMax-Music3 Community License | 4.48 | 45.30 | 10 | 20/30 | ❌ Not allowed |
| ACE Music V1 Flash (display `ACE Music`) | ACE Music v1 Flash Community License | 4.51 | 17.00 | 0 | 30/30 | ❌ Not allowed |
| Stable Audio 3 Medium Base (display `Powered by Stability AI`) | Stability AI Community License + Gemma Terms | 4.52 | 8.00 | 0 | 30/30 | ❌ Not allowed |

- **ACE-Step 1.5 XL Turbo**: Zero-condition default: all 10 briefs eligible for free packs; 10/10 pass QC, 0 ASR speech flags. The baseline and the only source for CC BY 4.0 free BGM.
- **MiniMax Music 3**: Conditional candidate: 9/10 briefs pass QC, 10 ASR speech flags; top of its brief on no first place. TVCN self-produced samples only: check revenue threshold and credit before commercial use; never in free packs.
- **ACE Music V1 Flash**: Conditional candidate: 10/10 briefs pass QC, 0 ASR speech flags; top of its brief on no first place. TVCN self-produced samples only: check revenue threshold and credit before commercial use; never in free packs.
- **Stable Audio 3 Medium Base**: Conditional candidate: 10/10 briefs pass QC, 0 ASR speech flags; top of its brief on no first place. TVCN self-produced samples only: check revenue threshold and credit before commercial use; never in free packs.

## Selection matrix: pick by use (top score per brief, data-driven)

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

## Per-brief listening & data (best seed per cell)

### B01 · Brand opening sting

**Brief**: Light tech optimism with a memorable motif and a clean button ending within 12 seconds; no vocal texture. Target 12s · 104 BPM · D major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.80 | ✅ | 12.00 | -14.00 | -2.30 | 0.00 / 222 | 0.00 | 4.10 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 11.99 | -14.30 | -1.80 | 0.00 / 8 | 0.00 | 12.40 |
| ACE Music V1 Flash | 5203 | 4.52 | ✅ | 12.00 | -13.80 | -1.50 | 0.00 / 2 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 5203 | 4.58 | ✅ | 11.98 | -14.00 | -4.40 | -0.78 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b01-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b01-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b01-5203.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.80).

### B02 · Podcast opener / closer

**Brief**: Warm, uncluttered midrange and controlled bass so a host voice can enter cleanly after 20 seconds. Target 20s · 92 BPM · F major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.74 | ✅ | 20.00 | -14.20 | -1.50 | 0.00 / 55 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.52 | ✅ | 19.99 | -13.80 | -1.40 | 0.00 / 2 | 0.00 | 20.10 |
| ACE Music V1 Flash | 4101 | 4.48 | ✅ | 20.00 | -14.00 | -1.50 | 0.00 / 94 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 4101 | 4.52 | ✅ | 19.97 | -14.50 | -1.40 | 0.00 / 47 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b02-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b02-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.74).

### B03 · Explainer background bed

**Brief**: Low-distraction minimal bed with steady pulse and no dominant lead melody, easy to loop or cut under narration. Target 75s · 86 BPM · C major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | ✅ | 75.00 | -15.90 | -3.60 | 0.00 / 5 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.66 | ✅ | 74.99 | -16.10 | -1.50 | -0.36 / 0 | 4.80 | 60.20 |
| ACE Music V1 Flash | 4101 | 4.53 | ✅ | 75.00 | -16.00 | -1.50 | -5.95 / 0 | 0.00 | 20.10 |
| Stable Audio 3 Medium Base | 4101 | 4.61 | ✅ | 74.95 | -15.90 | -1.50 | 0.00 / 322 | 0.00 | 8.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b03-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b03-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b03-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.83).

### B04 · Product ad score

**Brief**: Modern electronic commercial score with crisp beat, clear 30-second arc and confident final hit for product beats. Target 30s · 118 BPM · A minor / C major lift.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.80 | ✅ | 30.00 | -14.00 | -2.70 | 0.00 / 32 | 0.00 | 4.00 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 29.99 | -14.50 | -1.40 | 0.00 / 1 | 0.00 | 20.10 |
| ACE Music V1 Flash | 6307 | 4.58 | ✅ | 30.00 | -13.80 | -1.40 | 0.00 / 17 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 4101 | 4.52 | ✅ | 30.00 | -14.80 | -1.20 | 0.00 / 7 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b04-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b04-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b04-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b04-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 5203, score 4.80).

### B05 · Documentary emotional cue

**Brief**: Restrained piano and strings with breathing room and a 90-second emotional arc; sincere, never melodramatic. Target 90s · 68 BPM · E minor.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.83 | ✅ | 90.00 | -15.90 | -1.50 | -0.09 / 0 | 0.00 | 12.00 |
| MiniMax Music 3 | 5203 | 3.84 | ❌ | 89.99 | -16.00 | -1.50 | -0.46 / 0 | 12.34 | 48.20 |
| ACE Music V1 Flash | 5203 | 4.66 | ✅ | 90.00 | -16.00 | -2.10 | 0.00 / 34 | 0.00 | 24.10 |
| Stable Audio 3 Medium Base | 4101 | 4.61 | ✅ | 90.00 | -16.20 | -4.20 | -0.76 / 0 | 0.00 | 12.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b05-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b05-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b05-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.83).

**QC failures**: MiniMax Music 3: ASR speech / vocal leak.

### B06 · Game loop BGM

**Brief**: 30-second seamless game loop with clear repeating structure, replayable energy and no fatiguing lead. Target 30s · 112 BPM · G major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.32 | ✅ | 30.00 | -16.00 | -8.00 | -3.03 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 5203 | 4.14 | ✅ | 29.99 | -16.00 | -1.50 | -0.01 / 0 | 0.00 | 40.10 |
| ACE Music V1 Flash | 6307 | 4.10 | ✅ | 30.00 | -16.00 | -2.00 | -0.17 / 0 | 0.00 | 12.00 |
| Stable Audio 3 Medium Base | 4101 | 4.14 | ✅ | 30.00 | -15.90 | -1.40 | 0.00 / 49 | 2.06 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b06-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b06-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b06-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b06-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.32).

### B07 · Event recap score

**Brief**: Bright, drum-forward recap cue with clean sync points and a 50-second energy build for event highlight edits. Target 50s · 124 BPM · D major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | ✅ | 50.00 | -14.00 | -2.20 | 0.00 / 42 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 49.99 | -14.20 | -1.40 | -0.01 / 0 | 0.00 | 44.10 |
| ACE Music V1 Flash | 5203 | 4.52 | ✅ | 50.00 | -13.90 | -1.50 | -1.25 / 0 | 0.00 | 16.10 |
| Stable Audio 3 Medium Base | 5203 | 4.48 | ✅ | 49.97 | -14.00 | -2.10 | 0.00 / 92 | 0.00 | 8.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b07-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b07-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/stable/b07-5203.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.76).

### B08 · Public-good campaign score

**Brief**: Warm piano and strings, dignified and hopeful, restrained rather than manipulative, 60 seconds. Target 60s · 76 BPM · F major.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.73 | ✅ | 60.00 | -16.10 | -1.50 | -4.37 / 0 | 0.00 | 20.10 |
| MiniMax Music 3 | 5203 | 4.66 | ✅ | 59.99 | -15.80 | -2.80 | 0.00 / 3 | 0.00 | 56.20 |
| ACE Music V1 Flash | 5203 | 4.66 | ✅ | 60.00 | -15.90 | -2.20 | -0.81 / 0 | 0.00 | 16.00 |
| Stable Audio 3 Medium Base | 4101 | 4.61 | ✅ | 60.00 | -15.90 | -2.70 | -1.97 / 0 | 0.00 | 8.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b08-5203.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b08-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 5203, score 4.73).

### B09 · Audiobook / meditation ambient bed

**Brief**: Long-form ambient bed with no strong melody or pulse, stable for 3 minutes, no vocal leakage, safe at low volume under speech. Target 180s · 60 BPM · A minor.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 5203 | 4.79 | ✅ | 180.00 | -16.40 | -1.50 | 0.00 / 24927 | 0.00 | 20.10 |
| MiniMax Music 3 | 5203 | 4.66 | ✅ | 179.99 | -15.70 | -1.50 | -0.08 / 0 | 0.00 | 124.30 |
| ACE Music V1 Flash | 4101 | 4.61 | ✅ | 180.00 | -16.00 | -1.70 | -0.04 / 0 | 0.00 | 36.10 |
| Stable Audio 3 Medium Base | 4101 | 4.51 | ✅ | 180.00 | -16.00 | -5.80 | -1.55 / 0 | 0.00 | 20.10 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/acestep/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 5203<br><audio controls preload="none" src="/assets/audio-demos/minimax/b09-5203.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b09-4101.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/stable/b09-4101.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 5203, score 4.79).

### B10 · Vertical drama tension cue

**Brief**: 40-second suspense-leaning drama cue with atmosphere and a clear turn, built for vertical micro-drama transitions and reveals. Target 40s · 96 BPM · C minor.

| Model | Best seed | Score | QC | Dur (s) | Master LUFS | True peak (dBTP) | Raw peak (dBFS) / clipped samples | ASR speech (s) | Time (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo | 4101 | 4.76 | ✅ | 40.00 | -16.00 | -3.10 | -5.61 / 0 | 0.00 | 8.00 |
| MiniMax Music 3 | 4101 | 4.58 | ✅ | 40.00 | -16.10 | -1.50 | -2.65 / 0 | 0.00 | 36.10 |
| ACE Music V1 Flash | 6307 | 4.48 | ✅ | 40.00 | -16.00 | -3.60 | 0.00 / 598 | 0.00 | 12.40 |
| Stable Audio 3 Medium Base | 6307 | 4.58 | ✅ | 40.03 | -16.30 | -1.50 | -0.52 / 0 | 0.00 | 4.00 |

<div class="audio-demo"><strong>ACE-Step 1.5 XL Turbo</strong> · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/acestep/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>MiniMax Music 3 · MiniMax-Music3</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 4101<br><audio controls preload="none" src="/assets/audio-demos/minimax/b10-4101.mp3"></audio></div>

<div class="audio-demo"><strong>ACE Music V1 Flash · ACE Music</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/aceflash/b10-6307.mp3"></audio></div>

<div class="audio-demo"><strong>Stable Audio 3 Medium Base · Powered by Stability AI</strong> (AI-generated · conditional model, TVCN self-produced samples only) · seed 6307<br><audio controls preload="none" src="/assets/audio-demos/stable/b10-6307.mp3"></audio></div>

**Top for this brief**: ACE-Step 1.5 XL Turbo (seed 4101, score 4.76).

## Five shortlisted demos per model (highest scores, distinct briefs)

**ACE-Step 1.5 XL Turbo**: B03 Explainer background bed (seed 4101, 4.83, QC pass); B05 Documentary emotional cue (seed 4101, 4.83, QC pass); B01 Brand opening sting (seed 4101, 4.80, QC pass); B04 Product ad score (seed 5203, 4.80, QC pass); B09 Audiobook / meditation ambient bed (seed 5203, 4.79, QC pass).

**MiniMax Music 3**: B03 Explainer background bed (seed 5203, 4.66, QC pass); B08 Public-good campaign score (seed 5203, 4.66, QC pass); B09 Audiobook / meditation ambient bed (seed 5203, 4.66, QC pass); B01 Brand opening sting (seed 4101, 4.58, QC pass); B04 Product ad score (seed 4101, 4.58, QC pass).

**ACE Music V1 Flash**: B05 Documentary emotional cue (seed 5203, 4.66, QC pass); B08 Public-good campaign score (seed 5203, 4.66, QC pass); B09 Audiobook / meditation ambient bed (seed 4101, 4.61, QC pass); B04 Product ad score (seed 6307, 4.58, QC pass); B03 Explainer background bed (seed 4101, 4.53, QC pass).

**Stable Audio 3 Medium Base**: B03 Explainer background bed (seed 4101, 4.61, QC pass); B05 Documentary emotional cue (seed 4101, 4.61, QC pass); B08 Public-good campaign score (seed 4101, 4.61, QC pass); B01 Brand opening sting (seed 5203, 4.58, QC pass); B10 Vertical drama tension cue (seed 6307, 4.58, QC pass).

## Workflow: from brief to deliverable score

1. Write the brief: fix use, target duration, BPM, key and exclusions — for example, B01 brand sting at 12 seconds, 104 BPM, D major, with “instrumental only / no vocals”.
2. Pass the licence gate first: only ACE-Step 1.5 output may go into CC BY 4.0 free packs; MiniMax Music 3, ACE Music V1 Flash and Stable Audio 3 Medium Base stay in TVCN self-produced samples and this comparison page.
3. Run three seeds per model on the same brief and record runtime, VRAM and retries; keep raw evidence when a candidate has vocal leakage or clipping instead of shipping it.
4. Check with ffprobe, ebur128, ASR and spectrum: duration error, integrated loudness, true peak, clipped samples and loop-seam RMS gap; then run two-pass loudnorm to a 48 kHz/24-bit WAV master and encode a 320 kbps MP3 preview.
5. Rank candidates with the 8-dimension rule-based score and pick the top QC-passing candidate per brief; the ranking is an audition entry point, so listen to two or three candidates before a real project decides.
6. Deliver the cue sheet, credit template, AI-generation disclosure and model licence note, and archive raw files, masters, measurements and the repro pack together.

## Example and common failures (what to avoid)

- Example: B01 brand sting (12 s, 104 BPM, D major) across four models × three seeds; each row reports best-seed score, QC, master LUFS, true peak, raw clipping and runtime so you can compare while listening.
- Failure 1 (ASR false positives): Whisper often hallucinates “you” or “Thank you.” on pure instrumentals; judging by speech duration alone would reject good takes. This page rechecks with noSpeechProb and a phrase blocklist, and still reports 10 MiniMax vocal/hum warnings honestly.
- Failure 2 (raw clipping): some 16-bit FLAC files hit 0 dBFS, so raw comparisons distort; record raw peak and clipped samples first, then run two-pass loudnorm to target loudness and ≤ −1.5 dBTP — never describe a mastered fix as raw without clipping.
- Failure 3 (loops and copyright): loop versions must pass a 100 ms seam RMS check to avoid clicks; do not imitate real singers or existing copyrighted melodies, and do not mix conditional-model output into free packs.

## Licence & credit templates (copy-ready)

- ACE-Step: `Score generated with TVCN / ACE-Step 1.5 (MIT) · AI-generated`
- MiniMax Music 3: `Music: MiniMax-Music3 · AI-generated`
- ACE Music V1 Flash: `Music: ACE Music (https://acemusic.ai) · AI-generated`
- Stable Audio 3 Medium Base: `Powered by Stability AI · AI-generated`

**Free-pack red line**: CC BY 4.0 free packs accept ACE-Step 1.5 (MIT) output only; outputs from the three conditional models never enter free packs; all public samples carry AI-generation disclosure.

## Data, blind console & next steps

- Aggregate data: `generator/v5/audio-benchmark/audio-benchmark.json` (per-task metrics, ASR, 8-dim scores, rankings); mastering log: `generator/v5/audio-benchmark/mastering.json`.
- Local anonymous blind console: `generator/v5/audio-benchmark/blind-test.html` (anonymous A/B/C/D listening and 8-dim scoring per brief, export JSON; local self-test only, anonymous mapping stays off-site).
- Pipeline: [P23 instrumental score](/en/pipelines/instrumental-score/); format: [instrumental score](https://tvcn.org/en/formats/instrumental-score/); scene: [S56](https://tvcn.org/en/finder/s56/).
- All data comes from local runs on an RTX 5090 Laptop 24GB; no human listening panel or native-speaker review is claimed.
