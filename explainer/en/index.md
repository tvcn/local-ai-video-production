---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Explainer / tutorial: screen capture, analogy inserts and synced voice-over"
summary: "A tutorial fails when it looks pretty but explains nothing. This page gives a local-first recipe: 60–70% faithful screen capture, 20–30% AI analogy inserts and 10% cards, with Qwen3-TTS and ForcedAligner keeping subtitles within 0.3s of the voice."
lang: en
slug: "explainer"
section: "explainer"
formats: [explainer-tutorial, motion-graphics-loop]
stages: [story, keyframes, sound, generation, editing, finish]
type: "ai"
level: "intermediate"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/explainer/"
legacy_path: "/en/explainer/"
translation_key: "ai.explainer"
hero_eyebrow: "Knowledge video / extended task"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"3–5 minute tutorial MP4 + script + bilingual VTT + screen-capture and illustration sheet.","Time":"1–2 days","Cost":"Local $0–12; cloud fallback $8–40.","Level":"Intermediate","Not for":"Pure product ads or narrative shorts; read /en/brand/ or /en/drama/ instead."}
meta: ["Extended task","TVCN AI Desk","Edited 2026-12-29"]
---
## Start with the answer: comprehension is the star, not the AI visuals

The fastest way to ruin an explainer is to generate flashy footage that never explains the step. A reliable order is: tighten the script so each step says one thing, decide which moments must be real screen capture, then plan a few AI analogy inserts. Picture serves understanding and never competes with the steps.

This page pairs with the [P9 explainer pipeline](https://ai.tvcn.org/en/pipelines/explainer-tutorial/): the pipeline handles ten-station selection; this page covers picture ratios, truthfulness rules and subtitle alignment.

## A three-column script table defines the whole film

| Section | Picture source | Acceptance rule |
| --- | --- | --- |
| Opening 0–15s | Real screen capture or result preview | Show what the viewer can do within 15s |
| Step demo | Real screen capture, 60–70% | Cursor path, button and result visible; one action per step |
| Concept analogy | AI insert, 20–30% | Explains one abstract idea; never fakes software UI |
| Chapter cards | Cards or motion graphics, 10% | Title 12 words or fewer, holds 1.5–2.5s |
| Ending | Capture + checklist | Three takeaways and a next-step link |

**Truthfulness red lines**: never generate a fake software interface and present it as a real operation; never label generated footage as live action or an official screenshot; disclose AI inserts on screen or in the voice-over. Viewers accept animated analogies; they do not accept being misled.

## Write voice-over that does not sound read aloud

1. Keep each sentence to 10–16 English words, about 4–5 seconds spoken; split anything longer.
2. One verb per sentence: click, copy, save, export. Do not pack four operations into one line.
3. Write the action sentence first, then one reason sentence; cut "as you can see" and "very convenient".
4. Generate with a Qwen3-TTS voice and keep the original WAV. If pacing feels rushed, rewrite the line instead of speeding the file to 1.3×.

## Voice-over, subtitles and lip sync: speech is not singing

| Case | Recommended route | Local test and boundary |
| --- | --- | --- |
| Tutorial narration (single speaker) | Qwen3-TTS per line → Qwen3-ForcedAligner spans → ASS/VTT | Ten local VO lines aligned normally, speech starts near 0.16s; add 0.15–0.3s headroom to cue starts |
| Sung vocal / song | Section-block subtitles or manual timing; do not force speech alignment | P8's 48-second sung vocal degenerated (all-zero or an 11-second span for one character); the film fell back to five lyric blocks and says so |
| On-camera presenter | Keep the real presenter on screen; use original voice or cloned voice with written consent | Voice cloning is not assumed available; store a signed consent record |

Qwen3-ForcedAligner 0.6B is Apache-2.0 and is installed locally at `D:\aigc\models\Qwen3-ForcedAligner-0.6B`. It helps time spoken narration; do not treat its sung-vocal output as a line-level lyric timeline.

## Local versus cloud choices

| Stage | Local primary | Licence terms | Cloud / fallback |
| --- | --- | --- | --- |
| Concept illustrations / cards | Qwen-Image 2512 Lightning 4-step | Apache-2.0, unconditional | Cloud image generation billed per image; check commercial terms |
| Analogy shots | LTX-2.5 distilled nvfp4 | Conditional: operator revenue under US$10M, non-competing, AI disclosure | Wan 2.2 5B (Apache-2.0, zero-condition) or stills with slow push-in |
| Optional flagship shots | MiniMax H3 4-step turbo | Conditional: revenue under US$20M, excludes US/EU/UK/South Korea operators, Powered by MiniMax H3 credit | Same as above |
| Narration | Qwen3-TTS 12Hz 0.6B CustomVoice | Apache-2.0, unconditional | Human recording (watch noise and retakes) |
| Subtitle alignment | Qwen3-ForcedAligner 0.6B | Apache-2.0; works on speech locally, degenerates on singing | Manual listening with 0.2s headroom |
| Capture and editing | OBS / FFmpeg / local editor | Check each tool's own licence | Cloud capture/transcode: mind privacy and upload rules |

Check every conditional model before release; if any condition fails, switch the whole film to Wan 2.2 5B and still cards rather than hoping nobody checks.

## Steps: build a three-minute tutorial

1. Write one learning objective and 5–8 chapter titles before touching any generator.
2. Fill the three-column table with picture sources and mark every step that requires real screen capture.
3. Before recording, hide notifications and private windows; move the cursor at about 0.7× normal speed and pause 0.5s on each click.
4. Generate 3–5 concept illustrations and inspect for garbled text. Add Chinese or English labels as overlays in post, never through model-generated text.
5. Generate each narration line with Qwen3-TTS, measure spans with Qwen3-ForcedAligner and save `vo-timing.json`.
6. Build the timeline from narration first: lay VO, place capture and inserts, then add subtitles and chapter cards.
7. Export H.264 CRF19 + AAC 192k + `+faststart` MP4 with zh/en VTT and a poster.
8. Spot-check five points: opening, every two steps and the ending; verify subtitle sync and legibility at each.

## Checks

- [ ] The result or finished preview appears within the first 15 seconds.
- [ ] Every operating step uses real screen capture; AI inserts never impersonate software UI.
- [ ] Narration lines stay under about 16 words; subtitle timing sits within 0.3s of speech.
- [ ] No garbled text inside generated illustrations; all labels are added in post.
- [ ] Conditional models meet revenue, territory and credit rules, with AI disclosure in the end card or description.
- [ ] MP4 starts instantly on the web (faststart) and zh/en VTT files download separately.

## Common failures and troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Tutorial feels exhausting | One VO line packs several actions; cuts too fast | One action per sentence; hold 0.5s on key clicks |
| Subtitles always early or late | Cues built from total WAV duration | Measure speech spans or listen manually, then retime cues |
| Garbled buttons in AI illustration | Image model asked to generate UI and text | Generate text-free art; overlay real capture and labels in post |
| Vertical tutorial covers controls | Landscape cut simply cropped | Reframe and restyle subtitles for vertical separately |

## Time and cost

| Route | Time | Cash cost | Note |
| --- | --- | --- | --- |
| Local-first | 1–2 days | $0–12 electricity | Most stable; assets and data stay local |
| Local + cloud pickups | 1 day | $8–40 | Cloud only for analogy inserts; capture and VO stay local |
| Full cloud | Half a day | From $8–40 | Check each vendor's commercial terms and data rules |

Prices use the 18 December 2026 baseline; confirm official pages when ordering.

## Sources

- [Qwen-Image official repository (Apache-2.0)](https://github.com/QwenLM/Qwen-Image)
- [Qwen3-TTS official repository (Apache-2.0)](https://github.com/QwenLM/Qwen3-TTS)
- [Qwen3-ForcedAligner official repository (Apache-2.0)](https://github.com/QwenLM/Qwen3-ASR)
- [LTX model licence](https://ltx.io/model/license)
- [FFmpeg documentation](https://ffmpeg.org/ffmpeg-doc.html)

The core evidence for a tutorial is that someone can repeat it. Model, duration and alignment facts here come from local runs logged on 29 December 2026; platform prices keep the 18 December 2026 baseline.