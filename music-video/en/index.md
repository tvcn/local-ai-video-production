---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Music video: write the song first, then the shots"
summary: "An MV is not stock footage laid over a track. Write and generate the song first, cut it into verse, chorus and bridge, lock character and location anchors, then build six to eight five-second shots. A real 48-second Last Tram case shows the whole chain and its subtitle limits."
lang: en
slug: "music-video"
section: "music-video"
formats: [music-video, animation-comic]
stages: [story, script, storyboard, keyframes, sound, generation, editing, finish]
type: "ai"
level: "advanced"
deep_minutes: 12
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/music-video/"
legacy_path: "/en/music-video/"
translation_key: "ai.music-video"
hero_eyebrow: "Music video / extended task"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"45–60s original MV MP4 + song file + shot table + zh/en lyric subtitles + licence table.","Time":"1–2 days","Cost":"Local $0–15; cloud fallback $15–60.","Level":"Advanced","Not for":"Laying visuals over an existing song without clearing music rights; check the song licence first."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-29"]
---
## Start with the answer: song, sections, shots — never the reverse

Make pictures first and find a song later and 90% of cuts turn into slow-motion collage: nothing lands on the beat and the emotion never connects. The reliable order is: write complete lyrics and style tags, generate a 45–60 second original song with ACE-Step, split it into verse, chorus and bridge sections, assign one visual motif per section, then cut six to eight five-second shots into a finished film.

This page uses Last Tram, a 48-second original MV completed locally on 29 December 2026. It pairs with the [P8 music video pipeline](https://ai.tvcn.org/en/pipelines/music-video/): the pipeline handles ten-station selection; this page handles song structure, shot mapping and subtitle boundaries.

## Step one: give the song an executable spec sheet

| Field | Last Tram actual value | How to write it usefully |
| --- | --- | --- |
| Duration | 48.0s | Lock total length, then plan sections; under 35s rarely fits full verses and choruses |
| Mood tags | dream pop, city pop, rain-night synth pads, mellow bass, nostalgic | Name instruments and scenes, not "nice" or "premium" |
| Vocal | warm female vocal | State gender/timbre; for instrumental write instrumental, no vocals |
| BPM / key | 82 bpm / E minor | BPM lets you land cuts on bars |
| Lyric structure | verse ×2 + chorus ×2 + bridge, 18 lines | Keep lines short; choruses shorter and more repetitive |
| Seed | 20261288 | Record seed for reproduction or selective regeneration |

Locally, ACE-Step 1.5 XL produced this 48-second MP3 at 1,299 KB in about 20 seconds; timings vary by GPU. Lyrics, arrangement and vocals are all locally generated, with no outside song or samples.

## Step two: cut 48 seconds into five musical sections

| Section | Time (approx.) | Lyric lines | Emotion and picture motif |
| --- | --- | --- | --- |
| Verse 1 | 4.2–11.8s | 4 | Rain polishes the stop sign: platform arrival, rain window establish |
| Verse 2 | 12.0–20.0s | 4 | Wind in the empty carriage: hanging grips, old ticket |
| Chorus 1 | 20.2–27.6s | 4 | Last tram, slow down: profile at the window, neon outside |
| Bridge | 27.8–33.2s | 2 | If the last stop is not goodbye: a look back, emotional pause |
| Chorus 2 | 33.4–43.2s | 4 | Chorus repeats: rain window and profile close, end card |

Title 3.5s + eight 5s shots + end card 4.5s = 48s. Do not stretch eight shots evenly across 48 seconds at six seconds each: five-second AI shots are more stable, and spare time belongs in cards and one or two beats of black.

## Step three: choose and align shots

| Shot | First-frame source | Engine | Picture job |
| --- | --- | --- | --- |
| 1 | New anchor P8_B | LTX-2.5 | Rainy terminus, last tram pulls in and stops |
| 2 | New anchor P8_C | LTX-2.5 | Raindrops slide down the window, neon bokeh drifts |
| 3 | Original MV character anchor | LTX-2.5 | Woman turns slowly to the neon outside |
| 4 | Original MV character anchor | MiniMax H3 | Character close performance insert |
| 5 | New anchor P8_D | LTX-2.5 | Empty carriage grips sway under warm ceiling light |
| 6 | Original MV character anchor | MiniMax H3 | Character looks back, second performance insert |
| 7 | New anchor P8_C | LTX-2.5 | Rain window and profile settle |
| 8 | Original MV character anchor | LTX-2.5 | Woman looks quietly outside, closing shot |

**Anchor retry example**: the first P8_C window anchor accidentally contained a different blonde woman, breaking character continuity. It was moved to rejected and regenerated with a new seed as an empty carriage rain window; only then did it feed shots 2 and 7. Skip anchor review and all eight shots inherit the problem.

## Step four: models and licence terms (29 December 2026)

| Model | Use | Licence / conditions | Fallback |
| --- | --- | --- | --- |
| ACE-Step 1.5 XL turbo | Original song: lyrics, arrangement, vocals | MIT (register wording; old page's Apache-2.0 label yields to the register) | Instrumental version without vocals |
| Qwen-Image 2512 Lightning 4-step | Three new MV anchors | Apache-2.0, unconditional | Reuse existing character anchors |
| LTX-2.5 distilled nvfp4 | Six shots | Conditional: operator revenue under US$10M, non-competing, AI disclosure | Wan 2.2 5B (Apache-2.0) |
| MiniMax H3 4-step turbo | Two performance shots | Conditional: revenue under US$20M, excludes US/EU/UK/South Korea operators, Powered by MiniMax H3 credit | Wan 2.2 5B |
| Qwen3-ForcedAligner 0.6B | Subtitle alignment trial | Apache-2.0; degenerated on sung vocal locally | Section-block subtitles or manual timing |

Check conditional revenue and territory terms before release. If they fail, switch all LTX shots to Wan 2.2 5B or drop the two H3 inserts and regenerate with LTX.

## Lyric subtitles: why this film is not line-synced

This machine tested Qwen3-ForcedAligner 0.6B: it worked on spoken voice-over but degenerated on the 48-second sung vocal. Full-length, 20-second excerpt and 20–40s window tests all produced all-zero spans or an 11-second span for one character. Using that as line-level subtitles would give a completely wrong timeline, so Last Tram ships five section-block lyric subtitles (each block shows 2–4 lines) and labels them clearly on the [Full films page](https://ai.tvcn.org/en/films/#p8-mv) as "section blocks, not line-synced". If you need line-level lyrics, use manual listening or a tool that supports singing alignment — and say so in the delivery notes.

## Steps: build a 48-second MV

1. Write 16–20 lyric lines: two verses, two choruses and one bridge. Record style, vocal, BPM, key and seed in the spec sheet.
2. Generate the complete song with ACE-Step and export MP3/WAV. Check length, silent head/tail and whether vocals are present.
3. Split the waveform or phrase structure into five section times and fill the section table before generating picture.
4. Prepare three to four new anchors and one character anchor. Inspect each image for face, composition, text and rain-night colour.
5. Write eight five-second shot prompts, one action each; assign LTX-2.5 or MiniMax H3 and record seeds.
6. Generate eight shots and check first frames against anchors. Regenerate failures with new seeds and keep rejected files.
7. Assemble with unified settings: title/end cards + eight 5s shots, H.264 CRF19, AAC 192k 48kHz, 24fps, faststart.
8. Make zh/en subtitles (line-level or section blocks, labelled honestly), export VTT, poster and generation ledger.
9. Spot-check five points: vocal entry, chorus entry, bridge pause, end card and subtitle clearance.

## Checks

- [ ] Song is locally generated or an original/external track with clear commercial rights; duration, BPM, seed and licence are recorded.
- [ ] All eight shots have anchor, seed, model, prompt and run log; rejects sit in rejected.
- [ ] Character consistency verified across three frames: profile, wardrobe and rain-night grade do not jump.
- [ ] Subtitles match the actual alignment quality; section blocks are disclosed in the end card or page.
- [ ] Conditional models (LTX-2.5 / MiniMax H3) meet revenue, territory, credit and AI disclosure terms, or use the zero-condition stack.
- [ ] Final cut runs 48s with synced picture/sound and full model + AI disclosure.

## Common failures and troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Melody plays but no vocals appear | Style tags omit vocal, or lyric format is wrong | State warm female vocal or male vocal; label [verse]/[chorus] |
| Shots feel like a slideshow, not an MV | Every camera is locked; no movement motif | Keep one motion verb per section: rain sliding, grips swaying, slow turn |
| A stranger appears in shot 2 | Window anchor contained an accidental extra person | Regenerate anchor as empty carriage or pure rain window before batching |
| Subtitles are wildly off | Speech aligner applied to sung vocal | Use section blocks or manual timing; disclose non-line-synced |
| Release asks for a missing credit | Used H3 without Powered by MiniMax H3 | Check all three places: end card, description and page |

## Time and cost

| Step | Local time | Cash cost | Note |
| --- | --- | --- | --- |
| Lyrics + song generation | About 1 hour | $0 | 48s song rendered in about 20s locally |
| Anchors + eight 5s shots | About 3–4 hours | $0–10 electricity | 70–80s per shot, with retry headroom |
| Subtitles + assembly + spot check | About 1 hour | $0 | FFmpeg local assembly |
| Cloud alternative | Half a day | About $15–60 per-second billing | Check each vendor's commercial terms first |

Prices keep the 18 December 2026 baseline; timings and file sizes come from local runs on 29 December 2026.

## Sources

- [ACE-Step official repository (MIT)](https://github.com/ace-step/ACE-Step)
- [LTX model licence](https://ltx.io/model/license)
- [MiniMax H3 platform pricing and terms](https://platform.minimaxi.com/docs/guides/pricing-paygo)
- [Qwen-Image official repository (Apache-2.0)](https://github.com/QwenLM/Qwen-Image)
- [Qwen3-ForcedAligner official repository](https://github.com/QwenLM/Qwen3-ASR)

Watch the finished MV on the [Full films page · Last Tram](https://ai.tvcn.org/en/films/#p8-mv). Model and licence conclusions follow the [Model Atlas](https://ai.tvcn.org/en/models/) and the local licence register.