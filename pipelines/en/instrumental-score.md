---
title: "Instrumental Score / BGM / LOOP: Local AI Video Pipeline (P23)"
summary: "For music without vocals: score, background beds, sonic idents and looping BGM. One bilingual brief runs through four local models — ACE-Step 1.5 XL Turbo, MiniMax Music 3, ACE Music V1 Flash and Stable Audio 3 Medium — with at least three seeds each, then passes no-vocal checks, loudness normalisation, edge/loop tests and a scored blind comparison."
lang: en
slug: pipeline-instrumental-score
section: pipelines
type: pipeline
pipeline_id: P23
pipeline_order: 23
pipeline_slug: instrumental-score
pipeline_group: live-audio
pipeline_status: evidence
premium_stack: "Four-model blind test on the same brief: ACE-Step 1.5 XL Turbo (MIT, zero-condition, eligible for free packs) + MiniMax Music 3 (conditional) + ACE Music V1 Flash (conditional) + Stable Audio 3 Medium (conditional); the best model per use goes to TVCN's own samples, while only the zero-condition branch feeds CC BY 4.0 free assets."
zero_stack: "ACE-Step 1.5 XL Turbo (MIT) only: 8-step euler/simple, CFG 1, lyrics slot [instrumental], generated locally in ComfyUI; FFmpeg handles loudness, trimming, fades and loop seams."
budget_stack: "Tier B: single-model ACE-Step 1.5 with 2–3 seeds and manual selection, delivering 48k/24-bit WAV plus 320k MP3; Tier C: trim loops from an already licensed BGM library with ffmpeg and skip generation."
license_note: "All four models permit free commercial use under conditions (ACE-Step is MIT with no extra conditions; MiniMax Music 3 / ACE Music V1 Flash / Stable Audio 3 Medium are conditional community licences with revenue thresholds, credit/registration and AI disclosure). Conditional-model output is used only in TVCN's own samples and comparison pages and never enters the CC BY 4.0 free asset packs; TVCN offers no online generation service; never imitate real singers or copyrighted melodies."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-30
last_verified: '2026-12-30'
review_due: '2027-06-30'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 16
level: intermediate
hero_eyebrow: "Pipeline P23 · Instrumental Score / BGM / LOOP"
related: ["ai.studio-voice","ai.pipeline-music-video","ai.pipeline-audiobook-audio-drama"]
---

## 1. Verdict: when to use P23

**Who it is for**: editors, podcasters, course makers, game and stream creators, event-recap and documentary/public-interest filmmakers who need music with no vocals. **What it solves**: turns a vague request such as “a 75-second tech bed that does not fight narration” into a reproducible bilingual brief, four-model candidates, objective checks and a scored blind test. **Typical output**: 5–15s sonic idents, 15–180s BGM, 180–480s ambient chapter beds, 15–30s seamless loops; 48 kHz WAV master (or actual model format transcoded), 320 kbps MP3 preview, cue sheet, model/licence/credit log and blind-test scores.

**Honest status badge**: `evidence from real runs` (all four models are installed, loaded and run locally; the 10-brief × four-model × three-seed benchmark data and public comparison page live at `/models/audio/` and on the AI-site P23 page; actual track quality follows the measured data, with no pre-crowned winner).

**Do not use it for**: lyrics, live singing, rap, spoken word or a specific singer's timbre — use P8 Music Video or P21 Audiobook/Audio Drama instead. Reject imitation of a real singer or an existing song. Do not use it as an online text-to-music service: this pipeline is local static production and teaching only.

## 2. Fit and anti-fit

**Directly linked scenes**: S56 Instrumental-only music / score / BGM / LOOP (lead); S79 Mind / sleep / mindfulness / meditation (music branch); S05 Wedding / graduation / birthday keepsake (music alternative); S07 Kids picture book (chapter-bed alternative); S08 Kids songs / early learning (instrumental backing alternative); S18 Narrative short, S19 Vertical drama, S20 Animation, S21 Documentary, S22 Music video, S23 Audiobook, S54 Prose poem / visual essay, S55 Original song demo, S14 Product ad, S16 Feed ads, S24 Event recap, S35 Tech launch LOOP, S36 Public-interest film, S94 Flagship store sale, S95 New product launch.

**Avoid**: S12 podcast/interview (real dialogue), S15 unboxing review (on-camera voice), S29 multilingual dubbing (voice), S74 health explainer (narration). For a full song with vocals, use P8 and clear lyric, music and voice rights separately.

## 3. Input checklist

- **Required**: purpose (ident / podcast opener / explainer bed / event recap / loop BGM / documentary score / chapter bed), target duration, mood and style (3–5 adjectives), whether seamless looping is required, release scope (TVCN own sample / client commercial / free asset pack).
- **Recommended**: BPM range, key, instrumentation, structure (intro / build / loop / outro), exclusions (no vocals, lyrics, speech, choir, humming, imitation of real singers or existing copyrighted melodies), whether narration needs a midrange pocket.
- **Optional**: existing brand motif, edited picture timeline, narration track (to check the 200 Hz–4 kHz pocket), platform loudness target (default −16 LUFS; short-video platforms may use −14 LUFS).
- **If inputs are missing**: fill the six-cell music brief (use / duration / mood / instruments / structure / exclusions) first; create a 15s still or text storyboard if no picture exists; do not default to LOOP unless looping is actually needed.

## 4. Branch tree

| Branch | Scenes | Duration | Structure | Model routing | Sample |
| --- | --- | --- | --- | --- | --- |
| `sting-opener` | S14, S16, S35, S56, S94 | 5–15s | Motif within 2s, small lift, clean button | Short-structure blind-test winner | B01 brand sting |
| `brand-cue` | S05, S14, S18, S55, S56 | 30–60s | Arc with clear final accent | Commercial finish and sync points | B04 product ad |
| `explainer-bed` | S10, S11, S47, S56 | 60–180s | Low-distraction, steady dynamics, midrange pocket | Low-distraction/editability winner | B03 explainer bed |
| `loop-bgm` | S07, S08, S19, S20, S35, S56 | 15–30s | Same harmonic/rhythmic state at both ends, 8-bar loop | Loop-seam and replay winner | B06 game loop |
| `narrative-score` | S18, S19, S20, S21, S54, S56 | 40–300s | Three-act emotional arc, space, never fights narration | Arc and dynamic-range winner | B05, B10 |
| `chapter-bed` | S23, S79, S56 | 180–480s | No strong melody or pulse, stable long-form | Long-run stability and low fatigue | B09 ambient bed |
| `event-cue` | S24, S57, S58, S59, S90 | 45–90s | Clear beat, sync every 4 bars, energy build | Beat clarity and sync winner | B07 event recap |
| `free-pack-bgm` | M03, M05, M07, M10 | 6–30s | Clean edges, loopable, zero-condition licence | **ACE-Step 1.5 XL Turbo only** | FA09–FA12 companion BGM |

## 5. Ten-station production table

| Station | Input | Local tools / models | Action | Output | Pass criteria | Typical failure & rework |
| --- | --- | --- | --- | --- | --- | --- |
| 00 Initiation | Use, duration, release scope | Human + licence registry | Confirm no-vocal, loop need, whether eligible for free packs; check model licence/credit | One-page brief + model candidate table | Use/duration/exclusions complete; conditional models only for TVCN samples | Running before checking licence: gate first |
| 01 Story/structure | Brief | Human + Qwen3 14B/8B for structure brainstorm only | Write 3-part or 8-bar structure, emotion curve, sync points | Structure sheet (seconds/bars) | Duration matches structure; loop ends in the same state | Vague prose: force second-level timestamps |
| 02 Script/brief | Structure sheet | Human | Write bilingual brief: style, instruments, BPM, key, mix, exclusions | One entry in `briefs.json` | Chinese/English equivalent; explicitly instrumental only / no vocals / no lyrics / no speech | “Epic” without instruments or BPM: rewrite |
| 03 Storyboard/cue | Brief | Human + spreadsheet | Mark section intent (intro/build/peak/outro) and usable edit ranges | Cue sheet | Every section has in/out/use | Whole-track only: must provide edit points |
| 04 Keyframes/params | Brief, model list | ComfyUI workflows | Fix four workflows: ACE-Step 8-step euler; MiniMax 30-step euler cfg1.7; ACE Flash 15-step ab3; Stable Audio 3 Medium 8-step lcm cfg1 | Param and seed sheet | Parameters from official templates or local tests; reproducible | Mixed params crash: return to official defaults |
| 05 Audio generation | Brief, seed | ACE-Step 1.5 XL / MiniMax Music 3 / ACE Music V1 Flash / Stable Audio 3 Medium | At least 3 seeds per model on the same brief; record runtime and files | Candidate FLAC + `runs.json` | Every model has candidates or an honest failure note; seeds fixed | OOM/node errors: run one task at a time, free VRAM, inspect `/history` |
| 06 Candidate screening | Candidate audio | faster-whisper small / ffmpeg / spectrum checks | ASR must find no speech; check duration, peak, clipping, silence, loop seam | `audio-benchmark.json` | ASR reports no speech; no clipping; duration tolerance ±1s short / ±3s long | ASR flags music as speech: listen/check spectrum, mark uncertain, do not ship blindly |
| 07 Editing & looping | Selected candidates | FFmpeg | Trim, 50–300ms fades, 80ms loop crossfade, loudness normalisation | WAV + MP3 + loop version | No edge clicks; loop-seam RMS jump < 0.5 dB; loudness on target | Hard cuts click: crossfade briefly and retest seam |
| 08 Loudness/format | Edited audio | FFmpeg loudnorm, ffprobe | Normalise to target LUFS, true peak ≤ −1 dBTP; 48 kHz WAV master + 320k MP3 preview | Delivery audio | Measured loudness/peak/sample-rate/channels logged | Single-pass loudnorm drifts: two-pass measure then linear normalise |
| 09 Blind test/delivery | Candidates and checks | Static blind-test page + score sheet + licence template | Anonymous A/B/C/D eight-dimension scoring; routing matrix, credits, AI disclosure, archive | Blind-test report + cue sheet + repro pack | Reason for each brief pick; zero conditional output in free packs; page credits complete | Chasing one overall winner: recommend per use instead |

## 6. Models and licences

| Model | Licence | Local status | Revenue/region | Required credit / disclosure | Public scope | Free asset pack |
| --- | --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 XL Turbo (`acestep_v1.5_xl_turbo_bf16.safetensors`) | MIT | Verified locally (ComfyUI run + benchmark) | None | No mandatory model credit; disclose AI generation | Global public, commercial use | **Eligible for CC BY 4.0 free packs** |
| MiniMax Music 3 (`minimax_music3_dit_int8_convrot.safetensors`) | MiniMax-Music3 Community License | Verified locally | Annual revenue < US$20M; no geographic exclusion in the licence text (old plan note corrected) | Prominently show `MiniMax-Music3`; disclose AI generation; hosted generation needs safeguards | TVCN own samples and comparison pages only | Not allowed |
| ACE Music V1 Flash (`ace_music_v1_flash_int8_convrot.safetensors`) | ACE Music v1 Flash Community License | Verified locally | Trailing 12-month revenue < US$500K; notify within 30 days and renegotiate above; no geographic exclusion | Show `ACE Music` linked to `https://acemusic.ai`; AI disclosure; no music-generation-first service/API; no training other models; no real-singer imitation | TVCN own samples and comparison pages only | Not allowed |
| Stable Audio 3 Medium (`stable_audio_3_medium.safetensors`) | Stability AI Community License + Gemma Terms | Verified locally (re-run with Medium on 2026-12-30; 8-step lcm/simple CFG 1) | Annual revenue < US$1M; commercial registration required; no geographic exclusion | Prominently show `Powered by Stability AI`; AI disclosure; T5Gemma encoder subject to Gemma Terms (incl. 3.2 restrictions) | TVCN own samples and comparison pages only; instrumental only | Not allowed |

**Routing rule**: zero-condition free packs use ACE-Step 1.5 XL Turbo only; TVCN's own samples and tutorials run all four models and recommend per use from blind-test data, without a pre-crowned overall winner. **Local verification**: all four checkpoints and nodes loaded and passed a 10-second smoke on 2026-12-29; `local-model-readiness.json` records it. From 2026-12-30 the fixed checkpoint is `stable_audio_3_medium.safetensors` (8-step lcm/simple CFG 1); the 2026-12-29 Medium Base run is archived under `legacy-medium-base-2026-12-29/` as history only.

## 7. Real samples and four-model comparison

- **Matrix**: B01 brand sting 12s, B02 podcast opener 20s, B03 explainer bed 75s, B04 product ad 30s, B05 documentary cue 90s, B06 game loop 30s, B07 event recap 50s, B08 public-good score 60s, B09 long ambient bed 180s, B10 vertical drama tension 40s; three seeds per model per brief (4101 / 5203 / 6307).
- **Checks and scoring**: candidates are transcoded/normalised uniformly, checked with ASR for no speech, duration/peak/clipping/edge silence; scored 0–5 on eight dimensions: musicality, scene fit, mix/production, vocal purity, starts/ends/editability, loop/long stability, technical compliance, licence/release fit.
- **Data and pages**: `generator/v5/audio-benchmark/audio-benchmark.json` (aggregated measured results), `/models/audio/` public comparison page, and the “four-model comparison” module on the P23 page. Each model gets five shortlisted demos across different briefs where scores justify them; ACE-Step's qualifying results also feed the free BGM branch.
- **Boundary**: static listening and teaching only, no online generation; conditional-model sample pages display credits and licence conditions and never enter free packs; any brief/model with vocal leakage or breakdown is recorded as `rejected` with the reason.


<!-- BENCH-RESULTS -->
**Measured results added 2026-12-30 (instrumental four-model: AI multi-dimensional automated checks + rule-based scoring, not a human listening panel)**: ① ACE-Step 1.5 XL Turbo, ② MiniMax Music 3, ③ ACE Music V1 Flash and ④ **Stable Audio 3 Medium** (`stable_audio_3_medium.safetensors`, 8 steps lcm/simple CFG 1) completed B01–B10 = 10 briefs × 3 seeds = 120 runs; the 4th model is not Medium Base — the 2026-12-29 Base run stays archived under `legacy-medium-base-2026-12-29/`. Raw outputs were first logged for peak/clipping, then mastered uniformly with two-pass loudnorm (-14 LUFS for stings/ads/events, -16 LUFS for others, true-peak cap -1.5 dBTP) to 48 kHz/24-bit WAV before analysis and previews; scores use the master.

- **Automated score overview**: ACE-Step 1.5 XL Turbo (avg 4.74, QC pass 30/30, ASR speech flags 0); MiniMax Music 3 (avg 4.48, QC pass 21/30, ASR speech flags 9); ACE Music V1 Flash (avg 4.51, QC pass 30/30, ASR speech flags 0); Stable Audio 3 Medium (avg 4.50, QC pass 30/30, ASR speech flags 0).
- **Top model per brief (compared within the same brief, no overall champion)**: B01 Brand opening sting→ACE-Step 1.5 XL Turbo (4.80); B02 Podcast opener / closer→ACE-Step 1.5 XL Turbo (4.74); B03 Explainer background bed→ACE-Step 1.5 XL Turbo (4.83); B04 Product ad score→ACE-Step 1.5 XL Turbo (4.80); B05 Documentary emotional cue→ACE-Step 1.5 XL Turbo (4.83); B06 Game loop BGM→ACE-Step 1.5 XL Turbo (4.32); B07 Event recap score→ACE-Step 1.5 XL Turbo (4.76); B08 Public-good campaign score→ACE-Step 1.5 XL Turbo (4.73); B09 Audiobook / meditation ambient bed→ACE-Step 1.5 XL Turbo (4.79); B10 Vertical drama tension cue→ACE-Step 1.5 XL Turbo (4.76).
- **Per-brief listening, five shortlisted demos per model, selection matrix and credit templates**: see [/en/models/audio/](/en/models/audio/); per-task metrics in `generator/v5/audio-benchmark/audio-benchmark.json` and `audio-analysis.json`; mastering log `mastering.json`; local anonymous blind console `generator/v5/audio-benchmark/blind-test.html`.
- **Free-pack boundary**: only ACE-Step 1.5 (MIT) output may enter CC BY 4.0 free packs; MiniMax Music 3, ACE Music V1 Flash and Stable Audio 3 Medium outputs appear only in TVCN self-produced samples and this comparison (0 entries in free packs); no online generation service is offered.
<!-- /BENCH-RESULTS -->

## 8. Case study: B03 75-second explainer bed

- **Background**: a micro-lesson needs a 75-second low-distraction bed with narration in the midrange; no strong melody or drum impacts, ready to hand over to the next section.
- **Brief**: B03 in `generator/v5/audio-benchmark/briefs.json`; bilingual, 86 BPM, C major, 4/4, minimal ambient electronic, no dominant lead melody, midrange pocket, loop-friendly.
- **Candidates and parameters**: all four models × three seeds: ACE-Step 8-step euler/simple CFG1, lyrics `[instrumental]`; MiniMax 30-step euler/simple CFG1.7 top_k 50, empty lyrics; ACE Flash 15-step ab3/simple CFG1, empty lyrics; Stable Audio 3 Medium 8-step lcm/simple CFG1, negative includes vocals/singing/speech.
- **Rejections**: raw peak/clipping is logged first; after uniform mastering, obvious vocals/humming, clipping (true peak above −1 dBTP), short duration, muddy low-mids or a lead fighting narration are marked `rejected`; per-track reasons live in `audio-benchmark.json`.
- **Delivery**: each model's top-scoring take for B03 enters the comparison page; TVCN samples follow the use-case recommendation; ACE-Step takes that pass QC may be trimmed to 15–30s clean segments as free BGM candidates for M03/M11 packs after separate QC.
- **Runtime and hardware**: RTX 5090 Laptop 24GB, ComfyUI 0.50.0, serial runs; actual per-task seconds are recorded in `runs.json` `elapsedSec`.
- **Lessons**: avoid “epic/hype” for a bed; write “no dominant lead melody, steady dynamics, midrange pocket for narration”; include humming and vocal chops in the negative; 50–150ms clean fades at both ends make editing easier.

## 9. Failure repair manual

| Symptom | Root cause | Detection | Fix / re-run | When to abandon |
| --- | --- | --- | --- | --- |
| Humming, la-la, speech or vocal chops | Model defaults to songs; empty lyrics do not guarantee instrumental | faster-whisper check + 300–3400 Hz formant inspection + listening/AI review | Prompt instrumental only/no vocals/no lyrics/no speech/no choir/no humming; negative add vocals, singing, speech, choir, humming; else change seed/model | All 3 seeds of a model leak vocals on that brief: drop that model for the brief |
| Muddy low end masking narration | Thick pads, crowded 200–800 Hz | ffmpeg spectrum + test mix with narration | Reduce pad/bass, add “sparse midrange pocket for voice-over”, high-pass 60–80 Hz | Three reruns still muddy: switch to a sparser brief |
| Loudness jumps or clipping | Multi-segment generation without normalisation | ffprobe peak + two-pass loudnorm; check clipped samples | Trim first, two-pass loudnorm to −16 LUFS, true peak ≤ −1 dBTP; separate WAV master and 320k MP3 | Heavy clipping that cannot be repaired: reject |
| Abrupt start/end cut | No boundary margin in generation | Inspect first/last 100ms waveform | Trim anomaly, add 50–300ms fade in/out | Both ends cut beyond repair: rerun |
| Loop seam drops a beat/jumps | Start/end harmonic or rhythmic states differ | Check first/last 100ms RMS/waveform; play loop 3 times | Prompt 8-bar loop; 80ms crossfade; trim to same beat where possible | Two trims still fail: ship regular BGM only, not a LOOP |
| Long cue drifts/loses focus late | Limits of long-form generation stability | Inspect energy/theme every 30s; ASR no speech | Keep first 60–120s stable section, or generate sections and crossfade | Late section clearly breaks down: ship short version only |
| Output shorter than requested | Model max length or early stop | Compare ffprobe duration with request | Shorten target within model limit; document actual duration, not requested | >20% short: rerun |
| Wrong style (too hype/sweet/noisy) | Vague prompt, missing instruments/use | Compare against brief line by line | Rewrite with instruments+BPM+key+structure; negative add drums/lead melody etc. | Two rounds still off: change model or rewrite brief |
| Conditional output leaks into free pack | No source-model filter | Run `audit-model-license` and `audit-free-assets` | Free packs accept ACE-Step only; remove and document, roll back pack | Any leakage: roll back pack and rerun audit immediately |
| Missing credit/licence | Omitted on release page | Check four-model licence table item by item | MiniMax shows `MiniMax-Music3`; ACE Flash shows `ACE Music` linked; Stable shows `Powered by Stability AI`; all disclose AI generation | Do not publish that model's sample until fixed |

## 10. Acceptance checklist

**Must pass**: four models registered with honest readiness; no vocals (empty ASR + spectrum/listening review); measured duration on target (±1s short, ±3s long); peak ≤ −1 dBTP, no clipping, loudness on target; clean edges (loop seam first/last 100ms passes); no copyrighted melody or real-singer imitation; model credits, licence and AI disclosure in page/metadata; zero conditional output in free packs; every selected blind-test track has eight scores and a reason.
**Optional polish**: stereo width, stem-like structure, extra 9:16 visualiser, multilingual cue sheet, mood variants. **AI multidimensional review**: coverage, licence, no-vocal and links/performance are automated by `verify:full`; listening is an AI walkthrough, not a human listening panel, and pages say so.

## 11. Templates and reproduction pack

- `generator/v5/audio-benchmark/briefs.json`: ten bilingual briefs, shared negative prompt, four-model parameters and seeds;
- `generator/v5/audio-benchmark/run-benchmark.mjs`: ComfyUI batch generator with resumable run log;
- `generator/v5/audio-benchmark/run-benchmark.mjs` (four-model ComfyUI runs with resume), `master_audio.py` (raw peak logging + two-pass loudnorm mastering), `analyze_audio.py` (ffprobe/ebur128/spectral/ASR/8-dim rule scoring), `build-audio-pages.mjs` (public comparison page, previews and local blind console);
- Repro pack `content/local-ai-video-production/pipelines/repro/instrumental-score/`: README, brief template, four ComfyUI workflows, cue-sheet template, licence/credit templates and checklist;
- Reuse: replace use/duration/BPM/instruments in the brief; model weights and output audio are not committed to Git — only hashes and Release manifests are logged.

## 12. Related assets and next steps

- Free asset use cases: M03 knowledge & courses, M05 audiobook & meditation, M07 repurposing, M10 health & lifestyle (ACE-Step zero-condition branch only; actual pack status follows the asset site).
- Downstream pipelines: P8 Music Video (sung songs), P21 Audiobook/Audio Drama (chapter + bed), P9 Knowledge & Tutorials (background bed), P18 Event Recaps.
- Next: open `/en/models/audio/` for the four-model comparison and credits; view `/en/finder/s56/`; open `/en/formats/instrumental-score/`; download the repro pack, run the 12-second B01 smoke first, then your own brief.

## Sources and model licence links

- ACE-Step 1.5 XL Turbo (MIT): <https://github.com/ace-step/ACE-Step>
- MiniMax Music 3 (MiniMax-Music3 Community License): <https://huggingface.co/MiniMaxAI/MiniMax-Music3>
- ACE Music V1 Flash (ACE Music v1 Flash Community License): <https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash> · <https://acemusic.ai>
- Stable Audio 3 Medium (Stability AI Community License + Gemma Terms): <https://huggingface.co/stabilityai/stable-audio-3-medium>
- On-site four-model comparison, per-brief listening and licence registry: [/en/models/audio/](/en/models/audio/); model licence registry: `generator/v5/data/model-license-registry.json`.

> Status note: all four models loaded and passed a 10-second smoke locally on 2026-12-29; the full blind-test and aggregated data are written during this local round, and all durations, loudness, runtimes and scores come from post-generation measurements. This page does not claim human listening panels or native-speaker editorial sign-off.