---
related: [ai.start-route.en, ai.models.en, ai.tools.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Delivery and export: platform specs, encoding settings and file naming"
summary: "Finishing the cut is half the job; delivery still has to clear platform specs, encoding, subtitles, naming and rights. This page gives checked platform specs, real local FFmpeg settings, a bilingual VTT workflow and six full-film examples."
lang: en
slug: "export"
section: "deliver"
formats: [narrative-short, brand-corporate, product-ecommerce, talking-head-ugc, vertical-drama, kids-storybook, animation-comic, music-video, explainer-tutorial, documentary-archive, photo-memoir, motion-graphics-loop, game-tech-trailer, public-service]
stages: [finish, delivery]
type: "ai"
level: "advanced"
deep_minutes: 10
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/deliver/export/"
legacy_path: "/en/deliver/export/"
translation_key: "ai.deliver-export"
hero_eyebrow: "Delivery / export and acceptance"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"Upload-ready MP4 + platform spec check + zh/en VTT + licence and asset archive list.","Time":"20–40 minutes for encode and spot checks","Cost":"Local $0; cloud transcode about $0–5.","Level":"Advanced","Not for":"Swapping export settings before locking runtime and platform; lock one master cut first."}
meta: ["Delivery page","TVCN AI Desk","Edited 2026-12-29"]
---
## Start with the answer: most delivery failures are three small things

A film plays fine locally, then looks soft, loses sound, drifts out of subtitle sync or gets flagged after upload. The cause is usually one of three things: wrong codec or bitrate, audio and subtitles not checked separately, or missing filename and licence records. Turn those three into a fixed template before touching creative work.

This page pairs with the delivery station in all [23 pipelines](https://ai.tvcn.org/en/pipelines/): pipeline pages say what each format must hand over; this page gives common specs, commands and checks.

## Platform spec quick reference (checked 18 December 2026)

| Platform / use | Picture | Runtime | Video bitrate | Audio | Note |
| --- | --- | --- | --- | --- | --- |
| Landscape master (site / Bilibili) | 1920×1080, 16:9 | 30–90s | 8–12 Mbps | AAC 192k 48kHz | Lock 24 or 30fps; do not mix frame rates |
| Vertical drama (Douyin / Kuaishou / WeChat Channels) | 1080×1920, 9:16 | 30–60s | 6–10 Mbps | AAC 192k 48kHz | Keep subtitles 12–18% above the bottom, clear of UI buttons |
| Short landscape (Xiaohongshu / Channels) | 1920×1080 or 1080×1260 | 30–60s | 6–10 Mbps | AAC 192k 48kHz | Export landscape and vertical separately; do not crop safe areas |
| Brand big-screen playback | 1920×1080 | 30–60s | 12–16 Mbps | AAC 192k 48kHz | Confirm sRGB and black level with the client screen |
| Web demo / GitHub preview | 1280×720 or 1080×1920 | ≤60s | 4–6 Mbps | AAC 128k 48kHz | Requires `+faststart` for instant start |

Platform rules change. Treat this table as a baseline and re-check resolution, ratio and ad disclosure on the official help page before a campaign goes live.

## Encoding and container: one set of locally verified settings

All six finished films on this site (P3 Chinese and English, P8 MV, two P5 episodes, P0 alternate ending) were exported with the same settings and can be verified with `ffprobe`:

```bash
ffmpeg -i in.mp4 -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,fps=24,format=yuv420p" \
  -c:v libx264 -preset fast -crf 19 -c:a aac -b:a 192k -ar 48000 \
  -movflags +faststart -metadata title="Film title" out.mp4
```

- Video: H.264 (libx264), CRF 19, yuv420p, 24fps. Do not push CRF to 28 for a smaller file: AI-generated shadow noise turns into blocks.
- Audio: AAC 192k, 48kHz stereo. After mixing, level with `loudnorm=I=-16:TP=-1.5:LRA=11`.
- Subtitles: keep both VTT and ASS. Burn in bilingual subtitles for platform playback and ship separate `.zh.vtt` / `.en.vtt` files for web `<track>` playback and later edits.
- Naming: `project-version-language-date` (for example `P3-ferry-cold-brew-en.mp4`), with matching `.jpg` poster and `.zh.vtt` / `.en.vtt`.

## Bilingual subtitles and voice-over: measure speech spans first

A TTS WAV file's duration is not its speech start. Measure the first and last speech timestamp with Qwen3-ForcedAligner 0.6B before setting subtitle cues:

| Step | Output | How to check |
| --- | --- | --- |
| Generate zh/en TTS WAVs | Per-line wav files | `ffprobe` for sample rate and duration |
| Run ForcedAligner | vo-timing.json | Ten local VO lines start near 0.16s and end about 0.3s before file end |
| Write ASS and burn in | Subtitled MP4 | Spot-check three frames: first, middle and last line unobstructed |
| Export VTT | `.zh.vtt` / `.en.vtt` | Load in the browser player and click through every cue |
| Normalise loudness | AAC 192k track | Re-listen to head and tail fades after `loudnorm` |

**Important limit**: ForcedAligner works on spoken voice-over but degenerated on this machine's 48-second P8 sung vocal (all-zero or an 11-second span for one character). That film uses five section-block lyric subtitles and says so explicitly. Never label block subtitles as line-synced.

## What goes into the delivery package

- [ ] Main MP4 (landscape or vertical master for the platform) plus poster JPG at 1920×1080 or 1080×1920.
- [ ] zh and en VTT subtitles; if only Chinese VO exists, mark the English VTT as a translation, not a dub.
- [ ] Platform spec sheet: resolution, frame rate, bitrate, runtime, file size.
- [ ] Generation and asset ledger: model name, version, seed, sampling settings, prompt, date; external assets carry source and licence.
- [ ] Model licence table: Apache-2.0 / MIT marked unconditional; LTX-2.5, MiniMax H3 and other conditional models record operator revenue, territory, credit and disclosure.
- [ ] One-sentence synopsis and AI-generation disclosure copy.

## Example: six full films through the same QC

The six local full films on the [Full films page](https://ai.tvcn.org/en/films/) all ship with the same export settings: P3 Chinese and English at 38s each (1920×1080), P8 Last Tram at 48s (1920×1080, five block lyric subtitles), P5 Echo Post Office episodes 1–2 at 36s each (1080×1920), and P0 The Ferry Lamp alternate ending at 64s (1920×1080, original 50s plus 14s new). Each has a poster, zh/en VTT files, model list and licence disclosure ready to inspect.

## Steps: from project to delivery pack

1. Lock runtime, aspect ratio and primary language version; stop editing. Confirm no missing assets or empty tracks.
2. Encode the master with the FFmpeg settings above, then run `ffprobe` and record resolution, frame rate, runtime and bitrate.
3. Make a poster: export one frame or a dedicated card, keep it under 200KB and match the film ratio.
4. Export zh/en VTT files (mark translation when there is no English VO) and verify cue switching in a browser player.
5. Archive source shots, audio, subtitles, generation ledger and licence table in the project folder; check size and missing files before zipping.
6. After upload, watch the platform copy once: thumbnail, first frame, muted autoplay and default subtitle track.
7. Keep a clean cut without title cards for future platform variants or subtitle changes.

## Common failures and troubleshooting

| Symptom | Root cause | Fix |
| --- | --- | --- |
| Web player downloads the whole file before playing | Missing `-movflags +faststart` | Remux and confirm moov sits at the file head |
| Soft picture or blocky shadows after upload | Bitrate too low or CRF too high | Start at CRF 19 and respect platform minimum bitrate |
| VO and subtitles half a beat apart | Cues timed from TTS file duration | Measure speech spans with ForcedAligner; leave 0.15–0.3s headroom |
| Vertical subtitles hidden behind platform buttons | Bottom safe area ignored | Raise subtitle baseline and check a phone screenshot |
| Duplicate or copyright flag after release | Only said "AI generated", without model licence or asset sources | Complete licence table, run logs and source links before appealing |

## Time and cost

| Step | Local time | Cash cost |
| --- | --- | --- |
| Encode + poster + VTT | 10–20 minutes | $0 |
| Spot check and post-upload review | 10–20 minutes | $0 |
| Optional cloud transcode | 5–15 minutes | About $0–5 |

## Sources

- [FFmpeg documentation: H.264 and AAC codecs](https://ffmpeg.org/ffmpeg-codecs.html)
- [FFmpeg documentation: movflags faststart](https://ffmpeg.org/ffmpeg-formats.html)
- [WebVTT specification (W3C)](https://www.w3.org/TR/webvtt1/)
- [Qwen3-ForcedAligner official repository](https://github.com/QwenLM/Qwen3-ASR)

Platform specs and policies keep the 18 December 2026 check as a baseline; re-check official help pages before publishing. Generation and alignment records come from local runs logged on 29 December 2026.