---
title: "Music Video & Music Visuals: Local AI Video Pipeline (P8)"
summary: "Sound and picture are generated locally end to end: compose the original song with MIT-licensed ACE-Step 1.5 XL, design the look with Qwen-Image 2512, generate shots with LTX-2.5 (atmosphere) and MiniMax H3 (performance/sync A/B; Shanghai-operator default, under US$20M, credit), and finish with FFmpeg beat cuts and bilingual lyric subtitles. Qwen3-ForcedAligner word timing is a plan only (not installed locally; the sample uses ACE-Step beat timing plus manual cuts). No ready-made MV or outside licensed track is required."
lang: en
slug: pipeline-music-video
section: pipelines
type: pipeline
pipeline_id: P8
pipeline_order: 8
pipeline_slug: music-video
pipeline_group: music
pipeline_status: spec
premium_stack: "ACE-Step 1.5 XL original song (MIT) + Qwen3-TTS 0.6B lyric read-through + Qwen3-ForcedAligner timing plan (not installed locally; the sample uses ACE-Step beat timing and manual cuts) + Qwen-Image 2512 + LTX-2.5 (atmosphere/concept primary, under US$10M) + MiniMax H3 (performance/sync A/B, Shanghai operator default, under US$20M, credit) + FFmpeg beat edits; zero-condition fallback Wan 2.2 5B."
zero_stack: "Wan 2.2 5B + Kandinsky 6.0 (MIT audio-video/lip sync) + Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner; no region or revenue conditions."
budget_stack: "Tier B pairs Wan 2.2 5B at 720p + Kandinsky 6.0 with the original ACE-Step 1.5 song; tier C builds kinetic lyric typography over Qwen-Image key art with FFmpeg beat cuts and no video diffusion."
license_note: "Lyrics, arrangement and vocals are generated locally: ACE-Step 1.5 is MIT, HeartMuLa 3B is Apache-2.0, Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS are Apache-2.0. MiniMax Music 3 requires under US$20M with a visible MiniMax-Music3 credit and AI label. H3 is available by default to the Shanghai-based operator, under US$20M with a visible credit. LTX requires under US$10M and non-competition. Dual flagships are chosen by station fit (LTX-2.5 for atmosphere/concept, H3 for performance/sync), all logged in the licence ledger."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-28"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P8 · MUSIC VIDEO & MUSIC VISUALS"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-animation-comic","ai.pipeline-explainer-tutorial"]
---
## Start with the answer: how the music video & music visuals pipeline runs from brief to delivery

A music video is not B-roll laid over someone else’s song: we write and generate the song ourselves, then retell its structure in pictures. Map BPM and sections before choosing the visual motif. From lyrics, composition and vocals to shots, edit, bilingual subtitles and mix, the whole chain runs locally; no ready-made MV or unverified outside track is used.

- **Tier A primary (when conditions fit)**: ACE-Step 1.5 XL original song (MIT) + Qwen3-TTS 0.6B lyric read-through + Qwen3-ForcedAligner timing plan (not installed locally; the sample uses ACE-Step beat timing and manual cuts) + Qwen-Image 2512 + LTX-2.5 (atmosphere/concept primary, under US$10M) + MiniMax H3 (performance/sync A/B, Shanghai operator default, under US$20M, credit) + FFmpeg beat edits; zero-condition fallback Wan 2.2 5B.
- **Zero-condition fallback**: Wan 2.2 5B + Kandinsky 6.0 (MIT audio-video/lip sync) + Qwen-Image 2512 + ACE-Step 1.5/XL + Qwen3-ForcedAligner; no region or revenue conditions.
- **Tier B / C route**: Tier B pairs Wan 2.2 5B at 720p + Kandinsky 6.0 with the original ACE-Step 1.5 song; tier C builds kinetic lyric typography over Qwen-Image key art with FFmpeg beat cuts and no video diffusion.
- **Licence and market note**: Lyrics, arrangement and vocals are generated locally: ACE-Step 1.5 is MIT, HeartMuLa 3B is Apache-2.0, Qwen3-ForcedAligner/Qwen-Image/Qwen3-TTS are Apache-2.0. MiniMax Music 3 requires under US$20M with a visible MiniMax-Music3 credit and AI label. H3 is available by default to the Shanghai-based operator, under US$20M with a visible credit. LTX requires under US$10M and non-competition. Dual flagships are chosen by station fit (LTX-2.5 for atmosphere/concept, H3 for performance/sync), all logged in the licence ledger.

**Use it for**: original-song music videos, lyric visuals, instrumental concept films and locally generated performance visuals (no real-person cloning). **Do not use it for**: covers, samples or commercial tracks without confirmed composition, master and performance rights, or copying an existing MV shot for shot. **Prerequisite**: lyrics, music arrangement and vocals are locally generated with run records; H3 performance shots available by default to the Shanghai-based operator (not targeted at the US, EU, UK or South Korea), under US$20M with credit; for public-site samples the defaults are LTX-2.5 for atmosphere and the H3 + LTX-2.5 split for performance-led cuts, with the zero-condition stack as fallback.

## Five steps to a reviewable first cut

1. Define the original song and visual concept first: theme, genre, lyrics, BPM, natural duration and aspect ratio; list local models and the licence ledger. Do not look for a ready-made MV or outside song.
2. Generate the original song locally with ACE-Step 1.5/XL (or instrumental first, then vocals), keeping stems, prompts and seeds; align lyrics with Qwen3-ForcedAligner and proofread by hand.
3. Map sections and one visual motif each (intro, verse, pre-chorus, chorus, bridge, outro), with a clear escalation point per section. Mark BPM and beats: 2-4 seconds per shot in verses, 1-3 seconds in choruses.
4. Create five key visuals plus six to ten singer or character references with Qwen-Image 2512/Edit 2511. Use LTX-2.5 for atmosphere and story, H3 for performance/lip sync on the default Shanghai-operator route (under US$20M, with credit), and Kandinsky/Wan for the zero-condition route.
5. Cut on beats in FFmpeg and mix the generated stems, leaving one beat of air before the chorus. Zero lyric typos, timestamps within 0.2 seconds. Export landscape master, vertical 9:16 and bilingual lyric versions with generation records and licence ledger.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this: the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. If not, go straight to the fallback rather than shipping first and fixing rights later. Do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual brief; Qwen3; original-song brief; licence table and generation record | Manual brief: original theme, genre, lyric direction, natural duration and aspect + target market | Qwen3 8B gap check | Start from an original song, not a ready-made MV or outside track. Verify each model’s licence terms and distribution regions before production. |
| 01 Story | Human listening and section map; Qwen3 14B/8B; Qwen2.5 | Human map: intro, verse, pre-chorus, chorus, bridge, outro + one visual motif per section | Qwen3 8B drafts three concepts | Find the chorus memory point first, then write the verse build. The pictures retell the song rather than decorate it. |
| 02 Script | Lyrics and concept script template; ACE-Step 1.5/XL; Qwen3; Qwen3-ForcedAligner | Original lyrics + ACE-Step 1.5 XL (MIT) local song and stems + human visual script + Qwen3-ForcedAligner word timing | HeartMuLa 3B; MiniMax Music 3 under US$20M with credit; Qwen3 8B polish | Write lyrics to the beat and generate the song locally. Each section states scene, character, palette, camera move and beat cue; target lyric timing accuracy of 0.2 seconds or better. |
| 03 Storyboard | Beat-mapped shot list; Qwen3; Qwen2.5 | Manual board: 2-4 seconds per shot in verses, 1-3 seconds in choruses, stylised montage in breaks | Qwen3 8B polish | Mark BPM, beats and cuts. Escalate scale and lighting in choruses and keep character, wardrobe and colour IDs continuous. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; FLUX 3 Klein (under US$5M); MiniMax-H3-Image (default Shanghai-operator regions); Z-Image Turbo; MOSS-Image | Qwen-Image 2512 key visuals and character plates + Qwen-Image-Edit 2511 locks the look | FLUX 3 Klein under US$5M multi-reference; H3-Image default Shanghai-operator regions; Z-Image Turbo drafts | Unify visuals first: five key visuals plus six to ten singer or character references. Do not copy existing music-video shots or celebrity likenesses. |
| 05 Voice and sound | ACE-Step 1.5/XL; HeartMuLa 3B; MiniMax Music 3 (under US$20M); Stable Audio 3 (under US$1M); MOSS-SoundEffect; Qwen3-ASR/ForcedAligner; Qwen3-TTS for spoken lines | Original song and stems generated locally with ACE-Step 1.5 XL (MIT); MOSS or procedural effects | HeartMuLa 3B (Apache-2.0); MiniMax Music 3 when conditions fit and a full vocal song is needed; Qwen3-ForcedAligner; Qwen3-TTS for short spoken lines | No outside track: generate music, vocals and backing locally and keep prompts, seeds and stems. Use Music 3 for full vocal songs only under US$20M with credit; log every generation and licence. |
| 06 Shot generation | LTX-2.5; MiniMax H3; Kandinsky 6.0; Wan 2.2 5B; LongCat-Video; Ovi; Wan 2.2 S2V | Atmosphere or concept (primary): LTX-2.5 on tier A under US$10M, no regional exclusion. Performance and lip sync (Shanghai-operator default, under US$20M, with credit): MiniMax H3 | Kandinsky 6.0 MIT with audio and lip sync; Wan 2.2 5B zero-condition/tier B; LongCat-Video MIT long takes; Ovi Apache audio-video | Generate every shot locally; never mix in footage from an existing MV. For atmosphere, story or dance, LTX offers continuity and no regional exclusion. For singing or lip sync on the Shanghai-operator default route, H3 does it with less work. For US/EU/UK/KR-targeted releases use LTX-2.5 or the zero-condition stack. Do not force lip sync on non-vocal shots. |
| 07 Edit | FFmpeg; DaVinci Resolve optional for grading; Kdenlive/Shotcut; Blender optional | FFmpeg beat slicing and mix aligned to the locally generated original song and stems | Resolve grading optional; Kdenlive fine cut | Cuts land on beats and accents, with one beat of air before the chorus. Keep one palette throughout and never bury the lead vocal. |
| 08 Finish | Qwen3-ForcedAligner lyric timecode; faster-whisper; FFmpeg loudnorm; SeedVR2/SeedVR2; OFL fonts | FFmpeg bilingual lyric subtitles + grade + loudness; landscape master, vertical 9:16 and lyric version | Qwen3-ASR lyric check; SeedVR2 clarity | Zero lyric typos and accurate timing. Restage vertical rather than cropping the master. Use key art for the cover and label AI-generated music and visuals. |
| 09 Delivery | Archive script; generation record and stems; prompts and seeds; licence ledger; decision-log | Six deliverables + original song stems + generation record + lyric timecode + key visuals and character plates + bilingual versions | Multilingual subtitle versions | No incoming or ready-made MV is processed; this pipeline is self-generated end to end. Backfill each station with actual choices, rejections, measurements and licence evidence. |

## Worked example: what good looks like

The sample run for this pipeline is the original dream-pop piece Last Tram: ACE-Step 1.5 XL writes and renders a 34-second song (MIT) from original lyrics about a rainy-night tram and city glimmers, and Qwen-Image 2512 produces the 1280×720 rain-streaked tram-window anchor. LTX-2.5 (primary for rainy-night atmosphere) and MiniMax H3 (performance A/B, available by default to the Shanghai-based operator with credit) each render a 5-second shot from the same anchor and brief. The standard cut now live is a 16.8-second evidence edit (2.4 s title + 4.8 s × 2 flagship shots + 2.6 s anchor still + 2.2 s end card) with bilingual narration/subtitles and an excerpt of the original song, plus four branches: English cut, flagship swap, vertical 9:16 and zero-condition stack. A full 36–40 second cut with 12–16 beat-synced shots is the next expansion target and is not presented as already produced. Qwen3-ForcedAligner word timing is planned (not installed locally); this run aligns by ACE-Step beats and manual cueing. All music, images and subtitles are generated locally; no ready-made MV, outside song or third-party footage is used.

## What goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Lyrics drift from the vocal or the beat | Estimating timestamps from ASR alone without word-level alignment | Regenerate word timestamps with Qwen3-ForcedAligner and check by hand | Re-cut on beats aiming for 0.2-second accuracy or better |
| The finished MV is accused of music infringement | Unlicensed outside song, sample or footage slipped in | Take it down and replace with locally generated ACE-Step/HeartMuLa original music and visuals | Audit prompts, seeds and stems, log the licence ledger and add AI labels |
| The chorus has less impact than the verse | Visual motif never escalates with the song structure | Design a stronger chorus key visual, light and camera move | Redistribute shot density and palette contrast |

## Acceptance checklist

- [ ] Lyrics, arrangement and vocals generated locally with prompts, seeds, stems and run records archived
- [ ] Zero lyric typos and word timestamps within 0.2 seconds
- [ ] Verse, chorus and bridge shot density and palette serve the song structure
- [ ] Key cuts land on beats or accents with air before the chorus
- [ ] Music and mix are complete and clear with no unlicensed outside track or sample
- [ ] Landscape, 9:16 and bilingual lyric versions exported and labelled AI-generated

## Sources and next step

- ACE-Step repository: https://github.com/ace-step/ACE-Step
- HeartMuLa / heartlib repository: https://github.com/HeartMuLa/heartlib
- MiniMax Music 3 tutorial: https://docs.comfy.org/tutorials/audio/minimax/minimax-music-3
- LTX-2.5 licence: https://ltx.io/model/license
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [15 pipelines](/en/pipelines/)

> Status note: this is a station-by-station specification. Candidates, primary picks, fallbacks and gates are set, but a full-film baseline has not yet been run; nothing here claims a completed run. Logs and figures will be added when the run is done.
