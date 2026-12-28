---
title: "Local models and licences: pass the free-commercial gate first, then pick quality"
summary: "Local AI filmmaking model matrix (2026-12-28 policy): the first gate is free commercial use — conditional terms (revenue, territory, credit, AI disclosure) are allowed only when checked and logged; within that pool quality and output win, then pipeline fit, community reputation and fewer conditions. Apache-2.0/MIT models remain zero-condition fallbacks; non-commercial or research licences are banned. Video: LTX-2.5 as the sample's main pick under logged conditions and Wan 2.2 5B as zero-condition fallback, plus MiniMax H3 only where its market and revenue terms fit; image Qwen-Image 2512; narration Qwen3-TTS 0.6B CustomVoice; score ACE-Step 1.5 (MIT); subtitles and ASR faster-whisper. Includes 24GB reference measurements, VRAM and the exclusion list."
lang: en
slug: studio-stack-models
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "LOCAL STACK · MODELS"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-03-27'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "check"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"Your own download list: one primary and one backup per model type, with quantisation, disk, VRAM and licence","time":"10 minutes to choose; 30–120 minutes to download depending on bandwidth","cost":"0 CNY, only disk and electricity","difficulty":"Intermediate: read parameter counts, quantisation suffixes and licence names","not_for":"Anyone who wants to publish commercially without checking licences"}
related: [ai.studio-stack-hardware, ai.studio-stack-licenses, ai.studio-benchmarks, ai.studio-video]
---

## The short version: licences veto first, quality only ranks the survivors

The most common mistake in local AI film production is choosing on looks alone, or treating “free below a revenue cap” as “unlimited commercial use”. The order is fixed:

1. **Gate 1 — licence**: choose models that are free for commercial use. Conditions such as revenue caps, territory exclusions, credit or AI disclosure are allowed only when checked and logged clause by clause; **Apache-2.0 / MIT / CC0** models stay as zero-condition fallbacks. Non-commercial or research licences (FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS / ChatTTS, MusicGen) are banned.
2. **Gate 2 — quality and output**: among models that pass, pick the best picture, stability and control.
3. **Gate 3 — fit and reputation at equal quality**: compare pipeline fit, community reputation and fewer conditions; write every conditional clause into `license-ledger.csv` with link, verification date and applicable entity.

**What the sample used** (all recorded): Qwen-Image 2512 (Apache-2.0) for images, LTX-2.5 (conditional free commercial: under US$10M combined annual revenue, no direct competition, AI disclosure — no regional exclusion) for video, Qwen3-TTS 0.6B CustomVoice (Apache-2.0) for narration, ACE-Step 1.5 turbo (MIT) for the score, numpy/scipy self-made ambience and effects, faster-whisper small (MIT) for ASR, LXGW WenKai Medium (OFL 1.1) for subtitles. **For a zero-condition new project, switch video to Wan 2.2 5B (Apache-2.0); for native dialogue in markets outside the US/EU/UK/Korea and under US$20M revenue, MiniMax H3 is a conditional candidate.**

<figure class="studio-figure" data-studio-figure="model-matrix">
  <img src="/assets/studio/diagrams/model-matrix-en.svg" alt="Local model matrix: Qwen-Image 2512, LTX-2.5 and Wan 2.2 5B, Qwen3-TTS, ACE-Step 1.5, faster-whisper, plus the banned non-commercial models" width="960" height="460" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Pick models by station: green passes the gate, orange/red are limited or banned <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Model matrix by station

| Station | Primary (sample run) | Licence | Reference measurement | Backup / fallback | Banned |
|---|---|---|---|---|---|
| 04 Keyframes | **Qwen-Image 2512** (T2I, 1280×720 landscape) | Apache-2.0 (zero-condition) | 19 tasks 157.8 s (6.0–20.2 s each), peak 23,678 MiB | Tier B/C: lower resolution or cloud; multi-reference under US$5M revenue may evaluate FLUX 3 Klein (conditional) | FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1 |
| 06 Video (sample) | **LTX-2.5** (I2V, 1280×704, 121 frames, 24 fps) | LTX open model licence (conditional free commercial): under US$10M combined revenue; no direct competition; AI disclosure as required | 25 takes 1,566.1 s (58.4–78.2 s each), peak 23,936 MiB | Wan 2.2 5B for zero conditions | Any non-commercial/research video weight |
| 06 Video (zero-condition) | **Wan 2.2 5B** (Apache-2.0) | Apache-2.0 (zero-condition) | Not used in this film; measure on your machine | Tier B first choice at 576p/720p | — |
| 06 Dialogue / lip-sync (allowed markets) | MiniMax H3 (only outside US/EU/UK/Korea, under US$20M revenue) | MiniMax H3 community licence (conditional): excludes US/EU/UK/Korea; visible “Powered by MiniMax H3” credit | Not used in this film (no dialogue, global release); test separately for dialogue routes | Zero-condition alternatives Wan 2.2 S2V-14B / Kandinsky 6.0 | Do not use H3 free terms for releases in US/EU/UK/Korea |
| 01 Story (optional) | Qwen2.5 14B Q4_K_M / 7B Q4_K_M via Ollama | Apache-2.0 | Sample story hand-drafted, **no LLM call** | 7B saves VRAM, 14B steadier | Any non-commercial text weight |
| 05 Narration | **Qwen3-TTS 0.6B CustomVoice** (speaker Uncle_Fu, CPU) | Apache-2.0 | 15 takes 245.9 s (CPU) | Runs on CPU; no GPU needed | F5-TTS / ChatTTS (NC); unauthorised voices |
| 05 Score | **ACE-Step 1.5 turbo** (50 s instrumental, 2 → 1) | MIT | 2 takes 20.3 s, peak 14,600 MiB | Ambience-only is also valid | MusicGen (weights NC) |
| 05 Ambience / effects | numpy + scipy self-made | Project original | 50 s dynamic weather bed + 10 effects | CC0 from res.tvcn.org with proof | Unknown “free pack” sources |
| 05/08 ASR | faster-whisper small (CPU int8) | MIT | 15 takes 27.3 s; final transcribe 3.41 s | QC only, not in film | Unclear ASR weights |
| 08 Subtitle font | LXGW WenKai Medium v1.530 | SIL OFL 1.1 | 5 subtitles + title rendered cleanly | Source Han Sans (OFL) | Commercial fonts without licence |

## Quantisation and VRAM

| Precision | Meaning | Relative VRAM | Note |
|---|---|---|---|
| FP16 / BF16 | 16-bit | 100% (baseline) | Usually too large for 24GB on big models |
| FP8 | 8-bit float | About 50–55% | Supported on RTX 40/50 |
| INT8 | 8-bit integer | About 50% | Wide compatibility |
| NVFP4 | 4-bit + scaling | About 25–30% | Best native support on RTX 40/50; LTX-2.5, Qwen-Image 2512 and Wan 5B use low-bit weights on the reference machine |
| GGUF Q4_K_M | 4-bit quantised LLM | 7B ~5GB; 14B ~9–10GB | Optional text drafting |

Budget from `nvidia-smi` MiB, not the box label: the reference card showed 24,463 MiB, Qwen-Image peaked at 23,678 MiB and LTX-2.5 at 23,936 MiB, leaving only 500–600 MiB. Never keep image and video workflows resident together.

## Worked example: what the sample used and did not use

| Model / tool | Role in The Ferry Lamp | Licence entry | In final film |
|---|---|---|---|
| Qwen-Image 2512 | 5 boards + 10 first frames + 4 q2 reruns (19 tasks) | Apache-2.0 | Yes (10 frames) |
| LTX-2.5 | 10 shots × 2–3 takes = 25 at 1280×704, 10 selected | Community licence: below about US$10M, no direct competition; logged | Yes (10 shots) |
| Qwen3-TTS 0.6B CustomVoice | 5 lines × 3 takes = 15, 5 selected | Apache-2.0 | Yes (5 lines) |
| ACE-Step 1.5 turbo | 2 × 50 s scores, take 1 selected | MIT | Yes (`bgm.wav`) |
| numpy / scipy | 50 s dynamic bed + 10 action effects | Self-made | Yes |
| faster-whisper small | Take and final ASR checks | MIT | No (QC only) |
| LXGW WenKai Medium | Title and 5 subtitles | SIL OFL 1.1 | Yes (burned in) |
| MiniMax H3 | Not used (only outside US/EU/UK/Korea, under US$20M, with credit) | Not in film | Yes, if the project fits those conditions |
| Wan 2.2 5B | Fallback candidate, not enabled | Apache-2.0 | No |
| Qwen2.5 | Optional text, not called | Apache-2.0 | No |

## Acceptance checklist

- [ ] One primary and one backup per model type, with name, version, licence and link
- [ ] No FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS, ChatTTS or MusicGen in a commercial project
- [ ] Free-commercial models pass the gate; zero-condition and conditional kept apart; every revenue/territory/credit/AI-disclosure clause logged
- [ ] LTX-2.5 conditions (revenue, no direct competition, AI disclosure) and no-direct-competition clause recorded; zero-condition projects use Wan 2.2 5B
- [ ] Voice source has a licence or consent record; no unauthorised cloning
- [ ] At least one local measurement recorded (time, peak VRAM), not only reference numbers
- [ ] VRAM budget from real `nvidia-smi` MiB with about 1GB headroom

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| A commercial film used a non-commercial model | Chose by looks, skipped the model card | Check every model on [Licences](/en/studio/stack/licenses/) | Regenerate that station with an Apache-2.0 model; drop old outputs |
| LTX-2.5 treated as unlimited | Read “free commercial” and skipped the cap | Record revenue threshold and no-competition clause | Over the cap or need zero restriction? Switch to Wan 2.2 5B |
| 24GB card OOMs | Image and video workflows resident | Close idle workflows, restart ComfyUI | Lower resolution or use a lower-bit build; log `peak_vram_mib` |
| Narration sounds like a celebrity | Unauthorised reference audio used | Stop and delete those takes | Use a licensed CustomVoice speaker or your own recording |
| Keyframes work singly but fail in batches | Ignoring peak VRAM and task spacing | Queue one task at a time, no concurrency | Use a batch script that logs time and peak VRAM |

## Cost and time

| Item | Reference |
|---|---|
| Tier A full model download | About 120–160GB disk |
| Tier B model download | About 35–40GB disk |
| Sample model licence cost | 0 CNY (LTX-2.5 in-limit; others Apache-2.0 / MIT / OFL / self-made) |
| Total GPU compute | 1,744.2 s ≈ 29.1 min |

## Sources and next step

- Wan 2.2 (Apache-2.0): https://github.com/Wan-Video/Wan2.2
- Qwen-Image (Apache-2.0): https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS (Apache-2.0): https://github.com/QwenLM/Qwen3-TTS
- ACE-Step (MIT): https://github.com/ace-step/ACE-Step
- LTX-Video: https://github.com/Lightricks/LTX-Video

Next: read [Licences](/en/studio/stack/licenses/) clause by clause, or start downloading at [Station 04 Keyframes](/en/studio/keyframes/).