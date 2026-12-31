---
title: "Kids, Family & Storybook: Local AI Video Pipeline (P6)"
summary: "A gentle, age-appropriate pipeline for 1-3 minute family storybook films: short warm narration, slow storyboards, low-motion Wan 2.2 5B shots, soft sound, bright consistent characters and a parent review sheet."
lang: en
slug: pipeline-kids-storybook
section: pipelines
type: pipeline
pipeline_id: P6
pipeline_order: 6
pipeline_slug: kids-storybook
pipeline_group: family
pipeline_status: evidence
premium_stack: "Wan 2.2 5B low-motion I2V (Apache-2.0) + Qwen-Image 2512 character anchors + Qwen3-TTS 0.6B warm narration + ACE-Step 1.5 light score; optional LTX-2.5 (under US$10M) for atmospheric inserts."
zero_stack: "Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper; Apache-2.0/MIT with zero extra conditions end to end."
budget_stack: "Tier B uses Z-Image Base plus a style LoRA for consistent art and Wan 2.2 5B at 576p/720p; HunyuanVideo 1.5 is an option outside Europe/UK/Korea. Tier C uses still storybook pages, FFmpeg pans, narration and music."
license_note: "Wan 2.2, Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and MOSS-SoundEffect are zero-condition picks. LTX needs under US$10M and AI disclosure; Hunyuan excludes the EU, UK and South Korea. Never use unauthorised cartoon characters, nursery songs or voices."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P6 · KIDS, FAMILY & STORYBOOK"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-vertical-drama","ai.pipeline-animation-comic"]
---
## Start with the answer (fit and anti-fit): how the kids, family & storybook pipeline runs from brief to delivery

Children’s video starts with do no harm: nothing frightening, nothing out of control, nothing copied from someone else’s IP. Visual consistency, small motion and patient shots matter more than spectacle. Wan 2.2 5B low-motion image-to-video is the stable, Apache-2.0 default; LTX is optional for light and atmosphere.

- **Tier A primary (when conditions fit)**: Wan 2.2 5B low-motion I2V (Apache-2.0) + Qwen-Image 2512 character anchors + Qwen3-TTS 0.6B warm narration + ACE-Step 1.5 light score; optional LTX-2.5 (under US$10M) for atmospheric inserts.
- **Zero-condition fallback**: Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper; Apache-2.0/MIT with zero extra conditions end to end.
- **Tier B / C route**: Tier B uses Z-Image Base plus a style LoRA for consistent art and Wan 2.2 5B at 576p/720p; HunyuanVideo 1.5 is an option outside Europe/UK/Korea. Tier C uses still storybook pages, FFmpeg pans, narration and music.
- **Licence and market note**: Wan 2.2, Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and MOSS-SoundEffect are zero-condition picks. LTX needs under US$10M and AI disclosure; Hunyuan excludes the EU, UK and South Korea. Never use unauthorised cartoon characters, nursery songs or voices.

**Use it for**: storybook readings, bedtime stories, family science shorts and preschool or primary classroom films for ages 3-9. **Do not use it for**: frightening imagery, flicker, violent conflict or purchase pressure, unauthorised cartoon IP, or complex acrobatic action (go to P7). **Prerequisite**: set an age band and safety boundary, have a parent or teacher review the cut, and never collect children’s personal data.

## Five steps to a reviewable first cut

1. Set the age band (for example 3-6 or 6-9), a 1-3 minute runtime, one value theme and a no-go list: no violence, horror, flicker or purchase pressure.
2. Write the story as warm opening, small problem, attempt or setback, resolution, then goodnight or value. Keep narration lines under 12-15 Chinese characters and repeat key phrases.
3. Create character and location anchors plus a soft palette. Use slow shots of 4-8 seconds, with one idea per screen.
4. Limit motion to blinking, breathing, tiny head turns and page flips. Choose a warm voice and light score; avoid sudden low-frequency hits or shrill effects.
5. Use gentle dissolves, large short subtitles, and have a parent or teacher complete the review sheet before publishing.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Kids, Family & Storybook): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Kids, Family & Storybook, if not, go straight to the fallback rather than shipping first and fixing rights later. For Kids, Family & Storybook, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual template; Qwen3; child-safety and age-appropriateness checklist; licence table | Manual brief + age band + safety boundary + forbidden IP list | Qwen3 8B gap check | Set the age band first and state what will never appear: violence, horror, flicker or purchase pressure. No unauthorised cartoon IP. |
| 01 Story | Human theme; Qwen3 14B/8B; Qwen2.5 | Human arc: warm opening, small problem, attempt or setback, resolution, value or goodnight | Qwen3 14B alternative bridges | Keep conflict small and understandable, use repeated phrasing, and plant one emotional or learning beat every 20-30 seconds. A parent reads it first. |
| 02 Script | Storybook narration template; Qwen3; Qwen3-TTS test read | Human short narration + repeated lines + character dialogue | Qwen3 8B polish; CosyVoice 3 English test | Keep each line to 12-15 Chinese characters or a short English sentence. No scary words; use onomatopoeia and gentle action, and listen to the TTS pacing. |
| 03 Storyboard | Slow storyboard template; Qwen3; Qwen2.5 | Manual slow board: 4-8 seconds per shot, bright framing, front-facing characters at medium distance | Qwen3 8B polish | One idea per screen. Use soft transitions and avoid sudden push-ins, flashes or spinning cameras. Reserve a clean subtitle area. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; Z-Image Base/Turbo; MOSS-Image; Qwen-Image 2512 design elements | Qwen-Image 2512 character and location anchors + Qwen-Image-Edit 2511 locks expression and palette | Z-Image Base plus style LoRA; MOSS-Image page layout drafts | Round shapes, gentle expressions, soft colour and consistent proportions. Keep one palette across the film; final text is typeset later in an OFL font. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; ACE-Step 1.5; MOSS-SoundEffect or procedural; faster-whisper | Qwen3-TTS 0.6B warm voice; ACE-Step 1.5 light score; MOSS or procedural soft effects | CosyVoice 3 English; VoxCPM2 multilingual; Stable Audio 3 only under US$1M | Slow pace, warm tone, no startling effects. Music stays below narration and the mix avoids scary low end or sharp highs. |
| 06 Shot generation | Wan 2.2 5B; LTX-2.5; Kandinsky 6.0; HunyuanVideo 1.5; MiniMax H3 (ambience/performance alternate) | Wan 2.2 5B I2V low-motion on tier A/B (Apache-2.0) | LTX-2.5 under US$10M for light; Kandinsky 6.0 MIT; Hunyuan outside Europe/UK/Korea on tier B | Children’s video suffers most from out-of-control motion or style drift. Wan 5B is stable and zero-condition; animate only blinking, breathing, small head movement or page turns. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Audacity | FFmpeg slow cuts with gentle dissolves | Kdenlive hand trim | Hold shots 4-8 seconds and favour fades or action matches. No shaking or strobe. Introduce one small visual change every 30 seconds to keep attention without overstimulation. |
| 08 Finish | faster-whisper; FFmpeg loudnorm; Inkscape large subtitles or pinyin; SeedVR2/Real-CUGAN; OFL fonts | FFmpeg optional pinyin subtitles, gentle mix, cover; 1080p | Real-CUGAN animation upscale; SeedVR2 light restoration | No flicker. Subtitles are large, short and slow; loudness stays comfortable. Add a brief safety line at the head or tail and obtain parent sign-off. |
| 09 Delivery | Archive script; child-safety checklist; parent review sheet; licence ledger; decision-log | Six deliverables + story text + character boards + parent review sheet + rights list | English or multilingual edition | Keep safety and value review on file. No unauthorised IP, songs or voices, no child personal data and mark the video as made for children where the platform requires it. |

## Worked example and case review: what good looks like

Example: a two-minute storybook called The Hedgehog Borrows an Umbrella with four characters, three sets and 22 shots averaging 5.5 seconds, narrated in 26 short lines. Qwen-Image 2512 creates six anchors; Wan 2.2 5B adds only breathing and blinking; Qwen3-TTS 0.6B supplies a warm voice; music sits 24 LUFS low to leave room for narration. A parent checks for flicker, startling sound and no more than 12 characters per subtitle screen.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Character is round in one shot and photoreal in the next | Mixing realistic and cartoon models or rewriting style words every shot | Freeze one model, one style LoRA and one palette | Keep only first frames that pass the anchor comparison |
| Motion is too fast and tiring for children | Excessive movement or very short cuts in kids’ shots | Return to 4-8 second shots with breathing and blinking | Remove flash transitions and spinning camera moves |
| Music or effects frighten the child | Low-end impacts, sudden loudness or shrill effects | Switch to a lighter score and lower it by 6 dB | Have a parent watch the whole cut with headphones before sign-off |

## Acceptance checklist

- [ ] Age band and safety boundary set; no violence, horror, flicker or purchase pressure
- [ ] Character design, palette and wardrobe stay consistent throughout
- [ ] Subtitles are large, short and slow; optional pinyin for early readers
- [ ] No unauthorised cartoon IP, songs or voices
- [ ] Gentle loudness with no startling effects
- [ ] Parent or teacher review sheet signed and private data removed

## Input checklist: five things to gather before you start

- **Idea and script**: for Kids, Family & Storybook, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Kids, Family & Storybook: Local AI Video Pipeline (P6).
- **References and source assets**: for Kids, Family & Storybook, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper; Apache-2.0/MIT with zero extra conditions end to end.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Kids, Family & Storybook, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `kids-storybook/brief.md`, `kids-storybook/prompts.csv`, `kids-storybook/audio/`, `kids-storybook/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Kids, Family & Storybook, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Wan 2.2 5B low-motion I2V (Apache-2.0) + Qwen-Image 2512 character anchors + Qwen3-TTS 0.6B warm narration + ACE-Step 1.5 light score; optional LTX-2.5 (under US$10M) for atmospheric inserts. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 5B + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5 + faster-whisper; Apache-2.0/MIT with zero extra conditions end to end. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses Z-Image Base plus a style LoRA for consistent art and Wan 2.2 5B at 576p/720p; HunyuanVideo 1.5 is an option outside Europe/UK/Korea. Tier C uses still storybook pages, FFmpeg pans, narration and music. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Wan 2.2, Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and MOSS-SoundEffect are zero-condition picks. LTX needs under US$10M and AI disclosure; Hunyuan excludes the EU, UK and South Korea. Never use unauthorised cartoon characters, nursery songs or voices.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P6-kids-storybook-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Kids, Family & Storybook: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P6-kids-storybook/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Kids, Family & Storybook
> Status note (Kids, Family & Storybook): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
