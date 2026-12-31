---
title: "Long-Video & Livestream Recuts: Local AI Video Pipeline (P16)"
summary: "Turn owned long videos, courses or livestream replays into 3-30 vertical clips of 15-45 seconds: local ASR and LLMs propose highlights, humans protect context, then automated vertical recomposition, caption safe areas and covers finish the set."
lang: en
slug: pipeline-repurpose-clips
section: pipelines
type: pipeline
pipeline_id: P16
pipeline_order: 16
pipeline_slug: repurpose-clips
pipeline_group: repurpose
pipeline_status: evidence
premium_stack: "faster-whisper small / Qwen3-ASR 0.6B + Qwen3 14B/8B highlight and hook proposals + FFmpeg/OpenCV vertical tracking and cropping + Qwen-Image 2512 covers + rule-based title templates."
zero_stack: "The entire stack uses permissive tools and models with no video diffusion; covers can be pure SVG/FFmpeg."
budget_stack: "Tier B uses rule-based scoring (chapters, pauses, laughs, keywords) plus human selection without an LLM; tier C uses manual in/out marks and batch FFmpeg cuts."
license_note: "Own the source or hold explicit recut/adaptation rights; on-camera releases and background music must also be cleared. OpenCV and FFmpeg follow their licences; models are Apache-2.0/MIT. Never commercially redistribute unauthorised third-party streams or films."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-29
last_verified: '2026-12-29'
review_due: '2027-06-29'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P16 · LONG-VIDEO & LIVESTREAM RECUTS"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-podcast-interview","ai.pipeline-localization-dubbing"]
---
## Start with the answer (fit and anti-fit): how the long-video & livestream recuts pipeline runs from brief to delivery

Clipping is not cutting an arbitrary 30 seconds. The valuable workflow is: confirm you own or are licensed to recut the source, find highlights by complete semantic units rather than keywords, preserve context, track the subject without cutting faces, then unify subtitles, covers and title rules.

- **Tier A primary (when conditions fit)**: faster-whisper small / Qwen3-ASR 0.6B + Qwen3 14B/8B highlight and hook proposals + FFmpeg/OpenCV vertical tracking and cropping + Qwen-Image 2512 covers + rule-based title templates.
- **Zero-condition fallback**: The entire stack uses permissive tools and models with no video diffusion; covers can be pure SVG/FFmpeg.
- **Tier B / C route**: Tier B uses rule-based scoring (chapters, pauses, laughs, keywords) plus human selection without an LLM; tier C uses manual in/out marks and batch FFmpeg cuts.
- **Licence and market note**: Own the source or hold explicit recut/adaptation rights; on-camera releases and background music must also be cleared. OpenCV and FFmpeg follow their licences; models are Apache-2.0/MIT. Never commercially redistribute unauthorised third-party streams or films.

**Use it for**: owned courses, interviews, livestream replays and podcast video for redistribution. **Do not use it for**: films, sports, paid courses or third-party streams without clipping rights; never distort news or current affairs. **Prerequisite**: clear source copyright and on-camera releases; every clip must be checked against the transcript for context; no clickbait or misrepresentation.

## Five steps to a reviewable first cut

1. Confirm source copyright, on-camera releases, platform reuse rules and target duration/aspect specs; record source checksums.
2. Transcribe with faster-whisper and Qwen3-ASR, human-proof names, then propose highlights by chapter, pauses, emotion and information density.
3. Write a context sentence, hook and conclusion for each candidate; humans reject clips that distort meaning, lack a conclusion or depend on missing setup.
4. Batch rough-cut with FFmpeg, track the subject or crop safely for vertical, wrap captions automatically and keep them clear of platform UI safe zones.
5. Unify cover, title, captions and end card; inspect three frames and audio against the source; export a landscape/vertical comparison sheet and release list.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Long-Video & Livestream Recuts): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Long-Video & Livestream Recuts, if not, go straight to the fallback rather than shipping first and fixing rights later. For Long-Video & Livestream Recuts, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Source rights sheet; platform specs; Qwen3 gap check | Human confirms copyright, portrait, music and target platforms | Landscape clips only; batch template | No recut rights means no work; record source SHA-256 and rights basis |
| 01 Story | Human chapter map; Qwen3 14B/8B highlight proposals | Human defines five highlight types: opinion, conflict, method, story, quote | Rule scoring + human selection | Highlights must stand alone with context; no clickbait or distortion |
| 02 Script | Transcript; title template; Qwen3 | Human writes context sentence, hook and conclusion cards | Qwen3 8B suggests three titles | Titles never exaggerate or invent data; check names and numbers |
| 03 Storyboard | Chapter map; subject track; vertical safe zones | Landscape and vertical shot plan: source frame, subject centring, caption safe area | Animated captions only; fixed medium crop | In/out on full sentences; never cut mid-word or crop heads |
| 04 Keyframes | Qwen-Image 2512; SVG cover templates | Qwen-Image 2512 cover background + fixed typography | Source highlight frame + bold title | Covers never imply scenes that did not happen; no unlicensed celebrity/brand logos |
| 05 Sound | Source audio; FFmpeg loudnorm; faster-whisper | Keep original voice, denoise and normalise loudness; licensed BGM if needed | No BGM, captions only; keep ambience | Never replace or fake original voice; BGM needs commercial rights; unify loudness |
| 06 Shots | FFmpeg; OpenCV; no video diffusion | Source crop + vertical tracker + animated captions + title card | Static background + caption card | No generated fake source shots; no lip changes, fake reactions or testimony |
| 07 Edit | FFmpeg; Kdenlive/Shotcut | Batch rough cuts + human pacing polish + landscape/vertical comparison | Three hand-finished hero clips | Every clip understandable alone; fast pacing never truncates the argument; keep ending |
| 08 Finish | FFmpeg; burned-in or soft subtitles; cover export | 1080x1920 vertical + 16:9 landscape + SRT + cover + title | Vertical-only or landscape-only | Captions in safe area, never over faces; frame rate, bitrate and audio to spec |
| 09 Delivery | Batch naming; CSV manifest; SHA-256 | Source timecode table + clip pack + covers + rights ledger | Release calendar | Link every clip back to source timecode; log human reviewer and AI assistance |

## Worked example and case review: what good looks like

For an 18-minute replay with four chapters: generate 30 candidate windows of 20-45 seconds, score for standalone clarity, conclusion and context, keep eight, then human-select five. Export 1080x1920 vertical and 16:9 source framing, keep captions clear of the bottom 12% platform UI, use one cover template and deliver a title-to-transcript comparison sheet.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Clip travels but comments call it out of context | Only cutting the conflict, dropping setup and conclusion | Keep context sentence and check transcript; add on-screen context or drop the clip | Anything ambiguous gets a context card or is dropped |
| Vertical crop cuts faces or platform UI hides captions | Centre crop without subject tracking | Track subject and lay out to platform safe areas | Reserve bottom 12-15% as no-go and inspect three frames |
| Batch export has wrong characters and drifting timing | Unproofed ASR or mismatched frame rates | Proof a section table before batch export | Unify 25/30 fps and loudness; inspect beginning, middle and end |

## Acceptance checklist

- [ ] Source copyright, portrait and music rights plus platform rules confirmed
- [ ] Every clip keeps complete context; titles match the transcript without exaggeration
- [ ] Vertical subject never cut, captions inside safe areas
- [ ] Original voice preserved; loudness and captions proofed
- [ ] Batch delivers landscape/vertical, SRT, covers and source-timecode sheet
- [ ] All hero clips or at least three sampled clips pass cut and text checks

## Input checklist: five things to gather before you start

- **Idea and script**: for Long-Video & Livestream Recuts, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Long-Video & Livestream Recuts: Local AI Video Pipeline (P16).
- **References and source assets**: for Long-Video & Livestream Recuts, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (The entire stack uses permissive tools and models with no video diffusion; covers can be pure SVG/FFmpeg.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Long-Video & Livestream Recuts, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `repurpose-clips/brief.md`, `repurpose-clips/prompts.csv`, `repurpose-clips/audio/`, `repurpose-clips/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Long-Video & Livestream Recuts, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | faster-whisper small / Qwen3-ASR 0.6B + Qwen3 14B/8B highlight and hook proposals + FFmpeg/OpenCV vertical tracking and cropping + Qwen-Image 2512 covers + rule-based title templates. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | The entire stack uses permissive tools and models with no video diffusion; covers can be pure SVG/FFmpeg. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses rule-based scoring (chapters, pauses, laughs, keywords) plus human selection without an LLM; tier C uses manual in/out marks and batch FFmpeg cuts. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Own the source or hold explicit recut/adaptation rights; on-camera releases and background music must also be cleared. OpenCV and FFmpeg follow their licences; models are Apache-2.0/MIT. Never commercially redistribute unauthorised third-party streams or films.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P16-repurpose-clips-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Long-Video & Livestream Recuts: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P16-repurpose-clips/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- faster-whisper repository: https://github.com/SYSTRAN/faster-whisper
- Qwen3-ASR repository: https://github.com/QwenLM/Qwen3-ASR
- FFmpeg official site: https://ffmpeg.org/
- OpenCV official site: https://opencv.org/
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Long-Video & Livestream Recuts
> Status note: this pipeline now ships a local vertical recut demo (three 28s vertical hook clips with posters/cards, 2026-12-29), upgraded from spec to evidence. Sources are TVCN’s own AI short films (The Ferry Lamp alternate ending and Echo Post Office episodes 1–2), not a 15-minute livestream; no ASR auto-transcription or automatic highlight detection was run.
