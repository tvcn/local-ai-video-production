---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Brand / mood film: empty shots, B-roll and one unified grade"
summary: "A dialogue-free brand film stands on five visual parameters, a six-shot structure and one sound bed. This page breaks down the mood board, shot order, local model stack and a real 38-second Ferry Cold Brew Tea case, with copyable settings, steps and checks."
lang: en
slug: "brand"
section: "brand"
formats: [brand-corporate, product-ecommerce]
stages: [initiation, story, script, keyframes, generation, editing, finish, delivery]
type: "ai"
level: "advanced"
deep_minutes: 11
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/brand/"
legacy_path: "/en/brand/"
translation_key: "ai.brand"
hero_eyebrow: "Short video / extended task"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"A 30–38s 16:9 or 9:16 film + visual parameter card + sound list + model licence table.","Time":"1–2 days","Cost":"Local electricity only, about $0–15; cloud fallback $10–45.","Level":"Advanced","Not for":"Pieces that need dialogue or a presenter; read /en/short/ or /en/talking-head/ instead."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-29"]
---
## Start with the answer: unity beats prettiness

A brand or mood film looks easy: no dialogue, no people, six to eight empty shots and one music track. What separates a brand film from a stock-footage collage is whether four things hold together at once: colour temperature, contrast, light quality and movement. Write those four into a single visual parameter card before generating any shot. If a shot disobeys that card, regenerate it.

This page complements the [P2 brand film pipeline](https://ai.tvcn.org/en/pipelines/brand-corporate/): the pipeline handles ten-station selection and acceptance gates; this page covers the craft rules for dialogue-free mood films, shot structure and a real case.

## Write the visual parameter card first: five parameters in one sentence

A mood board is not a pile of pretty images. It fixes five parameters:

| Parameter | Good example | Common mistake |
| --- | --- | --- |
| Colour temperature | Cool teal opening, warm gold ending | Every shot has a different white balance |
| Contrast | Medium-low, shadows keep detail | Crushed blacks swallow the bottle |
| Saturation | Low, product colour stays true | A global filter shifts the product hue |
| Light quality | Soft dawn light or side-backlight on droplets | Harsh light jumps, highlights clip |
| Movement | Slow push-in or locked-off camera | Every shot pushes, pans or tilts, so cuts jar |

Example card: "Dawn pier, cool teal temperature, low saturation, soft side-backlight, locked-off camera or a 5-second slow push-in, no people, mist and water droplets visible." Paste that sentence into every image and video prompt. It does more than writing "premium" ten times.

## Six empty shots are enough: a reusable structure

| Shot | Content | Narrative job | Length |
| --- | --- | --- | --- |
| S01 | Establishing: pier, water or street corner | Place and time | 4–5s |
| S02 | Product front or bottle detail | Brand subject | 4–5s |
| S03 | Material action: droplets sliding, tea poured | Adds life to stillness | 4–5s |
| S04 | Environmental detail: tea plaque, wooden post, mist | Brand provenance | 4–5s |
| S05 | Usage moment: cup rim, hand or table | Connects to the viewer's moment | 4–5s |
| S06 | Product hold or negative space | Closure before the end card | 4–5s |

With a 4-second title card and a 4-second end card, that makes 38 seconds. Avoid twelve 2-second fragments: five-second AI shots are the most stable unit, and fast cutting magnifies differences between shots.

## How to make six empty shots feel like one film

1. **Lock anchors first**: generate product, location, tea-plaque and pouring keyframes with Qwen-Image 2512. Inspect bottle label, liquid colour and light direction on every frame.
2. **Keep first-frame proportions consistent**: generate landscape at 1280×704 and crop to 1920×1080; generate vertical at 768×1344 and crop to 1080×1920 so edge text is not cut off.
3. **One camera verb per shot**: allow only one movement (slow push-in, water droplets sliding, steam drifting). Do not ask for push, pan and a person entering at the same time.
4. **Build a 3×2 contact sheet**: place the six generated first frames side by side and compare colour temperature, black level and saturation. Regenerate outliers with a new seed instead of forcing a grade in post.
5. **Finish sound before the final picture**: one product line in voice-over, music bed around 0.42 volume, one second of quiet before the end card.

## Local model stack and licence terms (register as of 29 December 2026)

| Stage | Primary | Licence and conditions | Zero-condition fallback |
| --- | --- | --- | --- |
| Keyframes / anchors | Qwen-Image 2512 Lightning 4-step | Apache-2.0, unconditional | Z-Image (verify weights and licence first) |
| 5-second shots | LTX-2.5 distilled nvfp4 | Conditional free commercial use: combined annual revenue under US$10M, no competing model, AI disclosure | Wan 2.2 5B (Apache-2.0) |
| Alternate flagship | MiniMax H3 4-step turbo | Conditional free commercial use: operator revenue under US$20M, excludes US/EU/UK/South Korea operators, visible Powered by MiniMax H3 credit | Wan 2.2 5B |
| Music | ACE-Step 1.5 XL turbo | MIT (the register notes the old page's Apache-2.0 label and is authoritative) | Music-free mix with ambience |
| Voice-over | Qwen3-TTS 12Hz 0.6B CustomVoice | Apache-2.0, unconditional | Text cards only |
| VO alignment | Qwen3-ForcedAligner 0.6B | Apache-2.0; 10 local VO lines were measured successfully | Manual listening with 0.2s headroom |

Check revenue, territory and credit conditions for every conditional model before release. If any condition fails, cut the whole film on Wan 2.2 5B rather than using first and fixing paperwork later.

## Real case: Ferry Cold Brew Tea, 38 seconds

On 29 December 2026 this machine finished a full concept commercial. Watch both language cuts on the [Full films page](https://ai.tvcn.org/en/films/#p3-zh) (38 seconds each):

- **Structure**: 4-second title card + six 5-second LTX-2.5 shots + 4-second end card. The Chinese and English cuts share the same picture.
- **Picture**: three new anchors (P3_B dawn pier, P3_C table tea set, P3_D clear bottle with amber tea) plus the original product anchor, all generated by Qwen-Image 2512 and manually inspected. The first P3_D bottle came out milky and was moved to rejected, then regenerated with a new seed.
- **Sound**: 5.52-second Chinese VO and 7.52-second English VO from Qwen3-TTS 0.6B; a 24-second ACE-Step 1.5 XL bed loops across 38 seconds with a 1.5-second crossfade. Title and end cards carry the AI-generated disclosure.
- **Checks**: H.264 CRF19, AAC 192k 48kHz, 24fps, faststart; both VTT files checked against VO entry points; separate subtitle tracks per language cut.

## Steps: from parameter card to shippable MP4

1. Write the visual parameter card (one sentence, five parameters) and one product truth (20 words or fewer).
2. Table S01–S06 with content, camera verb and duration. Lock title and end-card copy first.
3. Generate four anchors and inspect each image: any garbled text, wrong product colour or accidental person means regenerate.
4. Generate six 5-second shots from first-frame anchors through the pipeline used on the [Full films page](https://ai.tvcn.org/en/films/); keep seeds and prompts.
5. Generate VO and music, record duration, sample rate and licence; measure VO speech spans with ForcedAligner.
6. Assemble with FFmpeg at 1920×1080 or 1080×1920, 24fps, H.264 CRF19, AAC 192k and `+faststart`.
7. Export zh/en VTT files (shared picture, separate VO and subtitle tracks for bilingual release) and spot-check three frames inside the safe area.
8. Complete the checklist and licence table, archive generation logs, anchors, shots, music and subtitles, then deliver.

## Checks

- [ ] All six shots and both cards obey one visual parameter card; the 3×2 contact sheet shows no colour-temperature jump.
- [ ] Product label, liquid colour and tea-plaque text are clean across three spot-check frames.
- [ ] VO does not bury the music, there is at least one second before the end card and overall loudness sits near -16 LUFS.
- [ ] Every generated shot has seed, model, prompt and run log; rejected anchors are isolated.
- [ ] Conditional models (LTX-2.5 / H3) are checked item by item and signed off, or the film uses the zero-condition stack.
- [ ] Film and subtitle files download independently; VTT cues sit within 0.3s of VO entry points.

## Common failures and troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Every shot feels like a different film | Mood board stayed adjectives instead of parameters | Rewrite prompts from the five-parameter sentence |
| Bottle looks milky or label garbles | Anchor itself has clipped highlights or text artefacts | Regenerate the anchor with a new seed; do not force-fix in post |
| Motion stutters or morphs | Prompt asks for push, pan and character action at once | Keep one camera verb per shot |
| Subtitles drift from the end card | TTS file length used as speech span | Re-time with ForcedAligner or manual listening |
| Music cuts off at the end | Short track trimmed to film length | Crossfade loop or apply a dedicated 4.5s fade-out |

## Time and cost

| Route | Time | Cash cost | Best for |
| --- | --- | --- | --- |
| Full local stack | 1 day including anchor retries | Electricity only, about $0–15 | 24GB VRAM owners who value reproducibility and licence logging |
| Local plus cloud pickups | Half a day | About $10–45 | Only a few shots fall short locally |
| Full cloud | Half a day | From $10–30, billed per second | No local GPU, with your own commercial-term check |

Prices and quotas use the 18 December 2026 baseline only; confirm on official pages before ordering.

## Sources and scope

- [Qwen-Image official repository (Apache-2.0)](https://github.com/QwenLM/Qwen-Image)
- [LTX model licence (conditional free commercial use)](https://ltx.io/model/license)
- [MiniMax H3 platform pricing and terms](https://platform.minimaxi.com/docs/guides/pricing-paygo)
- [ACE-Step official repository (MIT)](https://github.com/ace-step/ACE-Step)
- [Qwen3-TTS official repository (Apache-2.0)](https://github.com/QwenLM/Qwen3-TTS)

Model and generation facts on this page come only from local runs logged on 29 December 2026. Prices, quotas and cloud availability keep the 18 December 2026 check as a baseline; check official pages before ordering. Licence conclusions follow the [Model Atlas](https://ai.tvcn.org/en/models/) and the local model licence register.