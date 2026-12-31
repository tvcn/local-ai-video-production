---
title: "Game Highlights, Streams & Virtual Presenters: Local AI Video Pipeline (P22)"
summary: "Use owned or licensed screen recordings and livestream replays to cut 30-90 second highlights or presenter segments: local ASR captions, event/highlight selection assists, vertical tracking crops and virtual-avatar packaging; never fake gameplay, records or real streamers."
lang: en
slug: pipeline-game-stream-vtuber
section: pipelines
type: pipeline
pipeline_id: P22
pipeline_order: 22
pipeline_slug: game-stream-vtuber
pipeline_group: live-audio
pipeline_status: evidence
premium_stack: "Real screen capture/replay + FFmpeg editing and vertical tracking + Qwen3-ASR/faster-whisper captions + Qwen3 14B/8B highlight candidates and titles + Qwen-Image 2512 covers/title cards + ACE-Step 1.5 original intro (or licensed game audio)."
zero_stack: "Editing, captions, covers and score are permissively licensed; avatar lip-sync only with ready, cleared models such as LongCat-Video-Avatar 1.6, otherwise no lip-sync is promised."
budget_stack: "Tier B uses clip cuts with static captions/covers; tier C is basic gameplay curation and editing without avatar commentary or motion graphics."
license_note: "Gameplay, stream footage, music and avatar need ownership or permission and must follow publisher content policy; never fake gameplay/records; AI only handles captions, titles, covers, original music and licensed avatar speech; regional-excluded models such as H3 stay off global defaults and the free asset library; label AI/concept shots."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-29
last_verified: '2026-12-29'
review_due: '2027-06-29'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P22 · GAME HIGHLIGHTS, STREAMS & VIRTUAL PRESENTERS"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-audiobook-audio-drama"]
---
## Start with the answer (fit and anti-fit): how the game highlights, streams & virtual presenters pipeline runs from brief to delivery

Game highlights persuade through real play and real reactions. Clear gameplay/music/stream rights first, locate highlight windows from event logs or audio peaks, human-check play and context, then finish with fast cutting, captions, vertical tracking and virtual-presenter packaging.

- **Tier A primary (when conditions fit)**: Real screen capture/replay + FFmpeg editing and vertical tracking + Qwen3-ASR/faster-whisper captions + Qwen3 14B/8B highlight candidates and titles + Qwen-Image 2512 covers/title cards + ACE-Step 1.5 original intro (or licensed game audio).
- **Zero-condition fallback**: Editing, captions, covers and score are permissively licensed; avatar lip-sync only with ready, cleared models such as LongCat-Video-Avatar 1.6, otherwise no lip-sync is promised.
- **Tier B / C route**: Tier B uses clip cuts with static captions/covers; tier C is basic gameplay curation and editing without avatar commentary or motion graphics.
- **Licence and market note**: Gameplay, stream footage, music and avatar need ownership or permission and must follow publisher content policy; never fake gameplay/records; AI only handles captions, titles, covers, original music and licensed avatar speech; regional-excluded models such as H3 stay off global defaults and the free asset library; label AI/concept shots.

**Use it for**: owned gameplay capture, licensed replay and owned/licensed virtual-avatar commentary and highlights. **Do not use it for**: unlicensed game cinematics/music/events, fake gameplay, stats, ranks or gacha results, impersonating streamers/players, or donation fraud. **Prerequisite**: check game/music rights and platform policy; avatar copyright/trademark clearance; label concept footage; mark AI visuals clearly.

## Five steps to a reviewable first cut

1. Confirm capture source, game/music/stream rights, avatar permission and platform rules; build an asset ledger and a do-not-publish list.
2. Find 5-10 highlight candidates from event logs, audio peaks, chat timestamps; human-review play and context; keep three.
3. Write titles/commentary: facts first (game, mode, action), then hook; never exaggerate rank, win rate or gacha results.
4. Cut 30-90 seconds in FFmpeg, track/zoom the subject for vertical and keep caption safe areas; covers/title cards from Qwen-Image 2512 or real keyframes.
5. Make virtual-presenter segments separately: licensed avatar + ready lip-sync/motion or static illustration + voice; check captions, sync, rights and AI labels before delivery.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Game Highlights, Streams & Virtual Presenters): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Game Highlights, Streams & Virtual Presenters, if not, go straight to the fallback rather than shipping first and fixing rights later. For Game Highlights, Streams & Virtual Presenters, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Rights sheet; platform policy; Qwen3 8B gap check | Human confirms game/music/capture/avatar rights and release scope | Owned capture only, no avatar | No unlicensed esports/game cinematics; never fake gameplay or records |
| 01 Story | Event logs/timecodes; Qwen3 14B/8B highlight candidates | Human picks three highlights: action, reaction, result in 30-90 seconds | Chronological best-of | Highlights must be real; no fabricated causality or win rates |
| 02 Script | Capture; title template; Qwen3; VO template | Human writes factual title + one or two commentary lines; no invented ranks/data | Captions only, no voice | Never impersonate pros/streamers; no gacha/rank promises |
| 03 Storyboard | Highlight timecode sheet; vertical framing sheet; event list | Landscape highlight + vertical subject tracking/zoom + caption safe zones | Landscape source only | Keep key UI/health/actions visible; cropping never fakes results |
| 04 Keyframes | Real gameplay keyframes; Qwen-Image 2512 covers | Real highlight frame or Qwen-Image 2512 concept cover + title | Solid title card + game name | Covers never pretend to be in-game screenshots; no unlicensed characters/logos |
| 05 Sound | Game audio (licensed/policy-compliant); Qwen3-TTS; ACE-Step 1.5; FFmpeg | Game audio/licensed music + Qwen3-TTS VO + ACE-Step original intro | Muted + captions; keep original commentary | Game audio/music must comply; VO never impersonates a real streamer; unify loudness |
| 06 Shots | Real capture leads; licensed avatar; ready Avatar model optional | Real highlight edit + licensed avatar still/motion/VO segment | No avatar, gameplay only | No fake gameplay/gacha/records; disclose AI avatar and never pass as a real person |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; vertical tracking script | Fast highlight cutting + vertical reframing + captions/SFX beats | Full replay clip | Never cut to imply false causality; keep context and real outcome |
| 08 Finish | FFmpeg; captions; cover; loudnorm | 16:9 + 9:16 + cover + SRT + release copy | Vertical short only | Captions clear of action/UI; platform bitrate and loudness; state capture/licence source |
| 09 Delivery | Rights ledger; highlight timecodes; SHA-256; QC | Film, vertical, cover, captions, VO script, sources and AI label | Multi-platform pack | Pack game/music/avatar permissions; never claim official partnership without authorisation |

## Worked example and case review: what good looks like

For a 40-minute owned replay with event logs: mark six kill/turnaround windows, human-select three 20-35 second highlights. Each gets three factual lines (what happened, why it matters, result) plus a three-second hook. Vertical crops keep health bars and key UI; avatar segment uses an owned illustration with Qwen3-TTS voice only, no fake gameplay/gacha animation, and an end card crediting the game publisher for gameplay footage.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Concept shots feel like fake gameplay | AI concept footage mixed into gameplay without labels | Number real capture separately and add AI concept corner label | Shot-check before release and list which shots are concept |
| Only wins remain, viewers call it fake | Jump cuts hide prerequisites or losses | Keep setup and outcome; never manufacture causality | Let key moments play continuously; no jump-cut fake hits or wins |
| Game music/audio gets copyright-struck | Using unlicensed commercial music or publisher audio | Follow platform/publisher policy or replace with ACE-Step original | Keep policy evidence and run platform music checks before release |

## Acceptance checklist

- [ ] Gameplay, music, stream and avatar permissions/policy basis filed
- [ ] Highlights are real and continuous; no fake gameplay, records, gacha or causality
- [ ] Vertical keeps key UI/action; captions never cover game info
- [ ] AI concept shots and virtual presenter clearly labelled, never impersonating a real streamer
- [ ] Music/game audio balanced; copyright and platform policy checked
- [ ] Landscape/vertical, cover, SRT, VO script, rights ledger and QC delivered

## Input checklist: five things to gather before you start

- **Idea and script**: for Game Highlights, Streams & Virtual Presenters, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Game Highlights, Streams & Virtual Presenters: Local AI Video Pipeline (P22).
- **References and source assets**: for Game Highlights, Streams & Virtual Presenters, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Editing, captions, covers and score are permissively licensed; avatar lip-sync only with ready, cleared models such as LongCat-Video-Avatar ) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Game Highlights, Streams & Virtual Presenters, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `game-stream-vtuber/brief.md`, `game-stream-vtuber/prompts.csv`, `game-stream-vtuber/audio/`, `game-stream-vtuber/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Game Highlights, Streams & Virtual Presenters, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Real screen capture/replay + FFmpeg editing and vertical tracking + Qwen3-ASR/faster-whisper captions + Qwen3 14B/8B highlight candidates and titles + Qwen-Image 2512 covers/title cards + ACE-Step 1.5 original intro (or licensed game audio). | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Editing, captions, covers and score are permissively licensed; avatar lip-sync only with ready, cleared models such as LongCat-Video-Avatar 1.6, otherwise no lip-sync is promised. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses clip cuts with static captions/covers; tier C is basic gameplay curation and editing without avatar commentary or motion graphics. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Gameplay, stream footage, music and avatar need ownership or permission and must follow publisher content policy; never fake gameplay/records; AI only handles captions, titles, covers, original music and licensed avatar speech; regional-excluded models such as H3 stay off global defaults and the free asset library; label AI/concept shots.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P22-game-stream-vtuber-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Game Highlights, Streams & Virtual Presenters: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P22-game-stream-vtuber/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- FFmpeg official site: https://ffmpeg.org/
- Qwen3-ASR repository: https://github.com/QwenLM/Qwen3-ASR
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Game Highlights, Streams & Virtual Presenters
> Status note: this pipeline now ships a local ~35s concept presenter segment with original avatar Mira (2026-12-29), upgraded from spec to evidence. The avatar is an original Qwen-Image fictional character and the voice is built-in Vivian; it demonstrates presenting, captions and packaging only, with no gameplay footage and no fabricated records. We do not generate fake gameplay; the 45s highlight awaits owned capture.
