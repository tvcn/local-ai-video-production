---
title: "Multilingual Dubbing & Localisation: Local AI Video Pipeline (P17)"
summary: "Turn owned films into multilingual subtitles, dubbing tracks and optional lip-sync versions: terminology, timing, cultural adaptation, TTS dubbing and market-licence checks in one route, promising only languages actually tested."
lang: en
slug: pipeline-localization-dubbing
section: pipelines
type: pipeline
pipeline_id: P17
pipeline_order: 17
pipeline_slug: localization-dubbing
pipeline_group: repurpose
pipeline_status: evidence
premium_stack: "Qwen3 14B/8B translation with glossary constraints + Qwen3-ForcedAligner 0.6B timing alignment + Qwen3-TTS 0.6B/1.7B (ready voices) with CosyVoice 3/VoxCPM2 alternatives + faster-whisper/Qwen3-ASR back-check + FFmpeg."
zero_stack: "All components are Apache-2.0/MIT or commercial-use tools; lip-sync ships only when a licensed, ready model is confirmed, otherwise it is not promised."
budget_stack: "Tier B delivers multilingual subtitles plus proofed script only; tier C delivers translated text/subtitles with no dubbing or lip-sync."
license_note: "Source video, script, on-camera and voice rights must cover localisation and redistribution. Synthetic dubbing must not imitate real voices. Regional-excluded models such as H3 can be used for lip-sync only in permitted markets with clearance and never enter the global asset library."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-29
last_verified: '2026-12-29'
review_due: '2027-06-29'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P17 · MULTILINGUAL DUBBING & LOCALISATION"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-repurpose-clips","ai.pipeline-event-highlight"]
---
## Start with the answer (fit and anti-fit): how the multilingual dubbing & localisation pipeline runs from brief to delivery

Localisation is not pasting subtitles into a translator. Confirm source and voice rights first, then work in three layers: subtitles keep terminology consistent, dubbing rewrites to the picture timing, and lip-sync needs extra authorisation and real tests. Never claim every language works.

- **Tier A primary (when conditions fit)**: Qwen3 14B/8B translation with glossary constraints + Qwen3-ForcedAligner 0.6B timing alignment + Qwen3-TTS 0.6B/1.7B (ready voices) with CosyVoice 3/VoxCPM2 alternatives + faster-whisper/Qwen3-ASR back-check + FFmpeg.
- **Zero-condition fallback**: All components are Apache-2.0/MIT or commercial-use tools; lip-sync ships only when a licensed, ready model is confirmed, otherwise it is not promised.
- **Tier B / C route**: Tier B delivers multilingual subtitles plus proofed script only; tier C delivers translated text/subtitles with no dubbing or lip-sync.
- **Licence and market note**: Source video, script, on-camera and voice rights must cover localisation and redistribution. Synthetic dubbing must not imitate real voices. Regional-excluded models such as H3 can be used for lip-sync only in permitted markets with clearance and never enter the global asset library.

**Use it for**: owned brand films, courses, interviews and product videos into English subtitles/dubbing plus one tested second language. **Do not use it for**: unlicensed films/streams, promising untested lip-sync languages, or passing synthetic dubbing off as the original speaker. **Prerequisite**: source, portrait and voice rights clear; human native review or explicit AI draft label; untested languages marked pending.

## Five steps to a reviewable first cut

1. Fill the localisation brief: source path, languages, platforms, glossary, source/portrait/voice rights and whether lip-sync is required; run a 10-second test for any untested language.
2. Use Qwen3 to translate subtitles against the glossary and timing, flag wordplay, cultural jokes and sensitive lines; human native review or explicit AI draft label.
3. Rewrite for dubbing: adapt to target-language speech rate, check numbers, proper nouns and units, and produce the dubbing script.
4. Synthesise with ready Qwen3-TTS voices or licensed voices, align with Qwen3-ForcedAligner, ASR back-check omissions/pronunciation; test lip-sync separately.
5. Composite multilingual subtitles and audio with FFmpeg, check loudness and reading speed, deliver a language comparison sheet, licence notes and untested-language list.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Multilingual Dubbing & Localisation): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Multilingual Dubbing & Localisation, if not, go straight to the fallback rather than shipping first and fixing rights later. For Multilingual Dubbing & Localisation, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Localisation brief; Qwen3 8B gap check; rights checklist | Human confirms source rights, target languages/markets and glossary | Subtitles only; tested languages only | No lip-sync or voice rights means reject; document model market limits and fallback |
| 01 Story | Human meaning breakdown; Qwen3 14B | Human marks selling points, cultural jokes and taboos; sets rewrite bounds | Qwen3 8B flags ambiguity | Never change facts, prices, safety notes or brand promises; no new claims |
| 02 Script | Transcript; glossary; Qwen3; native review | Machine draft plus human/native review for length and tone | AI draft only with prominent label | Check numbers, names, units and disclaimers; no native-level claim without review |
| 03 Storyboard | Timing sheet; caption width sheet; Qwen3-ForcedAligner | Timestamp, speech rate and caption line width/safe area per line | Subtitle timing only | No cramming long lines into two seconds; captions clear of key action; keep reading time |
| 04 Keyframes | Source frames; Qwen-Image 2512 title cards | Licensed source frames; title/data cards where needed | Subtitles on black cards | Never redraw brand logos; label any AI replacement frames |
| 05 Sound | Qwen3-TTS 0.6B/1.7B; CosyVoice 3; VoxCPM2; faster-whisper back-check | Ready voices + line-by-line synthesis + ASR back-check | Licensed human re-record; original audio with subtitles | No cloning real voices without consent; label synthetic tracks; keep character voice consistent |
| 06 Shots | No generation; lip-sync only if a ready licensed model exists | Source picture + subtitle/audio replacement | Ship without lip-sync | Check readiness and release market for lip-sync models; no claim if untested |
| 07 Edit | FFmpeg; multi-version subtitle/audio compositing | Chinese, English and one tested third language, frame-aligned | Subtitles only | Rewrite rather than speed-up to distortion; keep legal music/SFX beds |
| 08 Finish | FFmpeg multitrack; loudnorm; SRT/VTT | Per-language subtitle files + mix tracks + optional video | Subtitle pack + dubbing script | Check target loudness, caption line count, encoding and platform compatibility |
| 09 Delivery | Language sheet; licence ledger; SHA-256 | Source/script/voice/subtitle versions, QC and untested list | Living glossary | Attach AI-synthesis labels and review status; never overstate language coverage |

## Worked example and case review: what good looks like

For a 45-second owned interview: deliver English subtitles (one native review round), then an English synthetic narration version with ready Qwen3-TTS voice clearly labelled AI narration while keeping the original guest audio separately. If lip-sync is requested, test five seconds first and verify model readiness and regional licences; if it fails, deliver subtitles plus dubbed track only.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Grammar is right but characters sound flat | Literal translation without target speech rhythm or idiom | Rewrite spoken dubbing lines and synthesise per clause | ASR back-check and native blind-listen; rewrite full sentences if needed |
| Subtitles flash too fast to read | Long clauses or unrealistic timecodes | Split or compress captions to target reading speed | Keep meaning and always preserve negations and numbers |
| Lip-sync mouths twitch or voice changes mid-clip | Untested lip model or unstable per-line settings | Run a 5-10 second test and lock voice settings | Drop lip-sync and ship subtitles/dubbing with a clear label |

## Acceptance checklist

- [ ] Source, script, voice and portrait rights plus target-language list clear
- [ ] Subtitles human/native reviewed with zero number/name/disclaimer errors
- [ ] Dubbing frame-aligned, voice-consistent and ASR back-checked
- [ ] Synthetic dubbing and AI lip-sync clearly labelled, never passed off as the original speaker
- [ ] Only tested languages shipped; untested languages marked pending
- [ ] Deliver multilingual SRT/VTT, audio/video tracks, glossary, comparison sheet and licence ledger

## Input checklist: five things to gather before you start

- **Idea and script**: for Multilingual Dubbing & Localisation, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Multilingual Dubbing & Localisation: Local AI Video Pipeline (P17).
- **References and source assets**: for Multilingual Dubbing & Localisation, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (All components are Apache-2.0/MIT or commercial-use tools; lip-sync ships only when a licensed, ready model is confirmed, otherwise it is no) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Multilingual Dubbing & Localisation, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `localization-dubbing/brief.md`, `localization-dubbing/prompts.csv`, `localization-dubbing/audio/`, `localization-dubbing/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Multilingual Dubbing & Localisation, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Qwen3 14B/8B translation with glossary constraints + Qwen3-ForcedAligner 0.6B timing alignment + Qwen3-TTS 0.6B/1.7B (ready voices) with CosyVoice 3/VoxCPM2 alternatives + faster-whisper/Qwen3-ASR back-check + FFmpeg. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | All components are Apache-2.0/MIT or commercial-use tools; lip-sync ships only when a licensed, ready model is confirmed, otherwise it is not promised. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B delivers multilingual subtitles plus proofed script only; tier C delivers translated text/subtitles with no dubbing or lip-sync. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Source video, script, on-camera and voice rights must cover localisation and redistribution. Synthetic dubbing must not imitate real voices. Regional-excluded models such as H3 can be used for lip-sync only in permitted markets with clearance and never enter the global asset library.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P17-localization-dubbing-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Multilingual Dubbing & Localisation: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P17-localization-dubbing/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- Qwen3 repository: https://github.com/QwenLM/Qwen3
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- Qwen3-ForcedAligner: https://github.com/QwenLM/Qwen3-ForcedAligner
- FFmpeg official site: https://ffmpeg.org/
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Multilingual Dubbing & Localisation
> Status note: this pipeline now ships a local English-dub + English-subtitle localisation sample (64s, 2026-12-29), upgraded from spec to evidence. The source is TVCN’s own AI short The Ferry Lamp (alternate ending), with English narration by Qwen3-TTS Aiden. No lip-sync was run; only English is tested and no other language is claimed.
