---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Travel and space: place identity, route logic and a six-shot structure"
summary: "Travel films are not judged by sharpness alone; credibility depends on six shots sharing one building, light direction and route. This page gives a six-shot spatial structure, an anchor-map method, local model choices and a practical acceptance checklist."
lang: en
slug: "travel"
section: "travel"
formats: [scenery-atmosphere, documentary-archive, photo-memoir]
stages: [initiation, script, storyboard, keyframes, generation, editing, finish]
type: "ai"
level: "intermediate"
deep_minutes: 9
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/travel/"
legacy_path: "/en/travel/"
translation_key: "ai.travel"
hero_eyebrow: "Travel and space / extended task"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"30–60s travel/space short + location anchor map + route shot list + bilingual subtitles/licence table.","Time":"Half a day to one day","Cost":"Local $0–12; cloud fallback $8–30.","Level":"Intermediate","Not for":"Journalistic evidence or survey-accurate maps; AI images are not field proof."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-29"]
---
## Start with the answer: draw the route map before writing prompts

Travel and space films look like a highlight reel of views, but they are really a spatial logic exercise: the viewer must believe six shots belong to the same place. The reliable route is to sketch three to five locations first: where the viewer enters, what they pass, where they pause and where the film ends. Then assign each location a shot job: establish, material detail, human scale, leave. Once direction, light and architecture are fixed, repeat them in every prompt.

This page complements the [P1 travel and scenery pipeline](https://ai.tvcn.org/en/pipelines/scenery-atmosphere/): the pipeline gives ten-station candidates and gates; this page covers route structure, anchor mapping and a low-cost execution flow.

## Six shots carry one route

| Shot | Route job | Picture | Length |
| --- | --- | --- | --- |
| S01 | Arrival | Wide establishing shot: station, pier, gate or street corner | 5s |
| S02 | Approach | Medium road or corridor, direction pointing to the next shot | 5s |
| S03 | Detail | Material close-up: steps, wood rail, rain, plaque (no garbled text) | 5s |
| S04 | Pause | Back of a person, hand or window view for scale | 5s |
| S05 | Turn | Light or weather change: clouds part, lamps come on, rain falls | 5s |
| S06 | Close | Look back or wide negative space, leading into the end card | 5s |

A 30-second film is six five-second shots. For a 60-second version, add a 4-second map/title card, two transition shots and a 4-second end card. Avoid 180-degree direction flips between adjacent shots; the viewer should feel they are walking along one continuous route.

## Anchor-map method: keep one place recognisable six times

1. **Pick three core locations**, generate one master anchor per location and lock building silhouette, sign position, ground material and main light direction.
2. **Derive details from the master**: use local edits or new seeds, but repeat three fixed anchors in every prompt (for example "grey tiled eaves, teal river water, wet stone path").
3. **Build a 2×3 contact sheet** with six first frames and compare colour temperature, horizon height and building direction frame by frame.
4. **One motion verb per shot**: slow push-in, clouds drifting, rain falling, lamplight flickering. Do not combine a pan with a walking person.
5. **Do not generate legible foreign signage**: models produce garbled text. Add place names as post overlays or ask for "no text, blurred signs".

## Local model choices and licence conditions

| Stage | Local primary | Licence conditions | Zero-condition fallback |
| --- | --- | --- | --- |
| Location anchors | Qwen-Image 2512 Lightning 4-step | Apache-2.0, unconditional | Reuse your own licensed location stills |
| Five-second shots | LTX-2.5 distilled nvfp4 | Conditional: operator revenue under US$10M, non-competing, AI disclosure | Wan 2.2 5B (Apache-2.0) |
| Optional flagship | MiniMax H3 4-step turbo | Conditional: revenue under US$20M, excludes US/EU/UK/South Korea operators, Powered by MiniMax H3 credit | Wan 2.2 5B |
| Score / ambience | ACE-Step 1.5 XL turbo (instrumental) | MIT (register wording) | Local ambience or licensed sound effects with sources logged |
| Voice-over / subtitles | Qwen3-TTS 0.6B + Qwen3-ForcedAligner 0.6B | Both Apache-2.0; alignment works for spoken VO, degenerates on singing | Subtitles only plus manual listening |
| Assembly | FFmpeg | Under its own licence | Local editor export |

Check conditional terms before release; if any fails, use the Wan 2.2 5B zero-condition stack. If you bring real travel photos as anchors, clear photo and portrait rights first; never generate from someone else's photos and sell the result.

## Local comparison: what the Studio ferry location teaches

This machine's Studio film The Ferry Lamp and its alternate ending share one ferry location. The original 50-second film establishes the pier, wooden post and lamp; the [alternate ending](https://ai.tvcn.org/en/films/#p0-alt) adds only two five-second LTX-2.5 dawn-pier shots and a four-second end card, carrying over the original space and mood. The lesson for travel films is direct: **before shooting continuation shots, confirm original light, architecture and grade first**. The new dawn anchor P0_alt_lamp keeps warm brass and cool morning mist; the original footage was not repainted.

## Steps: make a 30-second travel film

1. Write a 50-word route summary: from A to B via C, emotion moving from hurry to pause.
2. Draw the six-shot table with one motion verb per shot; choose the main light (dawn, dusk or rainy night).
3. Generate three master anchors and inspect architecture, ground and light; blur or overlay any signage text.
4. Generate six five-second shots with seed, prompt and anchor recorded; isolate and regenerate failures.
5. Generate instrumental music or ambience at 0.35–0.45 volume; keep VO lines under about 15 words.
6. Assemble at 1920×1080, 24fps, H.264 CRF19, AAC 192k, faststart; allow 3–4s for title and end cards.
7. Export zh/en VTT, poster and generation ledger; check against the list below before delivery.

## Checks

- [ ] Six shots follow a continuous route with no unexplained 180-degree flip.
- [ ] Architecture, ground and key light match across spot-check frames; no garbled signs.
- [ ] Each shot has one main action, runs about five seconds and shows no obvious morphing.
- [ ] Music, ambience and VO are balanced, with a fade-out instead of an abrupt cut.
- [ ] External photos carry recorded permission; conditional models meet terms or the film uses the zero-condition stack.
- [ ] Delivery includes zh/en subtitles, poster, run log and AI disclosure.

## Common failures and troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Each shot looks like a different town | Anchor features were not repeated in each prompt | Repeat three fixed building/light anchors in every prompt |
| Signs and street names garble | Image/video model asked to render legible text | Ask for "no text, blurred signs" and add place names as cards |
| Film feels like postcard slides | All locked cameras, no route motion or sound | One motion verb per shot plus ambience and directional cues |
| Real travel photos trigger rights questions | Photo or portrait permission not logged | Use self-made anchors or record permission before commercial use |

## Time and cost

| Case | Time | Cash cost | Note |
| --- | --- | --- | --- |
| Local 30s | Half a day | $0–12 electricity | About six shots plus one master anchor |
| Local 60s | One day | $0–15 electricity | Around ten shots with retry headroom |
| Cloud pickups | Half a day | $8–30 | Only for close-ups or weather the local stack handles poorly |

Cloud prices keep the 18 December 2026 baseline; check official pages before ordering. Local specs and shot timings come from runs logged on 29 December 2026.

## Sources

- [Qwen-Image official repository (Apache-2.0)](https://github.com/QwenLM/Qwen-Image)
- [LTX model licence](https://ltx.io/model/license)
- [Wan 2.2 official repository (Apache-2.0)](https://github.com/Wan-Video/Wan2.2)
- [ACE-Step official repository (MIT)](https://github.com/ace-step/ACE-Step)
- [FFmpeg documentation](https://ffmpeg.org/ffmpeg-doc.html)

Licence and commercial-use status follow the [Model Atlas](https://ai.tvcn.org/en/models/) and the local model licence register as the single source of truth.