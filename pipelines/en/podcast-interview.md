---
title: "Podcast, Interview & Roundtable: Local AI Video Pipeline (P15)"
summary: "Turn multi-person recordings or filmed interviews into a listenable audio episode, a subtitled video and vertical clips: protect the real speakers and context first, then add local transcription, chapters, dubbing and packaging."
lang: en
slug: pipeline-podcast-interview
section: pipelines
type: pipeline
pipeline_id: P15
pipeline_order: 15
pipeline_slug: podcast-interview
pipeline_group: dialogue
pipeline_status: evidence
premium_stack: "Qwen3-ASR 0.6B plus faster-whisper small cross-check + Qwen3 14B/8B for chapter and pull-quote candidates + Qwen3-TTS 0.6B CustomVoice (clearly labelled AI narration/synthetic branch only) + ACE-Step 1.5 + FFmpeg."
zero_stack: "The whole primary stack is free-commercial Apache-2.0/MIT models and tools with no conditional video model; Qwen-Image 2512 covers artwork and SVG/FFmpeg handles graphics."
budget_stack: "Tier B uses single-pass faster-whisper plus human proofing; tier C delivers audio-only episodes with static covers."
license_note: "Qwen3-ASR, faster-whisper, Qwen3, Qwen3-TTS, ACE-Step 1.5 and Qwen-Image 2512 are permissively licensed. Guest audio and portraits need written releases; no voice cloning of real people. Any H3 visuals stay on eligible-market routes only, not global defaults."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-29
last_verified: '2026-12-29'
review_due: '2027-06-29'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P15 · PODCAST, INTERVIEW & ROUNDTABLE"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-public-service","ai.pipeline-repurpose-clips"]
---
## Start with the answer (fit and anti-fit): how the podcast, interview & roundtable pipeline runs from brief to delivery

Interviews and roundtables live or die on who said what and whether context survives. Lock guest releases and a speaker roster first, then separate, denoise and transcribe, proof proper nouns and numbers, and only then cut audio, subtitled video and clips by chapter and hook.

- **Tier A primary (when conditions fit)**: Qwen3-ASR 0.6B plus faster-whisper small cross-check + Qwen3 14B/8B for chapter and pull-quote candidates + Qwen3-TTS 0.6B CustomVoice (clearly labelled AI narration/synthetic branch only) + ACE-Step 1.5 + FFmpeg.
- **Zero-condition fallback**: The whole primary stack is free-commercial Apache-2.0/MIT models and tools with no conditional video model; Qwen-Image 2512 covers artwork and SVG/FFmpeg handles graphics.
- **Tier B / C route**: Tier B uses single-pass faster-whisper plus human proofing; tier C delivers audio-only episodes with static covers.
- **Licence and market note**: Qwen3-ASR, faster-whisper, Qwen3, Qwen3-TTS, ACE-Step 1.5 and Qwen-Image 2512 are permissively licensed. Guest audio and portraits need written releases; no voice cloning of real people. Any H3 visuals stay on eligible-market routes only, not global defaults.

**Use it for**: two-person interviews, roundtables, podcasts and guest-led livestream replays. **Do not use it for**: fabricating interviews with real people or faking expert endorsements; multi-camera stage shows go to P18. **Prerequisite**: portrait, voice and content releases; human review of speaker separation and proper nouns; synthetic-voice branches must be labelled AI and never merged into the real guest track.

## Five steps to a reviewable first cut

1. Fill the brief: show format, runtime, guest releases, platforms and speaker roster. Keep the real recording master separate from any clearly labelled synthetic branch.
2. Lock three to five chapter questions and an opening hook. Build a proofing sheet for sensitive names, terms and numbers; never let the model invent facts.
3. Prepare a 16 kHz mono work track: denoise, de-ess, compress and normalise to separate podcast and video targets. Preserve the original master.
4. Cross-transcribe with Qwen3-ASR and faster-whisper; proof speaker turns, proper nouns, numbers, laughter and overlaps line by line; output SRT/VTT and word timing.
5. Cut a 60-90 second interview edit and three vertical clips by chapter. Add cover and AI disclosure, check context and loudness, deliver audio, video and clip list.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Podcast, Interview & Roundtable): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Podcast, Interview & Roundtable, if not, go straight to the fallback rather than shipping first and fixing rights later. For Podcast, Interview & Roundtable, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Show brief; Qwen3 8B gap check; release checklist | Human locks format, runtime, platforms and guest releases | Single interview trimmed to audio; roundtable split by chapter | No portrait/audio release means no edit; label synthetic branches separately |
| 01 Story | Human chapter design; Qwen3 14B/8B structure sparring | Human writes three to five chapter questions and an opening hook | Qwen3 8B suggests three alternate question orders | Questions serve the guest meaning; no baiting conflict or manufactured quotes |
| 02 Script | Outline template; Qwen3; names/terms sheet | Human outline + proper-noun sheet + sensitive-topic boundaries | Qwen3 14B polishes questions, never writes guest answers | Questions stay short and answerable; never attribute model guesses to guests |
| 03 Storyboard | Chapter sheet; timecode sheet; Qwen3 8B summaries | Chapter map + caption safe areas + vertical clip shot list | FFmpeg still cover + audio waveform visualiser | Lock structure by timecode before deciding visuals; clips keep context |
| 04 Keyframes | Qwen-Image 2512; SVG/FFmpeg graphics | Qwen-Image 2512 covers and chapter cards; licensed live footage for interviews | Solid/gradient still cover; never fake guest photos | Covers must not fake photos or institutions; people only from licensed footage |
| 05 Sound | Qwen3-ASR; faster-whisper; Qwen3-TTS; ACE-Step 1.5; FFmpeg | Real recording leads; dual ASR proofing; ACE-Step or licensed BGM | Single-pass faster-whisper proofing; voice-only version | Check podcast and video loudness separately; music never buries speech; label synthetic narration |
| 06 Shots | FFmpeg; SVG; licensed footage; no video diffusion | Licensed interview footage, screen capture, waveform and cover compositing | Audio-only with static chapter cards | No AI fake interviews or synthetic faces of real people; visuals serve information |
| 07 Edit | FFmpeg; Kdenlive/Shotcut | Chapter rough cut + 60-90 second edit + three vertical clips | Manual pacing polish; multilingual subtitle version | No out-of-context clips; keep guest audio; retain context sentence |
| 08 Finish | FFmpeg loudnorm; faster-whisper subtitles; SRT/VTT | MP3/WAV audio + 1080p subtitled video + vertical clips + cover | Audio-first delivery, video optional | Line-by-line proofing; zero name/number errors; separate loudness targets |
| 09 Delivery | Archive script; licence ledger; SHA-256; chapter file | Split audio, final mix, video, subtitles, clips, cover, licences and QC | Chapter Markdown for podcast hosts | Pack releases and model ledger; separate AI synthetic parts from real recording |

## Worked example and case review: what good looks like

For a 24-minute two-person interview: both guests sign releases; preserve a lossless master and a 16 kHz mono work track; cross-check 12 proper nouns with two ASR passes; cut a 75-second exchange and three 30-second vertical clips on budget, first failure and advice, each keeping the surrounding sentence. Synthetic narration appears only in a 5-second intro, labelled AI narration.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Clip goes viral but changes the meaning | Selecting lines by keywords or emotion only, dropping conditions | Keep at least one sentence of context before and after | Human re-listen against transcript; drop the clip if context fails |
| Speakers cross over and subtitles drift | Unstable diarisation or no human timecode check | Use speaker-labelled transcripts and align section by section | Keep overlapping speech with a simultaneous-speech tag |
| Synthetic narration is mistaken for the guest | Synthetic branch mixed into the real recording track | Export separately and label AI synthesis in the intro/notes | Check tracks before release; never replace real guest audio |

## Acceptance checklist

- [ ] Guest portrait, voice and content releases filed
- [ ] Transcript human-proofed with zero name/number/speaker errors
- [ ] Every vertical clip keeps context and does not distort meaning
- [ ] Real recording and synthetic narration/dubbing separated and labelled
- [ ] Audio and video loudness both pass with no clipping
- [ ] Deliver audio, subtitled video, three clips, cover, chapters and licence ledger

## Input checklist: five things to gather before you start

- **Idea and script**: for Podcast, Interview & Roundtable, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Podcast, Interview & Roundtable: Local AI Video Pipeline (P15).
- **References and source assets**: for Podcast, Interview & Roundtable, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (The whole primary stack is free-commercial Apache-2.0/MIT models and tools with no conditional video model; Qwen-Image 2512 covers artwork a) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Podcast, Interview & Roundtable, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `podcast-interview/brief.md`, `podcast-interview/prompts.csv`, `podcast-interview/audio/`, `podcast-interview/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Podcast, Interview & Roundtable, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Qwen3-ASR 0.6B plus faster-whisper small cross-check + Qwen3 14B/8B for chapter and pull-quote candidates + Qwen3-TTS 0.6B CustomVoice (clearly labelled AI narration/synthetic branch only) + ACE-Step 1.5 + FFmpeg. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | The whole primary stack is free-commercial Apache-2.0/MIT models and tools with no conditional video model; Qwen-Image 2512 covers artwork and SVG/FFmpeg handles graphics. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses single-pass faster-whisper plus human proofing; tier C delivers audio-only episodes with static covers. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Qwen3-ASR, faster-whisper, Qwen3, Qwen3-TTS, ACE-Step 1.5 and Qwen-Image 2512 are permissively licensed. Guest audio and portraits need written releases; no voice cloning of real people. Any H3 visuals stay on eligible-market routes only, not global defaults.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P15-podcast-interview-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Podcast, Interview & Roundtable: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P15-podcast-interview/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- Qwen3-ASR repository: https://github.com/QwenLM/Qwen3-ASR
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- faster-whisper repository: https://github.com/SYSTRAN/faster-whisper
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Podcast, Interview & Roundtable
> Status note: this pipeline now ships a local AI-synthesised fictional roundtable sample (67.5s horizontal + 29.8s vertical slice, poster and bilingual subtitles, 2026-12-29), upgraded from spec to evidence. All three guests are fictional characters voiced by built-in synthetic voices — not a real recording or interview. A licensed real recording can replace it through the same station workflow.
