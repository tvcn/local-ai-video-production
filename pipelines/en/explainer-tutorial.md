---
title: "Explainer, Tutorial & Science: Local AI Video Pipeline (P9)"
summary: "Accuracy outranks spectacle: real screen recordings and SVG diagrams carry the structure while local AI only supplies concept illustrations and metaphor shots. Covers question-chain scripts, term pronunciation, citations and version dating."
lang: en
slug: pipeline-explainer-tutorial
section: pipelines
type: pipeline
pipeline_id: P9
pipeline_order: 9
pipeline_slug: explainer-tutorial
pipeline_group: music
pipeline_status: evidence
premium_stack: "Real screen capture + Inkscape SVG diagrams + Qwen-Image 2512 concept illustrations + Qwen3-TTS 0.6B narration (CosyVoice 3 for English) + light ACE-Step 1.5 score."
zero_stack: "Screen capture/SVG/Blender + Qwen-Image 2512 or Z-Image Turbo illustrations + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions."
budget_stack: "Tier B adds Z-Image Turbo drafts and a few Wan 2.2 5B B-roll shots; tier C uses only screen capture, SVG diagrams, narration and FFmpeg with no video diffusion."
license_note: "Qwen-Image, Z-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and MOSS-SoundEffect are zero-condition. Stable Audio 3 requires under US$1M plus registration. Screenshots, charts and paper figures need rights and attribution checks."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P9 · EXPLAINER, TUTORIAL & SCIENCE"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-music-video","ai.pipeline-documentary-archive"]
---
## explainer, tutorial & science: how the pipeline runs from brief to delivery
In an explainer the information is the star, not generated imagery. If a model draws formulas, code, numbers or UI, errors scale fast. Build the skeleton from screen recordings and SVG/Inkscape graphics, then use Qwen-Image or Z-Image only for metaphor illustrations and release compute where it matters.

- **Tier A primary (when conditions fit)**: Real screen capture + Inkscape SVG diagrams + Qwen-Image 2512 concept illustrations + Qwen3-TTS 0.6B narration (CosyVoice 3 for English) + light ACE-Step 1.5 score.
- **Zero-condition fallback**: Screen capture/SVG/Blender + Qwen-Image 2512 or Z-Image Turbo illustrations + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions.
- **Tier B / C route**: Tier B adds Z-Image Turbo drafts and a few Wan 2.2 5B B-roll shots; tier C uses only screen capture, SVG diagrams, narration and FFmpeg with no video diffusion.
- **Licence and market note**: Qwen-Image, Z-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and MOSS-SoundEffect are zero-condition. Stable Audio 3 requires under US$1M plus registration. Screenshots, charts and paper figures need rights and attribution checks.

**Use it for**: software tutorials, science explainers, course clips, B2B product training and workflow walkthroughs. **Do not use it for**: medical, legal or financial advice without qualified review, or experiments that must be shown live. **Prerequisite**: every fact, number and code snippet carries a source and version date; regulated topics add a disclaimer and expert review.

## Five steps to a reviewable first cut

1. State what the viewer can do afterwards, their starting level, authoritative sources and version dates. For medical, legal or financial topics add a disclaimer and a qualified reviewer.
2. Build the script as a question chain: opening question, answer or knowledge map, three to five steps, common mistakes, summary. Each step solves one problem only.
3. Choose the visual evidence per step: real screen capture, SVG diagram or live shot. Formulas, code and UI are captured or built as vectors; AI only supplies illustrations and B-roll.
4. Listen to the narration for a natural teaching tone and check every term, abbreviation and number pronunciation. Keep music light and add a soft cue only when it helps.
5. Proofread subtitles sentence by sentence and add a glossary, citation markers and version date. Recheck formulas, code and numbers; deliver the script and diagram sources so the lesson can be updated.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Explainer, Tutorial & Science): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Explainer, Tutorial & Science, if not, go straight to the fallback rather than shipping first and fixing rights later. For Explainer, Tutorial & Science, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual template; Qwen3; source, fact and date checklist; licence table | Manual brief: learning goal + audience level + authoritative sources + disclaimer | Qwen3 8B gap check | Write what the viewer can do afterwards first. List sources and version dates; regulated topics need a disclaimer and qualified review before scripting. |
| 01 Story | Human question chain; Qwen3 14B/8B; Qwen2.5 | Human chain: question hook, answer or map, three to five steps, common errors, summary | Qwen3 14B alternative outline | Give structure before detail. Each step solves one question and avoids piling up jargon without explanation. |
| 02 Script | Lesson script template; Qwen3; Qwen3-TTS test read | Human spoken-style script + Qwen3-TTS test read | Qwen3 14B polish; VoxCPM2 multilingual | Use short spoken sentences and check every number, formula, code token and proper noun. Every step explains why it matters. |
| 03 Storyboard | Screen capture, diagram, presenter and illustration shot table; Qwen3; Qwen2.5 | Manual one-step-one-screen board: screen capture and SVG diagrams lead; AI only for illustration and B-roll | Qwen3 8B adds diagram notes | Choose visual evidence before deciding where AI helps. Formulas, code and UI must be real capture or vectors so the viewer sees the exact operation. |
| 04 Keyframes | Inkscape/SVG diagrams; Qwen-Image 2512; Z-Image Turbo; MOSS-Image; Qwen-Image 2512 infographics | SVG/Inkscape for charts, flows and formulas; Qwen-Image 2512 or Z-Image Turbo for concept art | MOSS-Image or Qwen-Image 2512 for infographic drafts; final text hand-set | AI cannot reliably render exact formulas, code or numbers. Vector redraw is safer; when AI illustration is used, label it as illustration and add annotations later. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; CosyVoice 3; ACE-Step 1.5; MOSS-SoundEffect; faster-whisper | Qwen3-TTS 0.6B for Chinese or CosyVoice 3 for English; light ACE-Step 1.5 score; soft MOSS effects | 0.6B CPU; VoxCPM2 multilingual; faster-whisper subtitles | Teaching needs a steady, clear voice at a moderate pace. Keep music light under the voice and test pronunciation of domain terms. |
| 06 Shot generation | Real screen recording; Wan 2.2 5B; LTX-2.5; Kandinsky 6.0 optional; MiniMax H3 unnecessary | Real screen capture or live shots + a few Wan 2.2 5B or LTX-2.5 B-roll and transitions | Kandinsky 6.0 MIT audio-video; pure SVG/Blender animation | Information is the star. AI only adds metaphors that cannot be filmed; this pipeline does not need H3 dialogue at all. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; screen recording tool; Blender optional | FFmpeg one-step-per-screen cuts + Kdenlive fine trim | Screen recorder + Shotcut | Hold each step on screen long enough to follow. Add a card for key conclusions and keep chapters clear without decorative transitions. |
| 08 Finish | faster-whisper/Qwen3-ASR; FFmpeg loudnorm; Inkscape term and citation markers; OFL fonts | Subtitles + glossary + citation markers + version date; 1080p | Multilingual subtitles | Subtitles match narration and formulas, code and numbers are rechecked. Every citation can be reached or looked up, and the version number is updated when the tool changes. |
| 09 Delivery | Archive script; source and citation list; fact-check sheet; licence ledger; decision-log | Six deliverables + script, citation list, diagram sources and recording masters | Course pack or clips | Keep signed fact-check records, sources with dates, disclaimers and project files so the lesson can be revised rather than rebuilt from scratch. |

## Worked example and case review: what good looks like

Example: a six-minute Excel pivot-table lesson with 70 percent real screen capture, 15 percent SVG diagrams, 10 percent Qwen-Image 2512 concept art and five percent Wan 2.2 5B transition B-roll. It has seven steps, one knowledge map and one common-mistakes table. Qwen3-TTS 0.6B narrates at about 220 Chinese characters per minute; subtitles include a glossary and the exact Excel version, and the pack ships the script and SVG sources.

## When it breaks: common failures and fixes
| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Formula, code or number is wrong after AI generation | Letting an image model draw formulas, code or charts | Rebuild with screen capture, SVG or an exact chart screenshot | Do a second human check and attach source plus version date |
| Viewer still cannot perform the task after watching | Script stacks jargon instead of procedural steps | Rewrite as a question chain with one visual evidence per step | Add a common-mistakes table and pause-friendly demonstration screens |
| Terms are mispronounced and subtitles are full of typos | Trusting default TTS pronunciation or raw ASR captions | Build a pronunciation sheet and listen through every subtitle line | Add proper nouns and abbreviations to TTS prompts or pick a corrected take |

## Check before you hand off
- [ ] Learning goal, audience level and version date are explicit
- [ ] Formulas, code, numbers and UI come from live capture or vectors, never AI-drawn
- [ ] Every key claim carries a citation marker and sources are reachable
- [ ] Term pronunciation and subtitles checked line by line with zero typos
- [ ] Music stays under narration and each step holds long enough to read
- [ ] Pack includes script, SVG/chart sources and reference list; regulated topics reviewed

## Gather these five things before you start
- **Idea and script**: for Explainer, Tutorial & Science, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the delivery check list metrics into the brief first. Sample focus of this page: Explainer, Tutorial & Science: Local AI Video Pipeline (P9).
- **References and source assets**: for Explainer, Tutorial & Science, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Screen capture/SVG/Blender + Qwen-Image 2512 or Z-Image Turbo illustrations + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Explainer, Tutorial & Science, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `explainer-tutorial/brief.md`, `explainer-tutorial/prompts.csv`, `explainer-tutorial/audio/`, `explainer-tutorial/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Explainer, Tutorial & Science, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Real screen capture + Inkscape SVG diagrams + Qwen-Image 2512 concept illustrations + Qwen3-TTS 0.6B narration (CosyVoice 3 for English) + light ACE-Step 1.5 score. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Screen capture/SVG/Blender + Qwen-Image 2512 or Z-Image Turbo illustrations + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B adds Z-Image Turbo drafts and a few Wan 2.2 5B B-roll shots; tier C uses only screen capture, SVG diagrams, narration and FFmpeg with no video diffusion. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Qwen-Image, Z-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and MOSS-SoundEffect are zero-condition. Stable Audio 3 requires under US$1M plus registration. Screenshots, charts and paper figures need rights and attribution checks.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P9-explainer-tutorial-repro-pack.zip` with brief, prompt sheet, delivery check list, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Explainer, Tutorial & Science: unzip → read README → 5-second smoke → tick the delivery check list → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P9-explainer-tutorial/` (hosted on Release / static assets per plan, not in Git).

## What to use next (sources included)
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Explainer, Tutorial & Science
> Status note: a full 46.8-second film of How a Local AI Video Is Made was completed on 2 Jan 2027 (6 shots, 1920×1080 / 24 fps, zh/en narration and captions; Qwen-Image 2512 + LTX-2.5 + Qwen3-TTS 0.6B + ACE-Step 1.5 XL, all generated locally; QC 7/7). The earlier 16.8-second evidence cut remains as evidence-16s.mp4 alongside the same-frame LTX-2.5 / Wan 2.2 5B A/B, the 13.2-second route cut, the 16.8-second vertical cut and the 12-second zero-condition fallback. All people, brands, places and archives are original fiction; AI-generated; no H3 shots appear in public samples since 1 Jan 2027.
