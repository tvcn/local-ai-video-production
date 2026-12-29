---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "AI Lab: three tested recipes and a ten-second route picker"
summary: "The lab is not a showreel of tricks; it breaks real local runs into timing, shot size, models, sound and gates. Three recipes ran on this machine on 29 December 2026: a 38-second commercial, a 48-second MV and a 36-second vertical episode."
lang: en
slug: "lab"
section: "lab"
formats: [brand-corporate, music-video, vertical-drama]
stages: [initiation, story, keyframes, sound, generation, editing, finish]
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/lab/"
legacy_path: "/en/lab/"
translation_key: "ai.lab"
hero_eyebrow: "Lab / tested recipes"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"Pick one locally runnable 30–60s recipe and produce MP4 + VTT + generation ledger.","Time":"Half a day to one day","Cost":"Local $0–15; optional cloud comparison $8–30.","Level":"Intermediate","Not for":"Treating timeline samples as model capability proof; demos without run logs are illustrations only."}
meta: ["Lab","TVCN AI Desk","Edited 2026-12-29"]
---
## Start with the answer: pick format, duration and sound before picking a model

Most people enter the lab asking which model is strongest, then discover their shots cannot cut together. A safer order is: choose the finished form (landscape commercial, landscape MV, vertical drama), decide where sound comes from (narration, song, instrumental), then choose models by format. Format sets structure, sound sets rhythm, and models only set the quality ceiling.

This page is not a leaderboard. It documents three timelines that actually ran on this machine, each linked to a finished film you can watch, with models, licences, shot counts and failure points.

## Ten-second picker: three questions choose a recipe

| Your goal | Pick this | Output spec | Sound route |
| --- | --- | --- | --- |
| 30–40s brand/product ad, no dialogue | Recipe A — Ferry Cold Brew Tea | 16:9, 38s, six 5s shots | One VO line + 24s looping music bed |
| 40–60s original song MV | Recipe B — Last Tram | 16:9, 48s, eight 5s shots | Complete 48s ACE-Step song |
| 30–60s vertical story episode | Recipe C — Echo Post Office | 9:16, 36s, six 5s shots | Three off-screen VO lines + suspense bed |

Ten-second rule: **a song means B; no song and a product hold means A; people and story mean C**. If all three fail, cut shot count before changing models and return to the [10-minute route chooser](https://ai.tvcn.org/en/start/route/).

## Recipe A: 38-second product ad, Ferry Cold Brew Tea

| Time | Picture | Model / sound |
| --- | --- | --- |
| 0.0–4.0s | Title card: Ferry Cold Brew Tea / concept commercial | FFmpeg blurred still + title text |
| 4.0–34.0s | Six 5s shots: dawn pier, bottle droplets, pouring, tea plaque, table, hold | LTX-2.5 ×6, first frames from Qwen-Image 2512 anchors |
| 34.0–38.0s | End card: eight-hour slow steep + AI disclosure | FFmpeg card, music fades over 4.5s |
| Whole soundtrack | 5.52s Chinese VO / 7.52s English VO + 24s music bed | Qwen3-TTS 0.6B; ACE-Step 1.5 XL |

**Gate**: consistent colour temperature across six shots, stable bottle label, VO and subtitles within 0.3s. **Most common retry**: a milky bottle or garbled label; regenerate the anchor with a new seed instead of fixing in post.

## Recipe B: 48-second original MV, Last Tram

| Time | Content | Model / sound |
| --- | --- | --- |
| 0.0–3.5s | Title card: Last Tram / original MV | FFmpeg card |
| 3.5–43.5s | Eight 5s shots: platform arrival, rain window, profile, performance, empty carriage, performance, rain window, look back | LTX-2.5 ×6 + MiniMax H3 ×2 |
| 43.5–48.0s | End card: lyric close + model and AI disclosure | FFmpeg card, music fades over 4.5s |
| Whole soundtrack | Complete 48s song: 2 verse + 2 chorus + bridge, 82 bpm, E minor | ACE-Step 1.5 XL (48.0s, 1,299 KB) |
| Lyric subtitles | Five lyric blocks, not line-synced | See the boundary note below |

**Gate**: cuts land on bar lines, character profile matches across window anchors, end card keeps full model disclosure. **Boundary note**: Qwen3-ForcedAligner 0.6B worked on spoken voice-over but degenerated on this 48-second sung vocal (all-zero or an 11-second span for one character), so the film uses five lyric blocks and states clearly that they are not line-synced.

## Recipe C: 36-second vertical drama, Echo Post Office episode 1

| Time | Content | Model / sound |
| --- | --- | --- |
| 0.0–2.5s | Title card: Echo Post Office, episode 1 | Vertical 1080×1920 card |
| 2.5–32.5s | Six 5s vertical shots: counter, rainy doorway, envelope, desk lamp, clock, look back | LTX-2.5 ×6, first frames from four vertical anchors |
| 32.5–36.0s | End card: episode 1 end / next episode | Vertical card |
| Whole soundtrack | Three VO lines (4.8s / 3.68s / 4.48s) + suspense bed | Qwen3-TTS 0.6B; ForcedAligner spans used for cues |

**Gate**: subtitles stay above bottom safe area, three VO lines line up with cuts, episode 2 reuses the same anchor set. **Most common retry**: platform buttons cover vertical subtitles; always export and check frames.

## Model and licence quick reference

| Model | Use | Licence / conditions | If conditions fail |
| --- | --- | --- | --- |
| Qwen-Image 2512 Lightning 4-step | Anchors and keyframes | Apache-2.0, unconditional | Z-Image after checking weights |
| LTX-2.5 distilled nvfp4 | Main 5s shots | Conditional: operator revenue under US$10M, non-competing, AI disclosure | Wan 2.2 5B (Apache-2.0) |
| MiniMax H3 4-step turbo | Performance / atmosphere shots | Conditional: revenue under US$20M, excludes US/EU/UK/South Korea operators, Powered by MiniMax H3 credit | Wan 2.2 5B |
| ACE-Step 1.5 XL turbo | Songs and score | MIT (register wording) | Music-free mix |
| Qwen3-TTS 0.6B CustomVoice | VO and dialogue | Apache-2.0, unconditional | Human pickup recording |
| Qwen3-ForcedAligner 0.6B | Spoken alignment | Apache-2.0; works on speech, degenerates on singing | Manual timing |

## Steps: rerun one recipe locally

1. Pick A, B or C from the picker and write runtime, aspect ratio and sound route into the project card.
2. Prepare anchors: A needs four product/scene anchors, B needs three new anchors plus the original MV character anchor, C needs four vertical anchors.
3. Generate one 5-second test shot and check framing, motion, text and character consistency before batch generation.
4. Generate music and VO, log duration, sample rate, licence and seed; run ForcedAligner on spoken lines for speech spans.
5. Assemble with H.264 CRF19, AAC 192k 48kHz, 24fps and faststart: 1920×1080 landscape or 1080×1920 vertical.
6. Export zh/en VTT and poster; spot-check first frame, midpoint and last line for subtitle safety.
7. Store run logs, anchors, clips, music, subtitles and licence table together, then pack using [Delivery and export](https://ai.tvcn.org/en/deliver/export/).

## Checks

- [ ] One recipe (A/B/C) selected; runtime within ±0.5s.
- [ ] Every shot has seed, prompt and run log; rejected anchors are isolated.
- [ ] VO, music and subtitle durations agree; spoken VO checked with ForcedAligner or manual listening.
- [ ] Conditional models meet revenue, territory, credit and AI disclosure terms, or use the zero-condition fallback.
- [ ] Video starts instantly on the web (faststart), subtitles switch cleanly, vertical cues are unobstructed.
- [ ] Full film and assets download and match the recipe table on this page.

## Common failures and troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Batch generation after one test shot leads to full redo | Framing or anchor consistency not checked | Pass the test shot first; resample bad anchors |
| Lyric subtitles never match the singing | Speech aligner applied to sung vocal | State the limit, use blocks or manual timing; never fake line sync |
| Vertical character changes face between episodes | New character anchor generated every episode | Lock the anchor set and seed policy across episodes |
| Large files or poor compatibility | Mixed frame rates or missing faststart | Standardise on 24fps, H.264, AAC, yuv420p |

## Time and cost

| Recipe | Local time | Cash cost | Main output |
| --- | --- | --- | --- |
| A 38s commercial | About half a day | $0–8 electricity | One film (can derive bilingual versions) |
| B 48s MV | About one day | $0–12 electricity | One film + one original song |
| C 36s vertical episode | About half a day | $0–9 electricity | One episode (episode 2 reuses anchors) |

Cloud price and quota baselines still use the 18 December 2026 check; local timings come from runs logged on 29 December 2026 and vary by GPU.

## Related download and next steps

- [Demo recipe pack.md](../../assets/templates/lab-demo-pack.md): three timelines + four questions + log sheet.
- Watch the outputs on the [Full films page](https://ai.tvcn.org/en/films/) (P3, P8, two P5 episodes and the P0 alternate ending).

### Sources

- [ACE-Step official repository (MIT)](https://github.com/ace-step/ACE-Step)
- [Qwen-Image official repository (Apache-2.0)](https://github.com/QwenLM/Qwen-Image)
- [Qwen3-TTS official repository (Apache-2.0)](https://github.com/QwenLM/Qwen3-TTS)
- [LTX model licence](https://ltx.io/model/license)

Model, duration and alignment facts in these recipes come from local generation logs on 29 December 2026; cloud prices keep the 18 December 2026 baseline and official pages remain live.