---
title: "Music Video & Music Visuals: Local AI Video Pipeline (P8)"
summary: "Sound and picture are generated locally end to end: for sung songs, ① ACE-Step 1.5 XL Turbo, ② MiniMax Music 3 and ③ ACE Music V1 Flash all generate candidates from the same original lyrics for comparison (P8 vocal three-model comparison; Stable Audio 3 Medium is instrumental-only and not part of vocals). Then Qwen3-ForcedAligner 0.6B handles spoken lines (installed and tested locally; it degenerates on sung vocals, so sung lyrics use section blocks), Qwen-Image 2512/Edit 2511 sets the look, LTX-2.5 or the zero-condition stack generates beat-cut shots, and FFmpeg finishes the edit and bilingual subtitles. No ready-made MV or outside licensed track is required."
lang: en
slug: pipeline-music-video
section: pipelines
type: pipeline
pipeline_id: P8
pipeline_order: 8
pipeline_slug: music-video
pipeline_group: music
pipeline_status: evidence
premium_stack: "Atmosphere/concept route (preferred for public samples): ACE-Step 1.5 XL (MIT original song) + Qwen3-ForcedAligner + Qwen-Image 2512/Edit 2511 + LTX-2.5 (tier A, under US$10M, no regional exclusion) + FFmpeg beat edit; **for sung songs first compare ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash on the same original lyrics** (see `/en/models/audio/`), and route instrumental work to P23 four-model comparison including Stable Audio 3 Medium; performance/lip-sync routing is split by market at Station 06."
zero_stack: "Wan 2.2 5B + Kandinsky 6.0 (MIT audio-video/lip sync) + Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner; no region or revenue conditions."
budget_stack: "Tier B pairs Wan 2.2 5B at 720p + Kandinsky 6.0 with the original ACE-Step 1.5 song; tier C builds kinetic lyric typography over Qwen-Image key art with FFmpeg beat cuts and no video diffusion."
license_note: "Lyrics, arrangement and vocals are generated locally: ACE-Step 1.5 is MIT (the only model eligible for CC BY 4.0 free packs); HeartMuLa 3B is Apache-2.0, Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS are Apache-2.0. MiniMax Music 3 requires under US$20M with a visible MiniMax-Music3 credit and AI label. ACE Music V1 Flash requires under US$500K, ACE Music credit linked to https://acemusic.ai and no generation-first online service. Stable Audio 3 Medium is instrumental-only (under US$1M, register and display Powered by Stability AI), not part of the vocal comparison and not allowed in free packs. H3 requires under US$20M outside the US, EU, UK and South Korea with credit. LTX requires under US$10M and non-competition. Public samples prefer globally usable LTX-2.5 or the zero-condition stack, all logged in the licence ledger."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P8 · MUSIC VIDEO & MUSIC VISUALS"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-animation-comic","ai.pipeline-explainer-tutorial"]
---
## Start with the answer (fit and anti-fit): how the music video & music visuals pipeline runs from brief to delivery

A music video is not B-roll laid over someone else’s song: we write and generate the song ourselves, then retell its structure in pictures. Map BPM and sections before choosing the visual motif. From lyrics, composition and vocals to shots, edit, bilingual subtitles and mix, the whole chain runs locally; no ready-made MV or unverified outside track is used.

- **Tier A primary (when conditions fit)**: Atmosphere/concept route (preferred for public samples): ACE-Step 1.5 XL (MIT original song) + Qwen3-ForcedAligner + Qwen-Image 2512/Edit 2511 + LTX-2.5 (tier A, under US$10M, no regional exclusion) + FFmpeg beat edit; **for sung songs first compare ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash on the same original lyrics** (see `/en/models/audio/`), and route instrumental work to P23 four-model comparison including Stable Audio 3 Medium; performance/lip-sync routing is split by market at Station 06.
- **Zero-condition fallback**: Wan 2.2 5B + Kandinsky 6.0 (MIT audio-video/lip sync) + Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner; no region or revenue conditions.
- **Tier B / C route**: Tier B pairs Wan 2.2 5B at 720p + Kandinsky 6.0 with the original ACE-Step 1.5 song; tier C builds kinetic lyric typography over Qwen-Image key art with FFmpeg beat cuts and no video diffusion.
- **Licence and market note**: Lyrics, arrangement and vocals are generated locally: ACE-Step 1.5 is MIT (the only model eligible for CC BY 4.0 free packs); HeartMuLa 3B is Apache-2.0, Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS are Apache-2.0. MiniMax Music 3 requires under US$20M with a visible MiniMax-Music3 credit and AI label. ACE Music V1 Flash requires under US$500K, ACE Music credit linked to https://acemusic.ai and no generation-first online service. Stable Audio 3 Medium is instrumental-only (under US$1M, register and display Powered by Stability AI), not part of the vocal comparison and not allowed in free packs. H3 requires under US$20M outside the US, EU, UK and South Korea with credit. LTX requires under US$10M and non-competition. Public samples prefer globally usable LTX-2.5 or the zero-condition stack, all logged in the licence ledger.

**Use it for**: original-song music videos, lyric visuals, instrumental concept films and locally generated performance visuals (no real-person cloning). **Do not use it for**: covers, samples or commercial tracks without confirmed composition, master and performance rights, or copying an existing MV shot for shot. **Prerequisite**: lyrics, music arrangement and vocals are locally generated with run records; H3 performance shots available by default to the limited non-US/EU/UK/KR operator (never on global public pages) (not targeted at the US, EU, UK or South Korea), under US$20M with credit; for public-site samples the defaults are LTX-2.5 for atmosphere and the H3 + LTX-2.5 split for performance-led cuts, with the zero-condition stack as fallback.

## Five steps to a reviewable first cut

1. Define the original song and visual concept first: theme, genre, lyrics, BPM, natural duration and aspect ratio; list local models and the licence ledger. Do not look for a ready-made MV or outside song.
2. For sung songs, run ① ACE-Step 1.5 XL Turbo / ② MiniMax Music 3 / ③ ACE Music V1 Flash on the same original lyrics with at least 3 seeds each and choose per brief using the automated/rule-based comparison in `/en/models/audio/`, keeping stems, prompts and seeds; measure spoken voice-over spans with Qwen3-ForcedAligner 0.6B; for sung lyrics the aligner degenerated locally, so use section blocks or manual listening and never claim 0.2s word-level sync.
3. Map sections and one visual motif each (intro, verse, pre-chorus, chorus, bridge, outro), with a clear escalation point per section. Mark BPM and beats: 2-4 seconds per shot in verses, 1-3 seconds in choruses.
4. Create five key visuals plus six to ten singer or character references with Qwen-Image 2512/Edit 2511. Use LTX-2.5 for atmosphere and story, H3 for performance/lip sync on the limited non-US/EU/UK/KR route (never on global public pages) (under US$20M, with credit), and Kandinsky/Wan for the zero-condition route.
5. Cut on beats in FFmpeg and mix the generated stems, leaving one beat of air before the chorus. Zero lyric typos; spoken subtitle cues within 0.3 seconds; sung lyric blocks explicitly labelled. Export landscape master, vertical 9:16 and bilingual lyric versions with generation records and licence ledger.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Music Video & Music Visuals): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Music Video & Music Visuals, if not, go straight to the fallback rather than shipping first and fixing rights later. For Music Video & Music Visuals, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual brief; Qwen3; original-song brief; licence table and generation record | Manual brief: original theme, genre, lyric direction, natural duration and aspect + target market | Qwen3 8B gap check | Start from an original song, not a ready-made MV or outside track. Verify each model’s licence terms and distribution regions before production. |
| 01 Story | Human listening and section map; Qwen3 14B/8B; Qwen2.5 | Human map: intro, verse, pre-chorus, chorus, bridge, outro + one visual motif per section | Qwen3 8B drafts three concepts | Find the chorus memory point first, then write the verse build. The pictures retell the song rather than decorate it. |
| 02 Script | Lyrics and concept script template; ACE-Step 1.5/XL; Qwen3; Qwen3-ForcedAligner for spoken lines, section blocks or manual timing for sung lyrics | Original lyrics + ACE-Step 1.5 XL (MIT) local song and stems + human visual script + Qwen3-ForcedAligner 0.6B (tested on speech; falls back to blocks on singing) | HeartMuLa 3B; MiniMax Music 3 under US$20M with credit; Qwen3 8B polish | Write lyrics to the beat and generate the song locally. Each section states scene, character, palette, camera move and beat cue; spoken subtitle cues within 0.3 seconds; sung lyrics use labelled section blocks. |
| 03 Storyboard | Beat-mapped shot list; Qwen3; Qwen2.5 | Manual board: 2-4 seconds per shot in verses, 1-3 seconds in choruses, stylised montage in breaks | Qwen3 8B polish | Mark BPM, beats and cuts. Escalate scale and lighting in choruses and keep character, wardrobe and colour IDs continuous. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; FLUX 3 Klein (under US$5M); MiniMax-H3-Image (default non-US/EU/UK/KR limited regions); Z-Image Turbo; MOSS-Image | Qwen-Image 2512 key visuals and character plates + Qwen-Image-Edit 2511 locks the look | FLUX 3 Klein under US$5M multi-reference; H3-Image default non-US/EU/UK/KR limited regions; Z-Image Turbo drafts | Unify visuals first: five key visuals plus six to ten singer or character references. Do not copy existing music-video shots or celebrity likenesses. |
| 05 Voice and sound | ACE-Step 1.5/XL; MiniMax Music 3 (under US$20M); ACE Music V1 Flash (under US$500K); Stable Audio 3 Medium (instrumental only, under US$1M); HeartMuLa 3B; MOSS-SoundEffect; Qwen3-ASR/ForcedAligner; Qwen3-TTS for spoken lines | Original song and stems generated locally with ACE-Step 1.5 XL (MIT); MOSS or procedural effects; for sung songs compare ACE-Step / MiniMax Music 3 / ACE Music V1 Flash on the same lyrics | HeartMuLa 3B (Apache-2.0); MiniMax Music 3 or ACE Music V1 Flash when conditions fit and a full vocal song is needed; Qwen3-ForcedAligner; Qwen3-TTS for short spoken lines | No outside track: generate music, vocals and backing locally and keep prompts, seeds and stems. Run all three vocal models on the same original lyrics for comparison; Stable Audio 3 Medium is instrumental only. Log every generation and licence. |
| 06 Shot generation | LTX-2.5; MiniMax H3; Kandinsky 6.0; Wan 2.2 5B; LongCat-Video; Ovi; Wan 2.2 S2V | Atmosphere or concept (primary): LTX-2.5 on tier A under US$10M, no regional exclusion. Performance and lip sync (limited non-US/EU/UK/KR route (never on global public pages), under US$20M, with credit): MiniMax H3 | Kandinsky 6.0 MIT with audio and lip sync; Wan 2.2 5B zero-condition/tier B; LongCat-Video MIT long takes; Ovi Apache audio-video | Generate every shot locally; never mix in footage from an existing MV. For atmosphere, story or dance, LTX offers continuity and no regional exclusion. For singing or lip sync on the limited non-US/EU/UK/KR route (never on global public pages), H3 does it with less work. For US/EU/UK/KR-targeted releases use LTX-2.5 or the zero-condition stack. Do not force lip sync on non-vocal shots. |
| 07 Edit | FFmpeg; DaVinci Resolve optional for grading; Kdenlive/Shotcut; Blender optional | FFmpeg beat slicing and mix aligned to the locally generated original song and stems | Resolve grading optional; Kdenlive fine cut | Cuts land on beats and accents, with one beat of air before the chorus. Keep one palette throughout and never bury the lead vocal. |
| 08 Finish | Qwen3-ForcedAligner 0.6B (tested on speech); FFmpeg loudnorm; SeedVR2; OFL fonts | FFmpeg bilingual lyric subtitles + grade + loudness; landscape master, vertical 9:16 and lyric version | Qwen3-ASR lyric check; SeedVR2 clarity | Zero lyric typos; spoken subtitle cues within 0.3s, and sung lyric blocks labelled honestly. Restage vertical rather than cropping the master. Use key art for the cover and label AI-generated music and visuals. |
| 09 Delivery | Archive script; generation record and stems; prompts and seeds; licence ledger; decision-log | Six deliverables + original song stems + generation record + lyric timecode + key visuals and character plates + bilingual versions | Multilingual subtitle versions | No incoming or ready-made MV is processed; this pipeline is self-generated end to end. Backfill each station with actual choices, rejections, measurements and licence evidence. |

## Worked example and case review: what good looks like

The sample run for this pipeline is the original dream-pop piece Last Tram: ACE-Step 1.5 XL writes and renders a 34-second song (MIT) from original lyrics about a rainy-night tram and city glimmers, and Qwen-Image 2512 produces the 1280×720 rain-streaked tram-window anchor. LTX-2.5 (primary for rainy-night atmosphere) and MiniMax H3 (performance A/B, available by default to the limited non-US/EU/UK/KR operator (never on global public pages) with credit) each render a 5-second shot from the same anchor and brief. The standard cut now live is a 16.8-second evidence edit (2.4 s title + 4.8 s × 2 flagship shots + 2.6 s anchor still + 2.2 s end card) with bilingual narration/subtitles and an excerpt of the original song, plus four branches: English cut, flagship swap, vertical 9:16 and zero-condition stack. On 29 December 2026 a full 48-second cut of Last Tram was finished: 3.5s title card + eight 5s shots (six LTX-2.5 plus two MiniMax H3) + 4.5s end card, with a 48-second ACE-Step 1.5 XL original song (82 bpm, E minor, 18 lyric lines). Qwen3-ForcedAligner 0.6B is installed and tested: it works on spoken VO (10 lines measured), but degenerated on the 48s sung vocal (all-zero or an 11s span for one character), so the film uses five section-block lyric subtitles and explicitly says they are not line-synced. All music, images and subtitles are generated locally; no ready-made MV, outside song or third-party footage is used.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Lyrics drift from the vocal or the beat | Estimating timestamps from ASR alone without word-level alignment | Use ForcedAligner for spoken VO; for singing it degenerated locally, so use section blocks or manual timing | Spoken cues within 0.3s; never claim line sync for sung blocks |
| The finished MV is accused of music infringement | Unlicensed outside song, sample or footage slipped in | Take it down and replace with locally generated ACE-Step/HeartMuLa original music and visuals | Audit prompts, seeds and stems, log the licence ledger and add AI labels |
| The chorus has less impact than the verse | Visual motif never escalates with the song structure | Design a stronger chorus key visual, light and camera move | Redistribute shot density and palette contrast |

## Acceptance checklist

- [ ] Lyrics, arrangement and vocals generated locally with prompts, seeds, stems and run records archived
- [ ] Zero lyric typos; spoken subtitle cues within 0.3 seconds; sung lyrics use labelled blocks or manual timing.
- [ ] Verse, chorus and bridge shot density and palette serve the song structure
- [ ] Key cuts land on beats or accents with air before the chorus
- [ ] Music and mix are complete and clear with no unlicensed outside track or sample
- [ ] Landscape, 9:16 and bilingual lyric versions exported and labelled AI-generated

## Input checklist: five things to gather before you start

- **Idea and script**: for Music Video & Music Visuals, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Music Video & Music Visuals: Local AI Video Pipeline (P8).
- **References and source assets**: for Music Video & Music Visuals, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 5B + Kandinsky 6.0 (MIT audio-video/lip sync) + Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner; no region or revenue condit) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Music Video & Music Visuals, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `music-video/brief.md`, `music-video/prompts.csv`, `music-video/audio/`, `music-video/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Music Video & Music Visuals, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | ACE-Step 1.5 XL original song (MIT) + Qwen3-TTS 0.6B lyric read-through + Qwen3-ForcedAligner 0.6B (installed and tested: works for spoken narration, degenerates on the 48s sung vocal, so falls back to labelled section blocks) + Qwen-Image 2512 + LTX-2.5 (atmosphere/concept primary, under US$10M) + MiniMax H3 (performance/sync A/B, limited non-US/EU/UK/KR operator (never on global public pages) default, under US$20M, credit) + FFmpeg beat edits; zero-condition fallback Wan 2.2 5B. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 5B + Kandinsky 6.0 (MIT audio-video/lip sync) + Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner; no region or revenue conditions. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B pairs Wan 2.2 5B at 720p + Kandinsky 6.0 with the original ACE-Step 1.5 song; tier C builds kinetic lyric typography over Qwen-Image key art with FFmpeg beat cuts and no video diffusion. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Lyrics, arrangement and vocals are generated locally: ACE-Step 1.5 is MIT, HeartMuLa 3B is Apache-2.0, Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS are Apache-2.0. MiniMax Music 3 requires under US$20M with a visible MiniMax-Music3 credit and AI label. H3 is available by default to the limited non-US/EU/UK/KR operator (never on global public pages), under US$20M with a visible credit. LTX requires under US$10M and non-competition. Dual flagships are chosen by station fit (LTX-2.5 for atmosphere/concept, H3 for performance/sync), all logged in the licence ledger.

<!-- VOCAL-BENCH-RESULTS -->
**Measured results added 2026-12-30 (vocal songs three-model: AI multi-dimensional automated checks + rule-based scoring, not a human listening panel)**: ① ACE-Step 1.5 XL Turbo, ② MiniMax Music 3 and ③ ACE Music V1 Flash completed V01–V08 = 8 original song briefs × 3 seeds = **72 runs**, all on the same original lyrics, genre/BPM/structure/target duration; ASR/lyric recall checks diction and omissions and failed takes are kept honestly. **Stable Audio 3 Medium is instrumental-only and not part of this vocal comparison** (see [P23](/en/pipelines/instrumental-score/) for the instrumental four-model B01–B10 run).

- **Automated score overview (vocal performance + song structure & hook + 6 shared dimensions)**: ACE-Step 1.5 XL Turbo (avg 4.47, QC pass 20/24, ASR missed/anomalous 4); MiniMax Music 3 (avg 4.53, QC pass 24/24, ASR missed/anomalous 0); ACE Music V1 Flash (avg 4.45, QC pass 23/24, ASR missed/anomalous 1).
- **Top model per brief (compared within the same brief, no overall champion)**: V01 Pop ballad→MiniMax Music 3 (4.58); V02 Campus folk→MiniMax Music 3 (4.54); V03 Guofeng pop→ACE-Step 1.5 XL Turbo (4.65); V04 Anthem rock→MiniMax Music 3 (4.56); V05 Electronic dance→MiniMax Music 3 (4.50); V06 Children's picture-book song→MiniMax Music 3 (4.48); V07 Brand jingle (bilingual)→MiniMax Music 3 (4.54); V08 Public-good anthem→ACE Music V1 Flash (4.50).
- **Per-brief listening, five shortlisted demos per model, selection matrix and credit templates**: see [/en/models/audio/](/en/models/audio/); per-task metrics in `generator/v5/audio-benchmark/audio-benchmark.json` and `audio-analysis-vocal.json`; mastering log `mastering-vocal.json`; local anonymous blind console `generator/v5/audio-benchmark/blind-test-vocal.html`.
- **Licence boundary**: only ACE-Step 1.5 (MIT) output may enter CC BY 4.0 free packs; MiniMax Music 3 and ACE Music V1 Flash outputs appear only in TVCN self-produced samples and this comparison (0 entries in free packs); never imitate real singers or existing copyrighted melodies.
<!-- /VOCAL-BENCH-RESULTS -->

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P8-music-video-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Music Video & Music Visuals: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P8-music-video/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- ACE-Step repository: https://github.com/ace-step/ACE-Step
- HeartMuLa / heartlib repository: https://github.com/HeartMuLa/heartlib
- MiniMax Music 3 tutorial: https://docs.comfy.org/tutorials/audio/minimax/minimax-music-3
- LTX-2.5 licence: https://ltx.io/model/license
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Music Video & Music Visuals
> Status note (Music Video & Music Visuals): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
