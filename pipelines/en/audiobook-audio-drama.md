---
title: "Audiobook & Audio Drama: Local AI Video Pipeline (P21)"
summary: "Turn original or public-domain text into 5-20 minute multi-character audio chapters: chaptering, casting, multi-voice synthesis, SFX/score, loudness and ASR back-check, delivered with cover, chapter MP3/M4B and VTT."
lang: en
slug: pipeline-audiobook-audio-drama
section: pipelines
type: pipeline
pipeline_id: P21
pipeline_order: 21
pipeline_slug: audiobook-audio-drama
pipeline_group: live-audio
pipeline_status: evidence
premium_stack: "Qwen3-TTS 0.6B CustomVoice (validated multi-voice) + Qwen3-TTS 1.7B (upgrade when weights ready) + VoxCPM2/CosyVoice 3 alternatives + Qwen3 14B chapter/dialogue markup + ACE-Step 1.5 + FFmpeg + ASR back-check."
zero_stack: "All Apache-2.0/MIT or tool licences with no conditional model; SFX can be procedural, CC0 or hand-made."
budget_stack: "Tier B uses one narrator voice plus limited SFX; tier C delivers single-voice reading with chapters only."
license_note: "Text must be original, public domain or licensed; use built-in/own voices or written-consent clones only; never imitate real actors; music/SFX must be original or commercially licensed; cover/font rights clear; disclose AI voice in show notes and cover."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-29
last_verified: '2026-12-29'
review_due: '2027-06-29'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P21 · AUDIOBOOK & AUDIO DRAMA"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-property-interior","ai.pipeline-game-stream-vtuber"]
---
## Start with the answer (fit and anti-fit): how the audiobook & audio drama pipeline runs from brief to delivery

Audio drama has no picture to hide behind: pronunciation, pauses and voice consistency are the whole experience. Clear text copyright and voice rights first, then build chapter and character sheets; after synthesis, ASR-check polyphonic characters, numbers and omissions, and loudness/spot-listen every chapter.

- **Tier A primary (when conditions fit)**: Qwen3-TTS 0.6B CustomVoice (validated multi-voice) + Qwen3-TTS 1.7B (upgrade when weights ready) + VoxCPM2/CosyVoice 3 alternatives + Qwen3 14B chapter/dialogue markup + ACE-Step 1.5 + FFmpeg + ASR back-check.
- **Zero-condition fallback**: All Apache-2.0/MIT or tool licences with no conditional model; SFX can be procedural, CC0 or hand-made.
- **Tier B / C route**: Tier B uses one narrator voice plus limited SFX; tier C delivers single-voice reading with chapters only.
- **Licence and market note**: Text must be original, public domain or licensed; use built-in/own voices or written-consent clones only; never imitate real actors; music/SFX must be original or commercially licensed; cover/font rights clear; disclose AI voice in show notes and cover.

**Use it for**: original/public-domain fiction, children stories, audio drama, podcast-style audio stories and course audio. **Do not use it for**: unlicensed books/scripts, cloning real voices, impersonating celebrity narration, or unlicensed music/SFX. **Prerequisite**: text and voice/clone rights clear; characters stay distinct; AI synthesis disclosed; real people/events fact-checked.

## Five steps to a reviewable first cut

1. Confirm text rights/public-domain basis, chapters and character roster; log voice origins and permissions and set narrator/character voice settings.
2. Use Qwen3 14B to mark speakers, emotion and pauses; human-check polyphonic characters, numbers, foreign words and names; produce line-by-line script.
3. Synthesise per clause with Qwen3-TTS 0.6B, keeping pace and pauses consistent per chapter; audition characters for distinctness before batch generation.
4. Add light SFX and ACE-Step 1.5 theme music, mix dialogue/narration in layers with two-pass loudnorm; ASR back-check omissions and misreads.
5. Create chapter covers, M4B/MP3, VTT/script and show notes; blind-listen for character consistency, clipping and misreads; deliver with AI disclosure.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Audiobook & Audio Drama): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Audiobook & Audio Drama, if not, go straight to the fallback rather than shipping first and fixing rights later. For Audiobook & Audio Drama, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Text rights sheet; voice rights sheet; Qwen3 gap check | Human confirms text rights, chapter count, cast list and voice origins | Single-narrator version | No unclear text/voice rights; keep children content gentle and age-appropriate |
| 01 Story | Source text; human chapter map; Qwen3 14B | Human chaptering: 5-15 minutes each with hook and close | Follow original chapters | Do not distort meaning; flag age-appropriate adaptations for kids |
| 02 Script | Source text; cast list; Qwen3 14B; human proof | Line-level speaker/emotion/pause tags; proof polyphones and numbers | Single narrator reading dialogue | Distinct characters; clear narration/dialogue layers; no added facts |
| 03 Storyboard | Chapter map; rough timing; SFX sheet | Scene/emotion curve + SFX points + music in/out per chapter | Narration without SFX | Sound alone must convey space and action; keep context clear |
| 04 Keyframes | Qwen-Image 2512 covers; licensed fonts | Qwen-Image 2512 original chapter covers + consistent layout | Text/geometric covers | Never fake real authors/actors; clear age labels for kids or horror |
| 05 Sound | Qwen3-TTS 0.6B/1.7B; VoxCPM2; CosyVoice 3; ACE-Step 1.5; FFmpeg | Qwen3-TTS 0.6B CustomVoice multi-voice + layered mix + loudnorm | Single voice; VoxCPM2/CosyVoice 3 swap | Lock voice-to-character mapping; ASR back-check; never imitate real voices |
| 06 Shots | No video generation; cover and chapter cards | Audio leads; cover/chapter cards/caption video optional | Audio + text only | No AI video faking author interviews; label all synthetic voices |
| 07 Edit | FFmpeg/audio editor; timeline script | Chapter rough cut + manual pace/pause fixes + scene SFX | Single-track reading | Dialogue never drowns narration; keep breathing; remove mechanical pauses and misreads |
| 08 Finish | FFmpeg loudnorm; M4B/MP3; VTT/script | Per-chapter audio + collection M4B/MP3 + VTT/script + cover | Per-chapter MP3 | Audiobook/podcast loudness target; chapter markers/metadata complete; no clipping |
| 09 Delivery | Chapter list; ASR check sheet; licence ledger; SHA-256 | Audio, cover, script, VTT, show notes, QC and AI disclosure | Podcast RSS chapter file | Log voice origins and synthetic scope; never claim human recording |

## Worked example and case review: what good looks like

For an 8-minute original children story: narrator plus fox and owl voices; audition and lock settings on 0.6B CustomVoice. Qwen3 14B tags speakers and pauses; humans mark 11 polyphones and four numbers. ASR catches two omissions, which are re-synthesised; add light ambience and low theme music, two-pass loudnorm, deliver MP3 + M4B + VTT + cover with AI voice disclosure in show notes.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Characters all sound the same | Small voice contrast or no pitch/pace separation | Run a character distinction test before locking settings | Reduce cast or add dialogue cues and scene SFX |
| Polyphones, years and numbers misread | Relying on default pronunciation without proofing | Build a polyphone/number sheet and test-read in TTS | ASR back-check plus spot listen; re-synthesise bad lines only |
| Loudness jumps between chapters or peaks clip | Line-by-line synthesis without a full mix | Apply chapter gain and two-pass loudnorm | Limit peaks on climaxes, blind-listen and leave headroom |

## Acceptance checklist

- [ ] Text rights/public-domain basis and voice permissions clear; no real-voice imitation
- [ ] Character voices consistent and distinct; ASR back-check and human spot-listen pass
- [ ] Zero polyphone/number/name errors; omissions re-synthesised
- [ ] Consistent chapter loudness, no clipping; ambience/music under voice
- [ ] Cover, chapter metadata, VTT/script and AI-synthesis label present
- [ ] Chapter audio/collection and show notes complete with per-chapter QC and licence ledger

## Input checklist: five things to gather before you start

- **Idea and script**: for Audiobook & Audio Drama, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Audiobook & Audio Drama: Local AI Video Pipeline (P21).
- **References and source assets**: for Audiobook & Audio Drama, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (All Apache-2.0/MIT or tool licences with no conditional model; SFX can be procedural, CC0 or hand-made.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Audiobook & Audio Drama, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `audiobook-audio-drama/brief.md`, `audiobook-audio-drama/prompts.csv`, `audiobook-audio-drama/audio/`, `audiobook-audio-drama/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Audiobook & Audio Drama, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Qwen3-TTS 0.6B CustomVoice (validated multi-voice) + Qwen3-TTS 1.7B (upgrade when weights ready) + VoxCPM2/CosyVoice 3 alternatives + Qwen3 14B chapter/dialogue markup + ACE-Step 1.5 + FFmpeg + ASR back-check. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | All Apache-2.0/MIT or tool licences with no conditional model; SFX can be procedural, CC0 or hand-made. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses one narrator voice plus limited SFX; tier C delivers single-voice reading with chapters only. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Text must be original, public domain or licensed; use built-in/own voices or written-consent clones only; never imitate real actors; music/SFX must be original or commercially licensed; cover/font rights clear; disclose AI voice in show notes and cover.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P21-audiobook-audio-drama-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Audiobook & Audio Drama: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P21-audiobook-audio-drama/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- Qwen3 repository: https://github.com/QwenLM/Qwen3
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Audiobook & Audio Drama
> Status note: this pipeline now ships a local ~58s multi-voice sample of Chapter 1 of the original story The Lighthouse Keeper’s Letter (MP4 + standalone MP3 + Chinese captions, 2026-12-29), upgraded from spec to evidence. Narrator Serena, Lin Bo (Uncle_Fu) and Shen He (Vivian) use built-in synthetic voices; the text is original fiction and no real voice is cloned. A full 8-minute multi-chapter edition awaits later production.
