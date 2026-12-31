---
title: "Narrative Short Film: Local AI Video Pipeline (P0 Baseline)"
summary: "The validated 50-second landscape baseline The Ferry Lamp: a three-act story, ten five-second shots, five narration lines and no dialogue, documented station by station with candidates, primary picks, licence-safe fallbacks and acceptance checks."
lang: en
slug: pipeline-narrative-short
section: pipelines
type: pipeline
pipeline_id: P0
pipeline_order: 0
pipeline_slug: narrative-short
pipeline_group: narrative
pipeline_status: baseline
premium_stack: "LTX-2.5 (tier A, under US$10M) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 (MIT) + FFmpeg."
zero_stack: "Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg; zero extra licence conditions end to end."
budget_stack: "Tier B swaps LTX for Wan 2.2 5B at 720p; tier C uses licensed stills or stock plates, FFmpeg moves, local voice and editing."
license_note: "The baseline logs LTX-2.5 conditional terms (combined annual revenue under US$10M, no direct competition, AI disclosure as required); Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and faster-whisper carry no extra conditions. MiniMax H3 is the same-scene A/B and native-ambience alternate rather than the lead, because this film is visual narration with no lip-sync dialogue."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-28"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P0 · NARRATIVE SHORT FILM"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-scenery-atmosphere"]
---
## Start with the answer (fit and anti-fit): how the narrative short film pipeline runs from brief to delivery

A narrative short succeeds or fails on continuity, not on one flashy frame: the character must hold, the light must carry, the narration must leave room, and cuts must land on action. This pipeline uses the reference-machine run of The Ferry Lamp (50 s, 1920x1080, 24 fps, ten shots) as its baseline.

- **Tier A primary (when conditions fit)**: LTX-2.5 (tier A, under US$10M) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 (MIT) + FFmpeg.
- **Zero-condition fallback**: Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg; zero extra licence conditions end to end.
- **Tier B / C route**: Tier B swaps LTX for Wan 2.2 5B at 720p; tier C uses licensed stills or stock plates, FFmpeg moves, local voice and editing.
- **Licence and market note**: The baseline logs LTX-2.5 conditional terms (combined annual revenue under US$10M, no direct competition, AI disclosure as required); Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and faster-whisper carry no extra conditions. MiniMax H3 is the same-scene A/B and native-ambience alternate rather than the lead, because this film is visual narration with no lip-sync dialogue.

**Use it for**: 1–3 minute single-protagonist stories with few locations, carried by atmosphere and narration. **Do not use it for**: dialogue-heavy lip-sync scenes (go to P4/P5) or factual archives and client testimony (go to P2/P10). **Prerequisite**: LTX-2.5 requires annual revenue under US$10M, no direct competition and AI disclosure; if that does not fit, switch to the zero-condition stack.

## Five steps to a reviewable first cut

1. Write down the 50-second spec and delivery list (16:9, 1920x1080, 24 fps, ten shots, five narration lines, no dialogue), plus the publisher revenue tier and AI-disclosure plan.
2. Draft the three-act beats before the five narration lines. Test-read each line with TTS and trim it under five seconds; rewrite anything that sounds written.
3. Lock ten five-second shots in timeline.json, then produce five character/location boards and ten first frames. Do not change the character bible mid-generation.
4. Finish narration, score, ambience bed and ten effects first, and verify narration with ASR before shot generation. Collect at least two takes per shot, inspect three frames, log the reject rate.
5. Hard-cut a 50.000-second edit, run two-pass loudnorm, proofread every subtitle line, pass the seven QC checks, then package the six deliverables and licence ledger.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Narrative Short Film): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Narrative Short Film, if not, go straight to the fallback rather than shipping first and fixing rights later. For Narrative Short Film, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual brief template; Qwen3/Qwen2.5 for gap checks; hardware and licence sheets | Manual brief + 50 s spec | Qwen3 8B gap check | The 50 s / 10-shot / no-dialogue / five-line spec is already proven. Confirm revenue under US$10M, AI disclosure and fallback before buying any model. |
| 01 Story | Human three-act beats; Qwen3 14B/8B; Qwen2.5 7B | Human three-act beats: setup, resistance, aftertaste | Qwen3 8B offers three alternative beat sheets | Story rhythm is the real risk; an LLM is only a sparring partner. Read each beat aloud before locking the script. |
| 02 Script | Script template; Qwen3; Qwen3-TTS test read | Human-locked script + Qwen3-TTS 0.6B test read | Qwen3 14B polishes narration | Every narration line must fit inside five seconds. Keep the tested wording instead of polishing it back over length. |
| 03 Storyboard | Manual shot list and timeline; Qwen3; Qwen2.5 | Ten shots x 5 s in timeline.json | Qwen3 8B sharpens shot descriptions | Each row names framing, camera, motion and first frame. Verify the sum is exactly 50.000 s and cut points land on actions. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; Z-Image Turbo; FLUX 3 Klein (under US$5M); MOSS-Image | Qwen-Image 2512: five boards + ten first frames | Z-Image Turbo drafts; Qwen-Image-Edit 2511 fixes local details | Proven Apache-2.0 stack with strong realistic faces and Chinese semantic control. Do not add FLUX 3 unless multi-reference or VRAM limits demand it. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; CosyVoice 3; ACE-Step 1.5; MOSS-SoundEffect; numpy/scipy; faster-whisper | Qwen3-TTS 0.6B narration; ACE-Step 1.5 (MIT) score; ten synthesised effects; faster-whisper small | Qwen3-TTS 0.6B for expression; VoxCPM2 for timbre; MOSS for ambience | Five lines and two 50-second score takes are already validated on the reference machine. Keep effects procedural and verify narration with ASR. |
| 06 Shot generation | LTX-2.5; Wan 2.2 5B; Kandinsky 6.0; HunyuanVideo 1.5; LongCat-Video; MiniMax H3 for dialogue | LTX-2.5 on tier A, under US$10M, 2-3 takes per shot | Wan 2.2 5B zero-condition/tier B; Kandinsky 6.0 MIT with audio | The film is carried by light, weather and continuity, not dialogue. LTX leads on those traits; H3 adds regional, attribution and hardware burden for no benefit here. |
| 07 Edit | FFmpeg + timeline script; Kdenlive; Shotcut; Blender; Resolve optional | FFmpeg deterministic cut driven by timeline.json | Kdenlive for manual polish | The baseline edits ten good takes into a 50.000 s cut in 14.4 s. Keep the edit reproducible from one timeline file; avoid proprietary dependencies in the core path. |
| 08 Finish | faster-whisper + human subtitle pass; FFmpeg two-pass loudnorm; SeedVR2/SeedVR2 optional; OFL fonts | FFmpeg two-pass loudnorm near -14 LUFS, SRT, 1080p at 24 fps | SeedVR2 light restoration on tier A | Subtitles are proofread line by line, never trusted straight from ASR. The baseline hit -14.23 LUFS and 7/7 QC without frame interpolation. |
| 09 Delivery | Archive script; licence ledger; decision log; SHA-256 manifest | Six deliverables + licence ledger + cost log + decision-log.csv | Bilingual subtitle edition | Preserve the LTX-2.5 conditional record and AI disclosure in the pack. Any later model upgrade triggers a fresh single-shot test and a new ledger entry. |

## Worked example and case review: what good looks like

Baseline case: The Ferry Lamp ran all ten stations on a 24 GB laptop GPU. Keyframes took 19 jobs and 157.8 s at a 23,678 MiB peak; LTX-2.5 rendered 25 takes in 1,566.1 s at a 23,936 MiB peak. The final film measured 50.000 s at -14.23 LUFS with 7/7 QC passed. When an early frame for S03 made the ferryman look too young, it was regenerated instead of pushed into video.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| The protagonist changes face every shot | No character board; jumping straight to image-to-video | Create five fixed character/wardrobe/location boards | Check every first frame against the board before station 06 |
| Narration overruns or sounds rushed | Writing to page length without a TTS test read | Cut words to the five-second cap and re-record | Write narration duration into the timeline before editing |
| Final looks dark or turns noisy after upload | Single-pass loudness or an unchecked high-bitrate master | Mix to a -14 LUFS reference with two-pass loudnorm | Run black-frame, frozen-frame and loudness QC before export |

## Acceptance checklist

- [ ] Ten shots total exactly 50.000 seconds
- [ ] Character, wardrobe and props stay consistent across all ten shots
- [ ] All five narration lines pass an ASR check
- [ ] Final mix sits near -14 LUFS with no clipping, black frames or frozen frames
- [ ] Licence ledger records LTX-2.5 conditions, AI disclosure and a fallback path
- [ ] Delivery pack includes final.mp4, SRT, cover, QC report, ledger and project files

## Input checklist: five things to gather before you start

- **Idea and script**: for Narrative Short Film, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Narrative Short Film: Local AI Video Pipeline (P0 Baseline).
- **References and source assets**: for Narrative Short Film, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg; zero extra licence conditions end to end.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Narrative Short Film, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `narrative-short/brief.md`, `narrative-short/prompts.csv`, `narrative-short/audio/`, `narrative-short/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Narrative Short Film, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | LTX-2.5 (tier A, under US$10M) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 (MIT) + FFmpeg. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + FFmpeg; zero extra licence conditions end to end. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B swaps LTX for Wan 2.2 5B at 720p; tier C uses licensed stills or stock plates, FFmpeg moves, local voice and editing. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: The baseline logs LTX-2.5 conditional terms (combined annual revenue under US$10M, no direct competition, AI disclosure as required); Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and faster-whisper carry no extra conditions. MiniMax H3 is the same-scene A/B and native-ambience alternate rather than the lead, because this film is visual narration with no lip-sync dialogue.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P0-narrative-short-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Narrative Short Film: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P0-narrative-short/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- LTX-2.5 licence: https://ltx.io/model/license
- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Narrative Short Film
> Status note: this page is based on the full reference-machine run (RTX 5090 Laptop 24 GB, 2026-12-27); measured figures come from the Studio run log. Re-test and update last_verified whenever models or licences change.
