---
title: "Vertical Micro-Drama Series: Local AI Video Pipeline (P5)"
summary: "A 90-second-per-episode vertical drama pipeline built on character bibles, five-part scripts, 16-shot boards and a dual-flagship dialogue strategy: when MiniMax H3 is limited to a release outside the US/EU/UK/KR (under US$20M, with credit)."
lang: en
slug: pipeline-vertical-drama
section: pipelines
type: pipeline
pipeline_id: P5
pipeline_order: 5
pipeline_slug: vertical-drama
pipeline_group: dialogue
pipeline_status: evidence
premium_stack: "MiniMax H3 primary for dialogue and performance shots (US/EU/UK/KR regional exclusions apply: limited release outside those markets only; never on global public pages; under US$20M; “Powered by MiniMax H3” credit) + Qwen-Image 2512 character bible + Qwen3-TTS 0.6B fictional voices + ACE-Step 1.5; fallback Wan 2.2 S2V-14B/5B."
zero_stack: "Wan 2.2 S2V-14B/5B (Apache-2.0) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5; use this route (or LTX-2.5) for US/EU/UK/KR-targeted releases."
budget_stack: "Tier B uses Kandinsky 6.0 + Wan 2.2 5B and Z-Image Base/LoRA for characters; tier C shoots live vertical drama on phones and uses local editing and sound only."
license_note: "H3 and H3-Image are permitted only for a limited release outside the US, EU, UK and South Korea (never on global public pages), under US$20M and with a visible Powered by MiniMax H3 credit. MiniMax Music 3 requires under US$20M and a MiniMax-Music3 credit. IndexTTS2 needs written commercial authorisation. Defaults are Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and Kandinsky 6.0."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P5 · VERTICAL MICRO-DRAMA SERIES"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-talking-head-ugc","ai.pipeline-kids-storybook"]
---
## Start with the answer (fit and anti-fit): how the vertical micro-drama series pipeline runs from brief to delivery

A serial lives or dies on two questions: do viewers recognise the same character next episode, and do they want to tap the next one? Lock the season arc and a small reusable cast and location set first, then write each 90-second episode in five beats. Lip sync is the main fork: distribution market and revenue decide whether a native dialogue model is available.

- **Tier A primary (when conditions fit)**: MiniMax H3 primary for dialogue and performance shots (US/EU/UK/KR regional exclusions apply: limited release outside those markets only; never on global public pages; under US$20M; “Powered by MiniMax H3” credit) + Qwen-Image 2512 character bible + Qwen3-TTS 0.6B fictional voices + ACE-Step 1.5; fallback Wan 2.2 S2V-14B/5B.
- **Zero-condition fallback**: Wan 2.2 S2V-14B/5B (Apache-2.0) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5; use this route (or LTX-2.5) for US/EU/UK/KR-targeted releases.
- **Tier B / C route**: Tier B uses Kandinsky 6.0 + Wan 2.2 5B and Z-Image Base/LoRA for characters; tier C shoots live vertical drama on phones and uses local editing and sound only.
- **Licence and market note**: H3 and H3-Image are permitted only for a limited release outside the US, EU, UK and South Korea (never on global public pages), under US$20M and with a visible Powered by MiniMax H3 credit. MiniMax Music 3 requires under US$20M and a MiniMax-Music3 credit. IndexTTS2 needs written commercial authorisation. Defaults are Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and Kandinsky 6.0.

**Use it for**: 60-120 second vertical episodes with two to four main characters and a compact location set. **Do not use it for**: crowd-heavy action or effects-driven series, unauthorised book adaptations, or US/EU/UK/South Korea releases relying on H3 free terms. **Prerequisite**: character and voice rights are cleared; H3 is available for the limited non-US/EU/UK/KR route (never on global public pages), under US$20M, with a visible credit.

## Five steps to a reviewable first cut

1. Write the season arc and relationship map first. Cap the cast at two to four leads and three to five standing sets, and confirm whether the release market permits H3 free terms.
2. Write each episode in five beats across 90 seconds: a three-second conflict hook, a 20-second setup, 40 seconds of escalation or reversal, a 20-second cost, and a five-to-seven-second cliffhanger. Time dialogue aloud.
3. Build six to ten character bible plates (front, side, back, expressions, wardrobe IDs) plus location boards, and lock face and costume with Qwen-Image-Edit 2511.
4. Record final dialogue audio before lip-sync generation. On the limited non-US/EU/UK/KR route (never on global public pages) use H3 (under US$20M, visible credit); for US/EU/UK/KR-targeted releases or revenue above the cap use Kandinsky 6.0 plus LTX/Wan. Check mouth shape and eyeline on every take.
5. Edit on dialogue cut points. The first three seconds must carry conflict and the last five seconds must hook forward. Proofread names, forms of address and episode numbers, and update the continuity ledger.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Vertical Micro-Drama Series): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Vertical Micro-Drama Series, if not, go straight to the fallback rather than shipping first and fixing rights later. For Vertical Micro-Drama Series, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual template; Qwen3; platform spec, episode count and character permission sheets; licence table | Manual brief: platform, episode count, 90-second slot, standing-set budget and target regions | Qwen3 8B gap check | Confirm target market first: US/EU/UK/South Korea release rules out H3 free terms. Cap cast and locations so a season can be produced consistently. |
| 01 Story | Human season arc and character bible; Qwen3 14B/8B; Qwen2.5 | Human season arc + per-episode logline + cliffhanger table | Qwen3 14B drafts three reversal options | Lock the season before splitting episodes. Plant one piece of information every 15-20 seconds; cliffhangers must play visually, not be explained by narration. |
| 02 Script | 90-second five-beat script template; Qwen3; Qwen3-TTS test read | Human per-episode script + TTS test read for dialogue timing | Qwen3 14B polish; VoxCPM2 or CosyVoice 3 voice tests | Keep lines short and conflict clear, roughly 240-320 Chinese characters per episode. Every sentence must be performable by a lip-sync shot; do not dump lore. |
| 03 Storyboard | 16-shot vertical board template; Qwen3; Qwen2.5 | Manual 16 shots per episode: three-second close-up hook + a beat every 15-20 seconds | Qwen3 8B polish | Use strong close-ups in 9:16, few extreme wides, and fixed location and wardrobe IDs. Each shot names character, emotion, action, line and effect. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; MiniMax-H3-Image (default non-US/EU/UK/KR limited regions, high tier); FLUX 3 Klein (under US$5M); Z-Image Turbo; MOSS-Image | Six to ten character-bible plates + Qwen-Image-Edit 2511 locks face and wardrobe; Qwen-Image 2512 on tier A | H3-Image in default non-US/EU/UK/KR limited regions; FLUX 3 Klein under US$5M; Z-Image Turbo drafts | Character consistency is the spine of serial drama. Build multi-angle, expression and wardrobe sheets first; upgrade to H3-Image or FLUX 3 only when conditions and hardware allow. |
| 05 Voice and sound | Qwen3-TTS 0.6B CustomVoice; VoxCPM2; CosyVoice 3; IndexTTS2 (authorised); ACE-Step 1.5; MiniMax Music 3 (under US$20M); MOSS-SoundEffect; faster-whisper/Qwen3-ASR | Licensed character voices with Qwen3-TTS 0.6B CustomVoice + VoxCPM2 supporting roles; ACE-Step 1.5 score; MOSS effects | VoxCPM2 or CosyVoice 3 dialects; MiniMax Music 3 if permitted; faster-whisper subtitles | Lock dialogue before effects and music. Give each character a distinct voice and close the timing loop between lines and mouth shots. Never clone celebrities without permission. |
| 06 Shot generation | MiniMax H3 native dialogue and lip sync; Kandinsky 6.0 MIT lip sync; Wan 2.2 S2V-14B; Wan 2.2 5B; LTX-2.5; LongCat-Video-Avatar 1.6; MultiTalk; EchoMimicV3; MuseTalk; LatentSync | For the limited non-US/EU/UK/KR operator (never on global public pages) by default under US$20M: H3 for dialogue shots. For US/EU/UK/KR-targeted releases, revenue above the cap or if credit is declined: Kandinsky 6.0 + LTX-2.5 or Wan 2.2 5B for establishing and action | Wan 2.2 S2V-14B Apache; LongCat-Video-Avatar 1.6 MIT for long dialogue; MultiTalk for short multi-person scenes | H3 saves the most work on dialogue, reference consistency and multilingual lines, but needs under US$20M, a visible credit and higher VRAM. For US/EU/UK/KR-targeted releases, Kandinsky 6.0 handles mouths while LTX and Wan cover non-dialogue coverage. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Blender optional | FFmpeg cuts on dialogue beats + Kdenlive fine trim | Kdenlive hand pacing | The first three seconds must contain conflict and the last three to five seconds must hook forward. Do not bury dialogue under effects; keep eyes on the vertical safe line. |
| 08 Finish | faster-whisper/Qwen3-ASR; FFmpeg loudnorm; Inkscape title and episode cards; OFL fonts; SeedVR2 optional | FFmpeg vertical subtitles + episode title card + cover; -14 LUFS or platform target | Qwen3-ASR for hard lines; SeedVR2 soft-shot clarity | Proofread subtitles word by word. Keep character names, titles and episode numbers continuous, avoid clickbait covers and make every episode understandable on its own. |
| 09 Delivery | Archive script; character bible and continuity ledger; licence ledger; decision-log | Six deliverables + continuity sheet + episode archive + releases | Multi-platform covers and titles | Use consistent episode naming and log H3 credit and regions. Keep character plates reusable for the next season and map each platform delivery spec. |

## Worked example and case review: what good looks like

Example: a 12-episode, 90-second vertical mystery with three leads and four standing sets, 16 shots per episode. Eight character-bible plates freeze hair and jacket with Qwen-Image-Edit 2511; dialogue runs about 280 Chinese characters per episode with three Qwen3-TTS 0.6B voices. For limited non-US/EU/UK/KR route (never on global public pages) under US$20M, H3 handles ten dialogue shots with a visible credit while establishing shots use LTX-2.5 or Wan 2.2 5B.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| The lead looks like a different person in episode two | No shared character bible; references changed every shot | Rebuild front, side, back and expression plates at station 04 | Lock one reference set and wardrobe ID for every later shot |
| H3 episode rejected or asked to add attribution | Releasing in the US, EU, UK or South Korea, or missing the credited line | Verify market and revenue, add the visible credit or switch stacks | Re-render dialogue shots and keep the licence record |
| Dialogue runs too long and lips collapse | Picture generated before final audio; lines exceed a five-second mouth shot | Lock audio first and split shots by sentence | Cut to reaction and over-shoulder shots so only short lines need lip sync |

## Acceptance checklist

- [ ] Character bibles, wardrobe IDs and location IDs hold across the episode
- [ ] Conflict lands within three seconds and the cliffhanger feels earned
- [ ] Dialogue duration matches every lip-sync shot sentence by sentence
- [ ] H3 credit, region and revenue records are complete or the zero-condition stack was used
- [ ] Subtitle names, titles and episode numbers are error-free; each episode stands alone
- [ ] Continuity ledger and per-episode delivery pack are complete

## Input checklist: five things to gather before you start

- **Idea and script**: for Vertical Micro-Drama Series, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Vertical Micro-Drama Series: Local AI Video Pipeline (P5).
- **References and source assets**: for Vertical Micro-Drama Series, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 S2V-14B/5B (Apache-2.0) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5; use this route (or LTX-2.5) for US/EU/UK/KR-targeted rele) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Vertical Micro-Drama Series, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `vertical-drama/brief.md`, `vertical-drama/prompts.csv`, `vertical-drama/audio/`, `vertical-drama/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Vertical Micro-Drama Series, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | MiniMax H3 primary for dialogue and performance shots (US/EU/UK/KR regional exclusions apply: limited release outside those markets only; never on global public pages; under US$20M; “Powered by MiniMax H3” credit) + Qwen-Image 2512 character bible + Qwen3-TTS 0.6B fictional voices + ACE-Step 1.5; fallback Wan 2.2 S2V-14B/5B. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 S2V-14B/5B (Apache-2.0) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5; use this route (or LTX-2.5) for US/EU/UK/KR-targeted releases. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses Kandinsky 6.0 + Wan 2.2 5B and Z-Image Base/LoRA for characters; tier C shoots live vertical drama on phones and uses local editing and sound only. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: H3 and H3-Image are permitted only for a limited release outside the US, EU, UK and South Korea (never on global public pages), under US$20M and with a visible Powered by MiniMax H3 credit. MiniMax Music 3 requires under US$20M and a MiniMax-Music3 credit. IndexTTS2 needs written commercial authorisation. Defaults are Qwen-Image, Qwen3-TTS, ACE-Step 1.5 (MIT) and Kandinsky 6.0.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P5-vertical-drama-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Vertical Micro-Drama Series: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P5-vertical-drama/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- MiniMax H3 announcement: https://www.minimaxi.com/news/minimax-h3-open-source
- Kandinsky repository: https://github.com/kandinskylab/kandinsky-5
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- LTX-2.5 licence: https://ltx.io/model/license
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Vertical Micro-Drama Series
> Status note (Vertical Micro-Drama Series): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
