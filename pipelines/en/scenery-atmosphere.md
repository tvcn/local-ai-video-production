---
title: "Scenery, Atmosphere & Travel: Local AI Video Pipeline (P1)"
summary: "An emotion-led pipeline for 30-90 second scenery and travel films: location anchor boards, four shot families, layered ambience and patient cutting, with clear boundaries for LTX-2.5, Wan 2.2, LongCat and HunyuanVideo."
lang: en
slug: pipeline-scenery-atmosphere
section: pipelines
type: pipeline
pipeline_id: P1
pipeline_order: 1
pipeline_slug: scenery-atmosphere
pipeline_group: visual
pipeline_status: evidence
premium_stack: "LTX-2.5 (tier A, under US$10M) + Qwen-Image 2512 anchor boards + MOSS-SoundEffect or hand-built ambience + optional ACE-Step 1.5."
zero_stack: "Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect or hand-built ambience + ACE-Step 1.5; zero extra conditions throughout."
budget_stack: "Tier B uses Wan 2.2 5B at 720p or HunyuanVideo 1.5 outside Europe/UK/Korea; tier C uses licensed footage or stock plates, FFmpeg moves and ambience mixing."
license_note: "LTX requires under US$10M and AI disclosure; HunyuanVideo 1.5 excludes the EU, UK and South Korea and bans training other models on outputs; Stable Audio 3 needs under US$1M plus registration. MOSS-SoundEffect and ACE-Step 1.5 are the zero-condition defaults."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P1 · SCENERY, ATMOSPHERE & TRAVEL"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-narrative-short","ai.pipeline-brand-corporate"]
---
## Start with the answer (fit and anti-fit): how the scenery, atmosphere & travel pipeline runs from brief to delivery

Scenery films have no dialogue to hide behind: one light jump, weather mismatch or crooked horizon breaks the spell. Lock the location and time of day first, then build space with a few patient shots. Sound carries at least half of the story.

- **Tier A primary (when conditions fit)**: LTX-2.5 (tier A, under US$10M) + Qwen-Image 2512 anchor boards + MOSS-SoundEffect or hand-built ambience + optional ACE-Step 1.5.
- **Zero-condition fallback**: Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect or hand-built ambience + ACE-Step 1.5; zero extra conditions throughout.
- **Tier B / C route**: Tier B uses Wan 2.2 5B at 720p or HunyuanVideo 1.5 outside Europe/UK/Korea; tier C uses licensed footage or stock plates, FFmpeg moves and ambience mixing.
- **Licence and market note**: LTX requires under US$10M and AI disclosure; HunyuanVideo 1.5 excludes the EU, UK and South Korea and bans training other models on outputs; Stable Audio 3 needs under US$1M plus registration. MOSS-SoundEffect and ACE-Step 1.5 are the zero-condition defaults.

**Use it for**: destination impressions, city tone pieces, seasonal or day-to-night mood films and brand landscape B-roll. **Do not use it for**: factual journalism that must prove a real place (go to P10 and label AI shots as illustrative) or presenter-led travel shows (go to P4). Never pass generated frames off as verified footage of a real landmark.

## Five steps to a reviewable first cut

1. Write one emotion line: where, what hour, why it is beautiful. Set aspect ratio, duration and target release regions; skip tourism slogans.
2. Build three to five anchor boards per location to lock terrain, vegetation, light direction and colour temperature. Treat real landmarks as concept illustrations.
3. Split the shot list into establishing wides, spatial mediums, detail close-ups and pure inserts. Record motion direction to avoid repeating same-direction spins.
4. Lay three ambience layers first (bed, near detail, spot sounds) and bring music in only when needed. Check generated shots frame by frame for weather and light continuity.
5. Cut on motion direction and shape matches. Give shots 3-8 seconds to breathe, unify LUT and grain, then export landscape and vertical versions.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Scenery, Atmosphere & Travel): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Scenery, Atmosphere & Travel, if not, go straight to the fallback rather than shipping first and fixing rights later. For Scenery, Atmosphere & Travel, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual template; Qwen3 gap check; hardware and licence sheets | One emotion line + location/hour boards + aspect ratio and duration | Qwen3 8B gap check | Fix the emotion line, target regions and whether real landmarks are shown. Decide LTX under US$10M versus a zero-condition stack before any render. |
| 01 Story | Human emotion arc; Qwen3 14B/8B; Qwen2.5 | Human arc: invitation, spatial or temporal progression, high point, release | Qwen3 8B suggests three alternate arcs | Scenery is an emotion line rather than plot. Write where, when and why it feels beautiful before listing any shots. |
| 02 Script | Narration template; Qwen3; TTS test; narration optional | Usually no narration; two or three quiet prose lines when required | Qwen3 8B polish; Qwen3-TTS 0.6B test read | Leave room for wind and water. Keep narration under each shot length and avoid travel-brochure tone. |
| 03 Storyboard | Manual camera list; Qwen3 prompt polish; Qwen2.5-VL optional reference analysis | Route board + four shot families: wides, mediums, details, pure inserts | Qwen3 8B polish | Keep location, weather and colour temperature continuous across neighbours. Give each shot a clear motion direction and avoid chained same-direction orbits. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; Z-Image Turbo/Base; MOSS-Image; FLUX 3 Klein (under US$5M) | Qwen-Image 2512 location anchor boards, three images per location A/B/C | Z-Image Turbo explores compositions; Qwen-Image-Edit 2511 unifies light | Best realistic texture at Apache-2.0 cost. Hold three to five anchors per scene and label any real landmark as a concept rather than documentary evidence. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; ACE-Step 1.5/XL; Stable Audio 3 (under US$1M); MOSS-SoundEffect; procedural audio | MOSS-SoundEffect + procedural or CC0 layers for wind, water, birds and leaves; optional ACE-Step 1.5 | Stable Audio 3 if under US$1M and registered; ACE-Step XL; Qwen3-TTS 0.6B narration | Ambience is the lead voice: bed, near perspective and spot events. Keep music below ambience and avoid narration unless the cut truly needs it. |
| 06 Shot generation | LTX-2.5; Wan 2.2 5B; Kandinsky 6.0; HunyuanVideo 1.5; LongCat-Video; Ovi | LTX-2.5 on tier A, under US$10M, for light and 4K texture | Wan 2.2 5B zero-condition/tier B; LongCat-Video MIT long takes; Kandinsky 6.0 MIT | Scenery depends on light, motion and spatial coherence. LTX leads the first tier; LongCat is a long-take alternative; Hunyuan only outside Europe, UK and South Korea. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Blender optional | FFmpeg rhythm assembly with match cuts | Kdenlive fine trim | Let shots run 3-8 seconds. Cut on motion direction or shape rather than frequent flashes. Keep one sequence for landscape and one restaged for vertical. |
| 08 Finish | faster-whisper; FFmpeg loudnorm; SeedVR2/SeedVR2; RIFE optional; OFL fonts | LUT and grain, ambience mix, optional narration subtitles, 1080p or 4K | SeedVR2 restoration; RIFE only for a real frame-rate need | Unify colour temperature and horizon. Hold the last frame two seconds to let the emotion settle; inspect water, fire and crowds for texture collapse. |
| 09 Delivery | Archive script; licence ledger; decision-log; SHA-256 manifest | Six deliverables + anchor boards, prompt pack and ambience layer map | Landscape plus vertical editions | Record LTX, Hunyuan or Stable Audio conditions. Separate live and generated shots and keep anchor boards so a series can reuse the same look. |

## Worked example and case review: what good looks like

Example: a 45-second valley-at-dusk film with three location boards and nine shots across four families, averaging five seconds. Ambience has a stream bed, eight leaf-rustle gestures and three bird spot calls. Tier A uses LTX-2.5 for light and 4K texture; tier B renders Wan 2.2 5B at 720p with two takes per shot. Mix around -16 LUFS and let music enter only after 30 seconds.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Adjacent shots jump season or light direction | Every shot was prompted independently with no anchor board | Create a location board and freeze colour temperature and sun direction | Feed the anchor image into every shot generation |
| Water, foliage or crowds melt | Too much motion or interaction for the video model | Reduce motion and use a slow push instead | Inspect three frames; if it still breaks, use a still plate with FFmpeg movement |
| Music turns the film into a tourism ad | Score is too dense or fast and buries ambience | Mix ambience first, then keep music 6-10 dB lower | Drop narration and let wind and water carry the scene |

## Acceptance checklist

- [ ] Every location has an anchor board with consistent colour temperature and weather
- [ ] Adjacent shots avoid repetitive motion or dizzying spins
- [ ] Ambience uses at least three layers and music never buries it
- [ ] Horizons stay level with no flicker or warping
- [ ] Every shot is tagged live or generated; real landmarks are marked concept
- [ ] Landscape and vertical exports delivered with licence notes

## Input checklist: five things to gather before you start

- **Idea and script**: for Scenery, Atmosphere & Travel, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Scenery, Atmosphere & Travel: Local AI Video Pipeline (P1).
- **References and source assets**: for Scenery, Atmosphere & Travel, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect or hand-built ambience + ACE-Step 1.5; zero extra conditions throughout.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Scenery, Atmosphere & Travel, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `scenery-atmosphere/brief.md`, `scenery-atmosphere/prompts.csv`, `scenery-atmosphere/audio/`, `scenery-atmosphere/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Scenery, Atmosphere & Travel, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | LTX-2.5 (tier A, under US$10M) + Qwen-Image 2512 anchor boards + MOSS-SoundEffect or hand-built ambience + optional ACE-Step 1.5. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 5B + Qwen-Image 2512 + MOSS-SoundEffect or hand-built ambience + ACE-Step 1.5; zero extra conditions throughout. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses Wan 2.2 5B at 720p or HunyuanVideo 1.5 outside Europe/UK/Korea; tier C uses licensed footage or stock plates, FFmpeg moves and ambience mixing. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: LTX requires under US$10M and AI disclosure; HunyuanVideo 1.5 excludes the EU, UK and South Korea and bans training other models on outputs; Stable Audio 3 needs under US$1M plus registration. MOSS-SoundEffect and ACE-Step 1.5 are the zero-condition defaults.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P1-scenery-atmosphere-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Scenery, Atmosphere & Travel: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P1-scenery-atmosphere/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- LTX-2.5 licence: https://ltx.io/model/license
- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- HunyuanVideo 1.5 model card: https://huggingface.co/tencent/HunyuanVideo-1.5
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Scenery, Atmosphere & Travel
> Status note (Scenery, Atmosphere & Travel): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
