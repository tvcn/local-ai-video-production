---
title: "Event, Wedding & Performance Highlights: Local AI Video Pipeline (P18)"
summary: "Real multi-camera or phone footage with cleared music becomes a 45-90 second event, wedding or performance highlight: sync and select first, then use AI for transcription, captions, colour and packaging, never to fake the event."
lang: en
slug: pipeline-event-highlight
section: pipelines
type: pipeline
pipeline_id: P18
pipeline_order: 18
pipeline_slug: event-highlight
pipeline_group: repurpose
pipeline_status: evidence
premium_stack: "FFmpeg multicam sync and edit + human selects + Qwen3-ASR captions and interview transcription + Qwen-Image 2512 title cards + ACE-Step 1.5 original score + FFmpeg loudnorm."
zero_stack: "No video generation model: editing, sync, colour, captions and music are all local tools and permissive models."
budget_stack: "Tier B uses single-camera/phone footage with simplified sync and live sound only; tier C delivers a 30-second social vertical with a fixed template."
license_note: "Releases from the venue, performers, guests and guardians of minors are required. Use ACE-Step 1.5 original music or a purchased commercial licence; no uncleared hit songs. AI only handles captions, packaging, original score and assistants, never fake footage or guest testimony."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-29
last_verified: '2026-12-29'
review_due: '2027-06-29'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P18 · EVENT, WEDDING & PERFORMANCE HIGHLIGHTS"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-localization-dubbing","ai.pipeline-local-life-food"]
---
## Start with the answer (fit and anti-fit): how the event, wedding & performance highlights pipeline runs from brief to delivery

The baseline for event highlights is documentary truth. The workflow is not generating scenes; it is aligning timecode, audio and emotion across cameras: lock three to five must-keep moments, shape the rise and release with music and live sound, then unify skin tones, loudness and captions.

- **Tier A primary (when conditions fit)**: FFmpeg multicam sync and edit + human selects + Qwen3-ASR captions and interview transcription + Qwen-Image 2512 title cards + ACE-Step 1.5 original score + FFmpeg loudnorm.
- **Zero-condition fallback**: No video generation model: editing, sync, colour, captions and music are all local tools and permissive models.
- **Tier B / C route**: Tier B uses single-camera/phone footage with simplified sync and live sound only; tier C delivers a 30-second social vertical with a fixed template.
- **Licence and market note**: Releases from the venue, performers, guests and guardians of minors are required. Use ACE-Step 1.5 original music or a purchased commercial licence; no uncleared hit songs. AI only handles captions, packaging, original score and assistants, never fake footage or guest testimony.

**Use it for**: events, weddings, graduations, performances and expos with real multi-camera or phone footage. **Do not use it for**: inventing a real event without footage, filming guests or performances without consent, or uncleared commercial music. **Prerequisite**: every highlight comes from real footage; single-camera projects are labelled honestly; guest/minor portraits and music are cleared.

## Five steps to a reviewable first cut

1. Collect all cameras/phones, audio recorders and release sheets; confirm run of show, must-keep moments and people who cannot be missed.
2. Sync multicam by timecode, clap or waveform; build a selection sheet: opening, people, details, emotional peak and close.
3. Rough-cut with live sound first and shape rhythm by emotion; when music is needed use ACE-Step 1.5 original or a licensed track, kept under the emotion.
4. Check picture, skin tone, shake and clipping shot by shot; denoise, stabilise and unify LUT as needed; transcribe speeches with Qwen3-ASR then human-proof.
5. Export landscape and/or vertical master, check guest privacy, captions, loudness and end card, and package the asset list, licences and QC.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Event, Wedding & Performance Highlights): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Event, Wedding & Performance Highlights, if not, go straight to the fallback rather than shipping first and fixing rights later. For Event, Wedding & Performance Highlights, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Run of show; camera/audio list; release sheet | Human confirms schedule, must-keep moments, portrait and music rights | Single-camera edit; live-sound only | Never capture or share private moments without consent; no AI faked event shots |
| 01 Story | Human emotion line; run of show; Qwen3 8B gap check | Five beats: opening, people, details, peak, close | Chronological documentary cut | Real emotion first; do not invent segments; label single-camera |
| 02 Script | Speech/interview transcript; Qwen3-ASR; human proof | Live sound plus captions/title cards; no fake narration | Music + live sound, no narration | Never speak for guests; quote speeches with context |
| 03 Storyboard | Multicam sync map; selection sheet; Qwen3 8B | Shot list by must-keep moment: master, close-up, reaction, detail | Single camera 8-12 shots in time order | Fix sync before editing; every key person gets one clear shot |
| 04 Keyframes | Real footage; Qwen-Image 2512 title cards | Real footage leads; Qwen-Image 2512 title cards | Solid title cards + live captions | No AI replacement for people or venue; never fake organisers or stars |
| 05 Sound | Live sound; FFmpeg denoise/loudnorm; ACE-Step 1.5; Qwen3-ASR | Live sound leads + original/licensed music; proofed speech captions | Live sound only; mono interview | Music never buries speeches; no uncleared hits; unified loudness |
| 06 Shots | No video diffusion; FFmpeg/Blender/colour tools | Real edit + stabilise/colour + light animated captions | Fixed template quick cut | Never generate fake event shots; no face swap or fake guests |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; beat analysis assist | Cut by emotion and beat; 45-90 second highlight | 60-second cut; vertical reframe | Keep natural live-sound breathing; never cut mid-sentence in a speech |
| 08 Finish | FFmpeg loudnorm; captions; colour LUT | 16:9 landscape master + 9:16 vertical; proofed captions | Vertical social cut only | Unify skin tones; remove clipping/black frames/soft shots; filenames carry date-venue-version |
| 09 Delivery | Asset list; licence ledger; SHA-256; QC sheet | Film, vertical, captions, cover, music licence, guest portrait list | BTS asset pack | Review minors/private shots before release; log music and model licences |

## Worked example and case review: what good looks like

For a three-hour wedding with two cameras and one wireless mic: sync by clap and lock five must-keep moments (entrance, vows, rings, embrace, applause). Cut a 75-second live-sound version, then add 90 BPM original score via ACE-Step 1.5. Reframe vertical around the subject; proof names and titles in vow captions with Qwen3-ASR; swap unauthorised guest close-ups for backs or soft focus.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Multicam audio drifts half a second | Manual picture alignment without waveform/timecode | Use clap or waveform as sync sample and verify whole clip | Check lips and applause at every cut before export |
| Music is exciting but buries the vows | Wall-to-wall loud music with no live-sound breathing | Mix live sound first; lift music only at transitions/peaks | Drop or mute music under key speeches |
| Hit song gets the film taken down | Commercial music used without clearance | Switch to ACE-Step 1.5 original or licensed library | Keep music licence and generation log before release |

## Acceptance checklist

- [ ] Venue, guest, minor and performer releases filed
- [ ] Multicam sync checked across the whole cut
- [ ] All highlights come from real footage, no AI faked scenes
- [ ] Music is original or licensed, no hit-song risk
- [ ] 45-90 second film, balanced live sound/music, correct caption names
- [ ] Landscape/vertical or single-camera label, QC sheet, licence ledger and asset list

## Input checklist: five things to gather before you start

- **Idea and script**: for Event, Wedding & Performance Highlights, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Event, Wedding & Performance Highlights: Local AI Video Pipeline (P18).
- **References and source assets**: for Event, Wedding & Performance Highlights, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (No video generation model: editing, sync, colour, captions and music are all local tools and permissive models.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Event, Wedding & Performance Highlights, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `event-highlight/brief.md`, `event-highlight/prompts.csv`, `event-highlight/audio/`, `event-highlight/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Event, Wedding & Performance Highlights, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | FFmpeg multicam sync and edit + human selects + Qwen3-ASR captions and interview transcription + Qwen-Image 2512 title cards + ACE-Step 1.5 original score + FFmpeg loudnorm. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | No video generation model: editing, sync, colour, captions and music are all local tools and permissive models. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses single-camera/phone footage with simplified sync and live sound only; tier C delivers a 30-second social vertical with a fixed template. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Releases from the venue, performers, guests and guardians of minors are required. Use ACE-Step 1.5 original music or a purchased commercial licence; no uncleared hit songs. AI only handles captions, packaging, original score and assistants, never fake footage or guest testimony.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P18-event-highlight-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Event, Wedding & Performance Highlights: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P18-event-highlight/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- FFmpeg official site: https://ffmpeg.org/
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Qwen3-ASR repository: https://github.com/QwenLM/Qwen3-ASR
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Event, Wedding & Performance Highlights
> Status note: this pipeline now ships a local 48s rain-and-light highlight structure demo (2026-12-29), upgraded from spec to evidence. With no licensed real footage, no wedding people, venue or guests were fabricated; original atmosphere plates, beat cards and original music show the structure. Multicam sync, live audio and a real wedding cut await licensed footage.
