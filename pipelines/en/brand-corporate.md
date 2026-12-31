---
title: "Corporate & Brand Film: Local AI Video Pipeline (P2)"
summary: "A 30/60/120-second corporate and brand pipeline where real interviews and evidence stay the backbone, and local AI only fills unfilmable B-roll and transitions. Includes fact-checking, brand-safety zones, an interview-first sound strategy and clear AI-shot labelling."
lang: en
slug: pipeline-brand-corporate
section: pipelines
type: pipeline
pipeline_id: P2
pipeline_order: 2
pipeline_slug: brand-corporate
pipeline_group: visual
pipeline_status: evidence
premium_stack: "LTX-2.5 (tier A, under US$10M) for cinematic B-roll + real interviews or licensed footage + Qwen3-TTS 0.6B narration + ACE-Step 1.5 score."
zero_stack: "Wan 2.2 5B for B-roll + real interviews or licensed footage + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions."
budget_stack: "Tier B uses Wan 2.2 5B or HunyuanVideo 1.5 outside Europe/UK/Korea; tier C skips generation and relies on real footage, licensed stock and SVG/Blender data graphics."
license_note: "Interviews need portrait and voice releases. Use ACE-Step 1.5 (MIT) for score and only approved synthetic voices for narration. LTX needs a non-competition record and AI disclosure; Stable Audio 3 needs under US$1M plus registration."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P2 · CORPORATE & BRAND FILM"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-scenery-atmosphere","ai.pipeline-product-ecommerce"]
---
## Start with the answer (fit and anti-fit): how the corporate & brand film pipeline runs from brief to delivery

The moment a corporate film uses AI to fake employees, customers or factories, trust goes negative. The right split is simple: interviews, credentials, data and real teams come from filming or licensed footage; local AI only supplies unfilmable B-roll, transitions and atmosphere, with every shot tagged in the storyboard.

- **Tier A primary (when conditions fit)**: LTX-2.5 (tier A, under US$10M) for cinematic B-roll + real interviews or licensed footage + Qwen3-TTS 0.6B narration + ACE-Step 1.5 score.
- **Zero-condition fallback**: Wan 2.2 5B for B-roll + real interviews or licensed footage + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions.
- **Tier B / C route**: Tier B uses Wan 2.2 5B or HunyuanVideo 1.5 outside Europe/UK/Korea; tier C skips generation and relies on real footage, licensed stock and SVG/Blender data graphics.
- **Licence and market note**: Interviews need portrait and voice releases. Use ACE-Step 1.5 (MIT) for score and only approved synthetic voices for narration. LTX needs a non-competition record and AI disclosure; Stable Audio 3 needs under US$1M plus registration.

**Use it for**: corporate films, annual reviews and brand pieces that already have real interviews, teams or product footage. **Do not use it for**: inventing an entire company with no real assets, or quoting customers without written permission. **Prerequisite**: every claim needs one piece of evidence; never generate credentials, client logos or fake employees.

## Five steps to a reviewable first cut

1. List everything that must be real: credentials, client names, statistics, employees, facilities and products. Attach a source and permission to each item.
2. Pick one central claim and write the script as context, capability, evidence, vision and call to action. Keep the strongest single proof per claim.
3. Tag the storyboard in three colours: live/licensed, AI B-roll and graphic data. Cut the interviews first, then list only the gaps AI must fill.
4. Lock the interview edit before generating B-roll. Real interview audio leads; synthetic narration is used only with client approval.
5. Overlay logo, lower thirds, charts and call to action in post. Deliver 30/60/120-second cuts, check every number against the approved copy and collect three-way sign-off.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Corporate & Brand Film): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Corporate & Brand Film, if not, go straight to the fallback rather than shipping first and fixing rights later. For Corporate & Brand Film, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual brief; Qwen3 gap check; brand, fact and permission checklists | Manual brand brief + evidence list + permission list | Qwen3 8B gap check | Start with whatever must stay real: qualifications, customers, numbers, staff and facilities. State explicitly that generated visuals never impersonate them. |
| 01 Story | Human single-claim structure; Qwen3; Qwen2.5 | Human arc: context, capability, proof, vision and call to action | Qwen3 14B alternative structure | One film speaks for one claim. Pair every claim with evidence and drop empty superlatives before scripting. |
| 02 Script | Narration and interview guide templates; Qwen3; Qwen3-TTS test read | Human narration + real interview questions; TTS test read | Qwen3 14B polish; client-approved voice | Interview subjects and testimony must be real and authorised. Narration must not claim first, only or best unless evidence proves it. |
| 03 Storyboard | Manual three-colour storyboard; Qwen3; Qwen2.5 | Three-colour board: live/licensed, AI B-roll, graphic data | Qwen3 8B polish | Every row carries a source. Reserve lower-third and chart safe zones before generating anything, and keep AI strictly for gaps. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; Z-Image Turbo; MOSS-Image; FLUX 3 Klein (under US$5M) | Qwen-Image 2512 concept boards for B-roll; real footage for people and places | Z-Image Turbo sketches; MOSS-Image chart drafts | Never generate a fake factory, team or customer. Real people and places are filmed; logo, brand colours and type are applied later from vector masters. |
| 05 Voice and sound | Live interview/narration; Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; ACE-Step 1.5; MOSS-SoundEffect; faster-whisper | Real interview + Qwen3-TTS 0.6B narration or approved human voice; ACE-Step 1.5 score | VoxCPM2; CosyVoice 3 for English | Real interview audio outranks synthetic voice. Keep score restrained, proofread names and job titles, and secure voice rights before cloning anything. |
| 06 Shot generation | LTX-2.5; Wan 2.2 5B; HunyuanVideo 1.5; Kandinsky 6.0; MiniMax H3 for dialogue | LTX-2.5 for cinematic B-roll on tier A, under US$10M | Wan 2.2 5B zero-condition/tier B; Hunyuan outside Europe/UK/Korea | Real footage is the backbone; AI adds only transitions and atmospheres that cannot be filmed. Do not use H3 to invent employees or customers. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Resolve optional for grading | FFmpeg/script structural cuts, Kdenlive for interview fine cut | Resolve free grading optional | Lock interview picture and sound first, then lay B-roll. Keep charts and lower thirds as vector overlays; never let a model generate corporate typography. |
| 08 Finish | faster-whisper; FFmpeg loudnorm; Inkscape/SVG charts; OFL fonts | Vector overlays + -14 LUFS mix; 30/60/120-second versions | SeedVR2 for old footage restoration | Check every number, credential and client name against approved copy. Deliver wide and vertical cuts and make sure the subtitles make no larger claim than the narration. |
| 09 Delivery | Archive script; permission log; fact-check sheet; licence ledger; approval record | Six deliverables + fact-check sheet + footage permission table + brand pack | Multi-platform versions | Brand, legal and business owners sign off and the record stays in the pack. Separate AI B-roll from real footage in folders so anyone can audit the mix. |

## Worked example and case review: what good looks like

Example: a 60-second manufacturing brand film with two customer interviews and one plant-manager interview shot live. AI supplies only four B-roll shots (mist over the campus, a robotic-arm macro, night-shift lights, a distant harbour), four seconds each. Charts are built in SVG. The 30-second cut drops the manager and keeps customer proof, while 30/60/120-second versions ship with every AI shot tagged as atmosphere.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| The film looks polished but the client is afraid to publish it | AI shots look like real staff or facilities and could mislead | Tag each AI shot as illustrative and replace anything that states a fact | Have brand and legal confirm the usable scope |
| The cut is busy but nobody remembers the message | No single claim; every section sells something else | Return to a one-page claim sheet and keep one evidence chain | Rewrite narration and remove adjectives without proof |
| Charts or logo turn into garbled AI text | Asking an image model to render layout and typography | Rebuild all text, logo and charts as vector overlays in post | Check colour, spacing and safe zones against brand guidelines |

## Acceptance checklist

- [ ] Every fact, number and credential traces to approved copy or evidence
- [ ] All on-camera interviewees signed portrait and voice releases
- [ ] AI B-roll and real footage are separated by folder and shot ID
- [ ] Logo, lower thirds and charts are vector overlays, never model-rendered text
- [ ] 30/60/120-second and landscape/vertical cuts pass brand and legal review
- [ ] Delivery pack includes fact-check sheet and footage permission log

## Input checklist: five things to gather before you start

- **Idea and script**: for Corporate & Brand Film, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Corporate & Brand Film: Local AI Video Pipeline (P2).
- **References and source assets**: for Corporate & Brand Film, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 5B for B-roll + real interviews or licensed footage + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Corporate & Brand Film, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `brand-corporate/brief.md`, `brand-corporate/prompts.csv`, `brand-corporate/audio/`, `brand-corporate/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Corporate & Brand Film, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | LTX-2.5 (tier A, under US$10M) for cinematic B-roll + real interviews or licensed footage + Qwen3-TTS 0.6B narration + ACE-Step 1.5 score. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 5B for B-roll + real interviews or licensed footage + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses Wan 2.2 5B or HunyuanVideo 1.5 outside Europe/UK/Korea; tier C skips generation and relies on real footage, licensed stock and SVG/Blender data graphics. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Interviews need portrait and voice releases. Use ACE-Step 1.5 (MIT) for score and only approved synthetic voices for narration. LTX needs a non-competition record and AI disclosure; Stable Audio 3 needs under US$1M plus registration.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P2-brand-corporate-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Corporate & Brand Film: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P2-brand-corporate/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- LTX-2.5 licence: https://ltx.io/model/license
- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Corporate & Brand Film
> Status note (Corporate & Brand Film): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
