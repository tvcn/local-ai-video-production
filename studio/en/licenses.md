---
title: "Licensing and compliance: how to keep four ledgers for models, fonts, music and effects"
summary: "A practical licensing page for local AI filmmaking using the 2026-12-28 policy: pass the “free commercial” gate first (revenue, territory, credit and AI-disclosure conditions are allowed only when logged and checked clause by clause), then rank by quality and output, then by pipeline fit, community reputation and fewer conditions. Apache-2.0/MIT models remain zero-condition fallbacks; non-commercial or research licences are banned. Covers LTX-2.5, MiniMax H3, FLUX 3 Klein, Stable Audio 3, HunyuanVideo 1.5 and the banned list, plus The Ferry Lamp ledger, a fillable license-ledger.csv template and a pre-publication checklist."
lang: en
slug: studio-stack-licenses
section: studio
type: studio
level: intermediate
deep_minutes: 12
hero_eyebrow: "LOCAL STACK · LICENSES"
updated: 2026-12-28
last_verified: '2026-12-28'
review_due: '2027-06-28'
source_kind: sourced
studio_phase: stack
hardware_tier: "A/B/C"
license_risk: "check"
task: {"output":"A filled license-ledger.csv: every model, tool, asset and voice has a licence name, conditions, evidence file and risk level","time":"30 minutes to start; about 2 minutes per new item","cost":"0 CNY","difficulty":"Intermediate: read the LICENSE and model card","not_for":"Anyone who wants to skip this and publish commercially"}
related: [ai.studio-stack-models, ai.studio-deliver, ai.studio-downloads, ai.studio-stack-install]
---

## The short version: pass the free-commercial gate, then compare quality and fit

Licensing is not a table you fill in before delivery; it is the **first gate before downloading a model**. Order is fixed: **free commercial** (conditions are allowed but must be checked and logged clause by clause) → within that pool, quality and output first → at equal quality, pipeline fit, community reputation and fewer restrictions. Apache-2.0 / MIT / BSD models stay available as zero-condition fallbacks throughout; non-commercial or research licences are banned; unclear or conflicting terms are held back. See the [model matrix](/en/studio/stack/models/) and [the 15 local AI video pipelines](/en/pipelines/) for the full selection process.

- **Zero-condition bucket (first fallback)**: Apache-2.0 / MIT / BSD / CC0 — keep copyright and licence notices; no revenue, territory or credit gate. Examples: Qwen-Image 2512, Qwen3-TTS, ACE-Step 1.5 (MIT), Wan 2.2, Kandinsky 6.0 (MIT).
- **Conditional free-commercial bucket**: LTX-2.5 (under US$10M annual revenue, no direct competition, AI disclosure), MiniMax H3 (not US/EU/UK/Korea, under US$20M revenue, visible “Powered by MiniMax H3” credit), FLUX 3 Klein (under US$5M revenue, content review, AI disclosure), Stable Audio 3 (under US$1M, registration), HunyuanVideo 1.5 (excludes EU/UK/Korea). Log each clause; if a clause fails, switch to a zero-condition model in the same tier.
- **Banned (non-commercial / research)**: FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS / ChatTTS, MusicGen. Do not use in commercial work; replace any output already generated.
- **Tools are separate**: FFmpeg, Blender, Inkscape and ComfyUI are software tools — comply with GPL/LGPL obligations when redistributing them; they do not claim film copyright and are not managed as model licences.
- **Two other ledgers**: voices and fonts. Use only a licensed synthetic speaker or your own voice; use an open OFL font for subtitles (the sample used LXGW WenKai Medium, OFL 1.1), never an unlicensed commercial font.

<figure class="studio-figure" data-studio-figure="license-flow">
  <img src="/assets/studio/diagrams/license-flow-en.svg" alt="Licence decision: exclude non-commercial and research licences first, check free commercial use, separate zero-condition from conditional models, then log in license-ledger.csv" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Licence decision: exclude non-commercial and research licences first, then separate zero-condition from conditional <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Four licence levels

| Level | Test | Typical licence / models | Commercial terms |
|---|---|---|---|
| 1 Zero-condition free commercial | Apache-2.0 / MIT / BSD / CC0, no revenue, territory or credit gate | Qwen-Image 2512 / Edit 2511 / Layered, Qwen3-TTS, ACE-Step 1.5 (MIT), Wan 2.2 5B / S2V-14B, Kandinsky 6.0 (MIT), Z-Image, faster-whisper, numpy/scipy self-made | Keep notices; valid as the zero-condition fallback in any market |
| 2 Conditional · revenue | Free but with a revenue cap or competition limit | LTX-2.5 (under US$10M, no direct competition, no regional exclusion), FLUX 3 Klein (under US$5M, content review), Stable Audio 3 (under US$1M, registration) | Record entity revenue basis, conditions, link and check date; use a zero-condition model above the cap or buy a licence |
| 3 Conditional · territory / credit | Excludes regions or requires visible credit / AI disclosure | MiniMax H3 / H3-Image (not US/EU/UK/Korea, under US$20M, “Powered by MiniMax H3”), HunyuanVideo 1.5 / HunyuanImage 3.0 (not EU/UK/Korea), MiniMax Music 3 (under US$20M, credit), IndexTTS2 (commercial registration/authorisation) | Check release market, revenue and credit placement clause by clause; if any fails, use a route with no regional exclusion |
| 4 Non-commercial / research | Study, research or non-commercial only | FLUX.1 dev, FLUX.2 klein 9B, Qwen-Image 2.1, F5-TTS, ChatTTS, MusicGen | Never in commercial work; replace outputs |

**Three confusions to avoid**: FLUX.2 klein 4B and 9B do not share a licence (4B is Apache-2.0, 9B is FLUX NCL non-commercial); FLUX 3 Klein is a conditional commercial model, not either of those; and MiniMax H3 is “conditional free commercial”, not “anything goes once it runs locally” — for releases in the US, EU, UK or Korea, or above US$20M revenue, switch to LTX-2.5, Wan 2.2 S2V-14B or Kandinsky 6.0. The single source of truth for registry and gates is `generator/v5/data/local-model-license-registry.json`.

## The Ferry Lamp ledger (as written in `license-ledger.csv`)

| Asset role | Asset / model | Version / file | Licence | Commercial terms |
|---|---|---|---|---|
| Film visuals | LTX-2.5 I2V | `ltx25-i2v-1280x704-5s.json`, 1280×704, 24 fps, 121 frames, 5 s | LTX open model licence (conditional free commercial) | Combined entity revenue under US$10M, no direct competition, AI disclosure as required; no regional exclusion; logged |
| Keyframes and boards | Qwen-Image 2512 | `qwen-image-2512-t2i-1280x720.json` | Apache-2.0 | Zero-condition free commercial with notice; AI-generated |
| Narration | Qwen3-TTS 0.6B CustomVoice | speaker Uncle_Fu, CPU | Apache-2.0 | Zero-condition free commercial; synthetic voice, not a real person, no cloning |
| Score | ACE-Step 1.5 turbo | `bgm.wav` take 1, 50 s, D minor 66 bpm | MIT | Zero-condition free commercial; instrumental, no vocals |
| Ambience + 10 effects | Self-made procedural audio | `amb_weather.wav` + `sfx_*.wav` × 10 | Project original | Commercially usable; numpy/scipy synthesis, no third-party samples |
| ASR check | faster-whisper small | CPU int8 | MIT | QC only, not in film |
| Title / subtitle font | LXGW WenKai Medium | v1.530 | SIL OFL 1.1 | Free commercial, embeddable; keep OFL text when redistributing |
| Text (story / script / shot list) | The Ferry Lamp original | `00_brief/… 03_storyboard/…` | Project original | Fictional characters, no third-party novel or script |
| Tools | ComfyUI / FFmpeg / Node.js | 0.50.0 / 9.0.1 / v26.8.1 | GPL-3.0 / LGPL-GPL / MIT | Tools do not claim film copyright; obey licences when redistributing tools |
| Comparison and fallback (not in film) | MiniMax H3 / Wan 2.2 | Local comparison only, not in the film | H3 conditional community licence; Wan 2.2 Apache-2.0 | The sample has no dialogue and targets a global release, so H3 free terms are not used; Wan 2.2 is the zero-condition fallback |

## Copyable template: `license-ledger.csv`

```csv
asset_role,asset_or_model,version_or_file,license,commercial_use,limits_or_notes,evidence
Film visuals,LTX-2.5 i2v,ltx25-i2v-1280x704-5s.json,LTX open model licence (conditional free commercial),Free below US$10M combined entity revenue,No direct competition; AI disclosure as required; no regional exclusion; logged,workflows/ltx25-i2v-1280x704-5s.json
Keyframes / boards,Qwen-Image 2512,qwen-image-2512-t2i-1280x720.json,Apache-2.0,Free commercial,Zero-condition; keep licence and copyright notices; AI-generated,workflows/qwen-image-2512-t2i-1280x720.json
Narration TTS,Qwen3-TTS 0.6B CustomVoice,Qwen3-TTS-12Hz-0.6B-CustomVoice · Uncle_Fu · CPU,Apache-2.0,Free commercial,Zero-condition; synthetic voice; no real-person cloning,10_logs/tts-log.json
Score BGM,ACE-Step 1.5 turbo,bgm.wav · take1 · 50s,MIT,Free commercial,Zero-condition; instrumental no vocals,10_logs/bgm-log.json
Ambience and effects,Self-made procedural audio,amb_weather.wav + sfx_*.wav × 10,Project original,Commercially usable,numpy/scipy synthesis; no third-party samples,10_logs/make_audio_assets.py
ASR check,faster-whisper small,CPU int8,MIT,Free commercial,QC only; not in film,10_logs/asr-result.json
Subtitle font,LXGW WenKai Medium,v1.530,SIL OFL 1.1,Free commercial; embeddable,Keep OFL text on redistribution,10_logs/fonts/LXGWWenKai-Medium.ttf
```

## Pre-publication checklist

1. **List every model, asset and tool actually used** in the film and pack; put comparison models in a separate “not in film” row and tools in their own row.
2. **Open the upstream licence text**, not just a model-card summary; record licence name, link, date and file version, and confirm there is no “research / non-commercial / evaluation only” wording.
3. **Check each condition**: for LTX-2.5 record the combined entity revenue basis, no-direct-competition clause and AI disclosure; for H3 record that the release market is outside the US/EU/UK/Korea, revenue is under US$20M and “Powered by MiniMax H3” appears in credits and description; for FLUX 3 Klein record revenue under US$5M and human/content review. If any clause fails, switch to a zero-condition or suitable same-tier model.
4. **Check fonts, voices and likeness**: subtitles and title use OFL or cleared fonts; TTS uses a licensed speaker or your own voice, with written consent for any cloning; likeness and brand assets are cleared.
5. **Keep evidence**: the `evidence` column points to a file path or URL; store licence texts in `10_logs/licenses/`.
6. **Disclose and credit**: mark AI-generated content where the platform or client requires; put conditional-model credits in end titles and description; keep copyright and licence notices in the delivery docs.

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Film taken down for a non-commercial weight | Model card skipped | Open the licence text and check for NC/research terms | Regenerate the station with an Apache-2.0/MIT model; remove old output |
| Thinking LTX-2.5 has zero conditions | Only remembered “free below US$10M” | Read the no-direct-competition and AI-disclosure clauses | Log them; switch to Wan 2.2 5B for zero conditions or above the cap |
| H3 used for a US/EU/UK/Korea release | Treated “runs locally” as “publishable everywhere” | Pull H3 output from that market version; switch to LTX-2.5 / Wan 2.2 S2V / Kandinsky 6.0 | Record the release market and replacement route in the ledger |
| Conditional model used above its revenue cap | Combined entity and affiliate revenue not checked | Recalculate revenue using the licence definition and keep evidence | Switch to a zero-condition model or buy a commercial licence |
| Subtitle font infringes | Used a commercial system font | Switch to LXGW WenKai or Source Han (OFL) | Reburn subtitles and rerun QC |
| Effects come from an unknown “free pack” | No CC0/CC-BY proof on source page | Find the original licence page | If absent, delete and synthesise replacements |

## Cost and time

| Item | Reference |
|---|---|
| First ledger | About 30 minutes |
| Each new model or asset | About 2 minutes |
| Licence cost for this film | 0 CNY (LTX-2.5 within conditions; Apache-2.0 / MIT / OFL / self-made) |
| Cost of a licence mistake | Takedown and rework, far above ledger time |

## Sources and next step

- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- SIL Open Font License 1.1: https://openfontlicense.org/
- LTX model licence: https://ltx.io/model/license
- MiniMax H3 official release and licence notes: https://www.minimaxi.com/news/minimax-h3-open-source
- Wan 2.2 (Apache-2.0): https://github.com/Wan-Video/Wan2.2
- Qwen-Image (Apache-2.0): https://github.com/QwenLM/Qwen-Image
- ACE-Step (MIT): https://github.com/ace-step/ACE-Step
- LXGW WenKai (OFL 1.1): https://github.com/lxgw/LxgwWenKai

Next: take the ledger into [Station 09 Delivery](/en/studio/deliver/), or return to the [model matrix](/en/studio/stack/models/) and [the 15 pipeline routes](/en/pipelines/).