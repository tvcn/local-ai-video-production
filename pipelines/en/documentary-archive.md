---
title: "Humanities Documentary & Archive: Local AI Video Pipeline (P10)"
summary: "Facts before atmosphere: restore archive photos without redrawing faces, label every AI shot as illustrative or re-creation, and log archive rights, oral-history consent, maps and timelines in a source table."
lang: en
slug: pipeline-documentary-archive
section: pipelines
type: pipeline
pipeline_id: P10
pipeline_order: 10
pipeline_slug: documentary-archive
pipeline_group: narrative
pipeline_status: evidence
premium_stack: "SeedVR2/SeedVR2 archive photo restoration + BiRefNet cut-outs + restrained LTX-2.5 atmosphere inserts (tier A, under US$10M) + Qwen3-TTS 0.6B narration + quiet ACE-Step 1.5 score."
zero_stack: "Wan 2.2 5B subtle living inserts + FFmpeg 2.5D parallax + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional conditions."
budget_stack: "Tier B uses Wan 2.2 5B + SeedVR2/SeedVR2 + FFmpeg parallax; tier C uses archive photos, 2.5D parallax, narration and subtitles with no video generation."
license_note: "Log rights and permission for every archive photo, map and clip. SeedVR2 (Apache-2.0), SeedVR2 (BSD-3) and BiRefNet (MIT) are commercially usable. LTX requires under US$10M and AI disclosure; HunyuanVideo 1.5 is outside the EU, UK and South Korea and bans training on outputs. Oral-history consent must allow withdrawal."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P10 · HUMANITIES DOCUMENTARY & ARCHIVE"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-explainer-tutorial","ai.pipeline-photo-memoir"]
---
## Start with the answer (fit and anti-fit): how the humanities documentary & archive pipeline runs from brief to delivery

The real risk in a history film is not a plain frame; it is letting a generated image pass as historical evidence. Archive originals, maps, timelines and consented oral history carry the facts. Local AI only supplies atmospheric inserts and sound, always labelled as illustrative or re-created in both picture and delivery notes.

- **Tier A primary (when conditions fit)**: SeedVR2/SeedVR2 archive photo restoration + BiRefNet cut-outs + restrained LTX-2.5 atmosphere inserts (tier A, under US$10M) + Qwen3-TTS 0.6B narration + quiet ACE-Step 1.5 score.
- **Zero-condition fallback**: Wan 2.2 5B subtle living inserts + FFmpeg 2.5D parallax + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional conditions.
- **Tier B / C route**: Tier B uses Wan 2.2 5B + SeedVR2/SeedVR2 + FFmpeg parallax; tier C uses archive photos, 2.5D parallax, narration and subtitles with no video generation.
- **Licence and market note**: Log rights and permission for every archive photo, map and clip. SeedVR2 (Apache-2.0), SeedVR2 (BSD-3) and BiRefNet (MIT) are commercially usable. LTX requires under US$10M and AI disclosure; HunyuanVideo 1.5 is outside the EU, UK and South Korea and bans training on outputs. Oral-history consent must allow withdrawal.

**Use it for**: local history, family history, oral-history portraits, museum, school and heritage shorts, and history explainers. **Do not use it for**: sensational unverified claims, AI close-ups of real historical figures or disaster scenes, or archive collages with unclear rights. **Prerequisite**: every date, place, name and quotation has a source; oral history has written consent; contested points are presented side by side.

## Five steps to a reviewable first cut

1. Build an archive inventory: photos, maps, footage and oral audio, each with source, rights or permission, privacy status and allowed use.
2. Enter through an object, place or person and write a timeline: context, three sourced facts or turns, then reflection and an open question. Avoid melodrama.
3. Attach a source to every narration line and keep oral quotations faithful. On the storyboard mark every shot as original archive, restored archive, AI illustration or live insert.
4. Restore old photos only for clarity, noise, scratches and upscale; never redraw facial features. AI inserts show unpeopled water, light, textures or street corners.
5. Add dates, places, sources and a persistent AI-illustration corner label to subtitles. Mask private oral-history details and deliver a source table plus before-and-after restoration comparisons.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Humanities Documentary & Archive): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Humanities Documentary & Archive, if not, go straight to the fallback rather than shipping first and fixing rights later. For Humanities Documentary & Archive, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual template; Qwen3; archive source, rights and oral-consent table; licence ledger | Manual brief: topic + timeline + archive inventory + rights and privacy table | Qwen3 8B gap check | Confirm rights and consent for photos, maps, footage and oral audio before anything else. Define the factual boundary: what may never be invented or restaged. |
| 01 Story | Human timeline through object, place or person; Qwen3 14B/8B; Qwen2.5 | Human arc: object, place or person entry, context, three sourced turns, reflection | Qwen3 14B alternative structure | Tell documented facts, not legend. Every historical claim carries a source, the ending leaves a question instead of a slogan, and the tone avoids manipulation. |
| 02 Script | Narration template; Qwen3; Qwen3-TTS test read | Human narration with per-line sources + oral-history excerpts | Qwen3 8B polish; Qwen3-TTS test read | Check dates, places, names and cause and effect line by line. Quotations follow the transcript; contested points are presented side by side rather than flattened. |
| 03 Storyboard | Archive photo, map, timeline, atmospheric insert and oral clip table; Qwen3; Qwen2.5 | Manual board: archive photos + maps + timelines + live inserts + oral audio | Qwen3 8B adds insert ideas | Tag every shot as original archive, restored archive, AI illustration or live insert. Never deepfake historical figures or fake a historical event scene. |
| 04 Keyframes | SeedVR2, SeedVR2, BiRefNet for archive restoration; Qwen-Image 2512 for unpeopled atmosphere only; Z-Image/MOSS for charts | SeedVR2/SeedVR2 restoration + BiRefNet cut-outs; Qwen-Image 2512 only for labelled illustrative backgrounds | Z-Image Turbo concept sketches; MOSS-Image timeline and map layouts | Old photos are cleaned, denoised, de-scratched and upscaled without redrawing faces. AI inserts never impersonate the historical scene; each archive asset carries a rights record. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; ACE-Step 1.5; MOSS-SoundEffect; faster-whisper/Qwen3-ASR | Qwen3-TTS 0.6B restrained narration + consented oral recordings; low ACE-Step 1.5 score; MOSS or procedural period ambience | VoxCPM2 multilingual; CosyVoice 3 dialect narration or quotations | Narration must not overpower testimony. Keep oral recordings natural, music restrained and ambience generic enough not to fabricate a specific event. |
| 06 Shot generation | Wan 2.2 5B; LTX-2.5; Kandinsky 6.0; LongCat-Video; HunyuanVideo 1.5 outside Europe/UK/Korea; MiniMax H3 (ambience/performance alternate) | Wan 2.2 5B subtle living inserts; archive photos use 2.5D parallax in FFmpeg | LTX-2.5 under US$10M for atmosphere; LongCat-Video MIT long takes; Kandinsky 6.0 MIT | History needs restraint: water, light, street textures and objects, never historical figure close-ups or fake event footage. Label every AI insert as illustration or re-creation. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Blender optional | FFmpeg slow pace + Kdenlive fine trim | Blender for map and timeline motion | Leave silence and duration so archive photos and testimony can be seen. Caption sources on screen and avoid flashy transitions that compete with evidence. |
| 08 Finish | faster-whisper/Qwen3-ASR; FFmpeg loudnorm; Inkscape timelines, maps and quotations; OFL fonts | Subtitles + era, place, source and AI-illustration labels; 1080p | SeedVR2 light restoration; multilingual subtitles | Every date, name, place and quote must be checkable. The AI-illustration label stays visible for the whole shot, oral privacy is protected and loudness is consistent. |
| 09 Delivery | Archive script; source table; image rights and oral consents; licence ledger; decision-log | Six deliverables + source table + image rights list + oral consents + before-and-after restoration | Exhibition or classroom cut | Fact checker signs off, contested points are documented and AI shots are listed. Keep a working withdrawal process for oral-history consent. |

## Worked example and case review: what good looks like

Example: a four-minute film about 80 years of one street, using 12 archive photos (restored and upscaled only, never redrawn), two consented oral-history clips, one map and four AI illustration inserts (wet pavement, an old platform lamp, tree shadow, river surface). Each AI shot carries a persistent corner label. Of 18 narration lines, 11 cite an archive page or accession number, and two conflicting founding dates are shown side by side.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| AI restoration turns a face into a different person | Sending the old photo to a generative model to redraw or colourise | Use SeedVR2/SeedVR2 for restoration only, never face generation | Keep original and restored side by side and get family or client confirmation |
| Viewers mistake AI inserts for real archive footage | No persistent label, only a note in the credits | Put a persistent AI-illustration label on the picture | List AI shots in the delivery sheet and mention them in narration |
| A historical fact is challenged as wrong | Quoting second-hand blogs without returning to archives or primary sources | Check and correct against archives, gazetteers or oral testimony | Present contested claims side by side and publish the source table |

## Acceptance checklist

- [ ] Every date, place, name and quotation traces to a source
- [ ] Old photos restored without face redrawing, with comparisons
- [ ] Every AI shot carries a persistent illustrative label
- [ ] Oral history has consent, privacy treatment and withdrawal path
- [ ] Archive photo, map and music rights logged item by item
- [ ] Fact checker signed off and contested points recorded

## Input checklist: five things to gather before you start

- **Idea and script**: for Humanities Documentary & Archive, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Humanities Documentary & Archive: Local AI Video Pipeline (P10).
- **References and source assets**: for Humanities Documentary & Archive, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 5B subtle living inserts + FFmpeg 2.5D parallax + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional conditions) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Humanities Documentary & Archive, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `documentary-archive/brief.md`, `documentary-archive/prompts.csv`, `documentary-archive/audio/`, `documentary-archive/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Humanities Documentary & Archive, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | SeedVR2/SeedVR2 archive photo restoration + BiRefNet cut-outs + restrained LTX-2.5 atmosphere inserts (tier A, under US$10M) + Qwen3-TTS 0.6B narration + quiet ACE-Step 1.5 score. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 5B subtle living inserts + FFmpeg 2.5D parallax + SeedVR2/SeedVR2 + BiRefNet + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional conditions. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses Wan 2.2 5B + SeedVR2/SeedVR2 + FFmpeg parallax; tier C uses archive photos, 2.5D parallax, narration and subtitles with no video generation. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Log rights and permission for every archive photo, map and clip. SeedVR2 (Apache-2.0), SeedVR2 (BSD-3) and BiRefNet (MIT) are commercially usable. LTX requires under US$10M and AI disclosure; HunyuanVideo 1.5 is outside the EU, UK and South Korea and bans training on outputs. Oral-history consent must allow withdrawal.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P10-documentary-archive-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Humanities Documentary & Archive: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P10-documentary-archive/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- LTX-2.5 licence: https://ltx.io/model/license
- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- SeedVR2 project: https://github.com/ByteDance-Seed/SeedVR
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Humanities Documentary & Archive
> Status note (Humanities Documentary & Archive): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
