---
title: "Photo Memoir & Family Album: Local AI Video Pipeline (P11)"
summary: "Original pixels first and never redraw a face: build a 2-6 minute wedding, family or growth memoir from real photos, light SeedVR2 restoration, 2.5D album camera moves, restrained narration and cleared music."
lang: en
slug: pipeline-photo-memoir
section: pipelines
type: pipeline
pipeline_id: P11
pipeline_order: 11
pipeline_slug: photo-memoir
pipeline_group: narrative
pipeline_status: evidence
premium_stack: "Original photos + light SeedVR2 restoration + SeedVR2 upscale + BiRefNet cut-outs + FFmpeg 2.5D moves + Qwen3-TTS 0.6B gentle narration + custom ACE-Step 1.5 score."
zero_stack: "FFmpeg 2.5D moves + SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; Wan 2.2 5B only animates curtains, leaves or dust motes in backgrounds."
budget_stack: "Tier B uses SeedVR2 + light SeedVR2 + FFmpeg; tier C builds a photo slideshow with 2D pans and licensed music, no generation at all."
license_note: "SeedVR2 (Apache-2.0), SeedVR2 (BSD-3), BiRefNet (MIT) and ACE-Step 1.5 (MIT) are commercially usable. Music must be original or licensed; TTS uses an approved voice or the subject’s recorded consent. If LTX is used for backgrounds, it needs under US$10M and AI disclosure."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P11 · PHOTO MEMOIR & FAMILY ALBUM"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-documentary-archive","ai.pipeline-motion-graphics-loop"]
---
## Start with the answer (fit and anti-fit): how the photo memoir & family album pipeline runs from brief to delivery

A family memoir has two non-negotiables: people must look like themselves, and the family should feel moved rather than manipulated. The photos are already the stars; generating faces pushes real memory into the uncanny valley. Keep people as original pixels, use FFmpeg/Ken Burns 2.5D moves and light restoration, and let Wan or LTX animate only backgrounds and non-human details.

- **Tier A primary (when conditions fit)**: Original photos + light SeedVR2 restoration + SeedVR2 upscale + BiRefNet cut-outs + FFmpeg 2.5D moves + Qwen3-TTS 0.6B gentle narration + custom ACE-Step 1.5 score.
- **Zero-condition fallback**: FFmpeg 2.5D moves + SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; Wan 2.2 5B only animates curtains, leaves or dust motes in backgrounds.
- **Tier B / C route**: Tier B uses SeedVR2 + light SeedVR2 + FFmpeg; tier C builds a photo slideshow with 2D pans and licensed music, no generation at all.
- **Licence and market note**: SeedVR2 (Apache-2.0), SeedVR2 (BSD-3), BiRefNet (MIT) and ACE-Step 1.5 (MIT) are commercially usable. Music must be original or licensed; TTS uses an approved voice or the subject’s recorded consent. If LTX is used for backgrounds, it needs under US$10M and AI disclosure.

**Use it for**: wedding replays, family anniversaries, growth diaries, graduation or retirement tributes and memorial pieces. **Do not use it for**: AI face-swapping blurry photos into strangers, making tributes from friends’ photos without permission, or using public figures or client private photos. **Prerequisite**: check consent and privacy for every identifiable person, be extra careful with children, and never overwrite originals.

## Five steps to a reviewable first cut

1. Confirm relationships and timeline, then audit photo consent and privacy: who is in each image, whether they agreed, how children and deceased relatives are handled.
2. Choose 10-20 pivotal photos and order them as starting point, three to five life milestones, present reflection and a message forward. State why each photo is here.
3. Write restrained narration or use captions only. Check names, dates and places character by character, and clear music rights or commission an ACE-Step 1.5 score.
4. Back up originals read-only. Use light SeedVR2 restoration, SeedVR2 upscale and BiRefNet cut-outs for layouts; move photos with 2.5D pans and zooms only, never generated faces.
5. Hold each photo 2.5-5 seconds and longer for key moments. Lock 1080p or 4K and loudness, deliver originals, restored copies and the film, and have family verify names and order.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Photo Memoir & Family Album): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Photo Memoir & Family Album, if not, go straight to the fallback rather than shipping first and fixing rights later. For Photo Memoir & Family Album, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual template; Qwen3; photo, music and portrait permission table; licence ledger | Manual brief: relationships + timeline + photo consent and privacy check | Qwen3 8B gap check | Confirm consent and privacy for every identifiable person, especially children or deceased relatives. Clear music rights before editing. |
| 01 Story | Human timeline and emotional line; Qwen3 14B/8B; Qwen2.5 | Human arc: starting point, three to five milestones, present reflection, message to the future | Qwen3 14B alternate copy | Less is more: pick 10-20 key photos instead of dumping hundreds. Every photo must earn its place in the sequence. |
| 02 Script | Narration and caption template; Qwen3; Qwen3-TTS test read | Human restrained narration or captions + TTS test or self-recording | Qwen3 8B polish; CosyVoice 3 English | Private stories avoid invented drama. Check names, dates and places carefully; captions alone are often stronger than narration. |
| 03 Storyboard | Timeline photo node table; Qwen3; Qwen2.5 | Manual node table: photo choice, order, full or detail crop, move type | Qwen3 8B adds caption ideas | Order photos along time and emotion, alternate full image, detail and group shots, and leave room for the music’s pauses. |
| 04 Keyframes | Original photos; SeedVR2; SeedVR2; BiRefNet; Qwen-Image 2512 for backgrounds only | Originals first: light SeedVR2 restoration + SeedVR2 upscale + BiRefNet cut-outs for album layouts | Qwen-Image 2512 only generates paper, desk or blurred backgrounds; never people | Faces must match the real person. Restrict work to denoising, scratch repair, approved light colourisation and upscaling. Keep before-and-after pairs for every restored photo. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; ACE-Step 1.5/XL; Stable Audio 3 (under US$1M); MOSS-SoundEffect; faster-whisper | Qwen3-TTS 0.6B or the subject’s approved voice; custom ACE-Step 1.5 score; soft MOSS ambience | VoxCPM2; CosyVoice 3 English; Stable Audio 3 under US$1M and registered; licensed songs | Music serves memory without burying narration. Keep page-turn and breeze effects subtle and clear music rights before the cut begins. |
| 06 Shot generation | FFmpeg 2.5D parallax and Ken Burns; Wan 2.2 5B very light motion; LTX-2.5 background atmosphere; Kandinsky 6.0 not preferred | FFmpeg 2.5D album moves for 100 percent fidelity; Wan 2.2 5B only for backgrounds or objects | LTX-2.5 tier A for non-human atmosphere | The bottom line is likeness. Wan or LTX may animate curtains, leaves or dust motes only; people stay original pixels and face generation or face swap is forbidden. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Blender optional for 3D page turns | FFmpeg/Kdenlive photo timeline cut to music | Blender 3D album page turns | Hold each photo 2.5-5 seconds and longer for key shots. Avoid constant zooming; keep titles and dates sparse and let the sequence breathe. |
| 08 Finish | faster-whisper; FFmpeg loudnorm; Inkscape titles and dates; OFL fonts | FFmpeg subtitles and dates + loudness; 1080p or optional 4K | Single-photo SeedVR2 restoration; alternate versions | Never stretch or deform a photo. Names and dates must be exact, old photos carry a restoration note and music rights stay in the ledger. |
| 09 Delivery | Archive script; originals, restored copies and film as three sets; licence ledger; decision-log | Six deliverables + read-only original backup + restored copies + photo consent table + project files | Print or vertical share versions | Originals are never overwritten; restoration writes new files only. Family verifies names and order before delivery, and a deletion or privacy-withdrawal path must work. |

## Worked example and case review: what good looks like

Example: a four-minute family album spanning 30 years, opening on a 1988 black-and-white group photo and passing through graduation, a wedding, a birth and a move before returning to today’s family portrait. Eighteen photos average four seconds each. Six old prints are denoised, de-scratched and upscaled 2x; a daughter records nine narration lines; ACE-Step 1.5 writes one piano cue with gentle fades. Deliver 18 originals, six restored copies and the final MP4.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Relatives say that does not look like us or like Mum | Generative redrawing of faces or heavy beautification | Drop the generated version and return to originals with light restoration | Use 2.5D moves only so original pixels survive |
| Photos look stretched or the sequence makes no sense | Forcing every image into 16:9 without a timeline review | Preserve aspect ratios with mattes or album layouts | Have the family check order, names and dates page by page |
| The music manipulates or has unclear rights | Using a random tear-jerking track from the internet | Replace it with original ACE-Step 1.5 or cleared music | Lower it 3-6 dB and let the photos carry the emotion |

## Acceptance checklist

- [ ] Originals backed up read-only and never overwritten
- [ ] All faces preserved from source pixels with no AI redraw or face swap
- [ ] Names, dates, places and order confirmed by family
- [ ] Photo ratios preserved and restoration shown before and after
- [ ] Music and voice rights clear and narration avoids forced sentimentality
- [ ] Deliver originals, restored copies, film and photo consent log

## Input checklist: five things to gather before you start

- **Idea and script**: for Photo Memoir & Family Album, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Photo Memoir & Family Album: Local AI Video Pipeline (P11).
- **References and source assets**: for Photo Memoir & Family Album, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (FFmpeg 2.5D moves + SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; Wan 2.2 5B only animates curtains, leaves or dust motes in backgroun) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Photo Memoir & Family Album, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `photo-memoir/brief.md`, `photo-memoir/prompts.csv`, `photo-memoir/audio/`, `photo-memoir/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Photo Memoir & Family Album, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Original photos + light SeedVR2 restoration + SeedVR2 upscale + BiRefNet cut-outs + FFmpeg 2.5D moves + Qwen3-TTS 0.6B gentle narration + custom ACE-Step 1.5 score. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | FFmpeg 2.5D moves + SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; Wan 2.2 5B only animates curtains, leaves or dust motes in backgrounds. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses SeedVR2 + light SeedVR2 + FFmpeg; tier C builds a photo slideshow with 2D pans and licensed music, no generation at all. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: SeedVR2 (Apache-2.0), SeedVR2 (BSD-3), BiRefNet (MIT) and ACE-Step 1.5 (MIT) are commercially usable. Music must be original or licensed; TTS uses an approved voice or the subject’s recorded consent. If LTX is used for backgrounds, it needs under US$10M and AI disclosure.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P11-photo-memoir-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Photo Memoir & Family Album: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P11-photo-memoir/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- SeedVR2 project: https://github.com/ByteDance-Seed/SeedVR
- SeedVR2 repository: https://github.com/xinntao/SeedVR2
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Photo Memoir & Family Album
> Status note (Photo Memoir & Family Album): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
