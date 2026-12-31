---
title: "Product & E-commerce Ad: Local AI Video Pipeline (P3)"
summary: "A 15/30-second e-commerce pipeline built around real product plates: AI handles only micro-motion, lighting and backgrounds, while every label, price and claim stays under human control. Covers 6-12 shot structure, multi-ratio safe zones, foley rhythm and ad compliance."
lang: en
slug: pipeline-product-ecommerce
section: pipelines
type: pipeline
pipeline_id: P3
pipeline_order: 3
pipeline_slug: product-ecommerce
pipeline_group: commerce
pipeline_status: evidence
premium_stack: "LTX-2.5 (tier A, under US$10M) for hero and macro micro-motion + real product plates with Qwen-Image-Edit 2511 scene compositing + Qwen3-TTS 0.6B voiceover + ACE-Step 1.5 score."
zero_stack: "Wan 2.2 5B I2V for micro-motion + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions."
budget_stack: "Tier B uses Wan 2.2 5B at 720p plus FLUX 3 Klein only under US$5M for multi-reference work; tier C uses live or still plates, FFmpeg moves and 2D kinetic type."
license_note: "FLUX 3 Klein needs company plus affiliates under US$5M, content moderation or human review, and AI disclosure. H3-Image excludes the US, EU, UK and South Korea and caps revenue at US$20M. MiniMax Music 3 requires under US$20M with a MiniMax-Music3 credit; Stable Audio 3 requires under US$1M and registration."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P3 · PRODUCT & E-COMMERCE AD"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-brand-corporate","ai.pipeline-talking-head-ugc"]
---
## Start with the answer (fit and anti-fit): how the product & e-commerce ad pipeline runs from brief to delivery

In product advertising the bottle must remain the same bottle and every label character must survive. Local AI belongs in backgrounds, lighting and tightly controlled micro-motion, not in redrawing packaging. One action per shot; if generation distorts the product, fall back to live plates or stills with camera moves.

- **Tier A primary (when conditions fit)**: LTX-2.5 (tier A, under US$10M) for hero and macro micro-motion + real product plates with Qwen-Image-Edit 2511 scene compositing + Qwen3-TTS 0.6B voiceover + ACE-Step 1.5 score.
- **Zero-condition fallback**: Wan 2.2 5B I2V for micro-motion + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions.
- **Tier B / C route**: Tier B uses Wan 2.2 5B at 720p plus FLUX 3 Klein only under US$5M for multi-reference work; tier C uses live or still plates, FFmpeg moves and 2D kinetic type.
- **Licence and market note**: FLUX 3 Klein needs company plus affiliates under US$5M, content moderation or human review, and AI disclosure. H3-Image excludes the US, EU, UK and South Korea and caps revenue at US$20M. MiniMax Music 3 requires under US$20M with a MiniMax-Music3 credit; Stable Audio 3 requires under US$1M and registration.

**Use it for**: e-commerce hero videos, detail-page clips, food, beauty, drinks and small electronics that already have real product plates or samples. **Do not use it for**: claims unsupported by samples or tests, or complex hand-use tutorials, which should be filmed. **Prerequisite**: labels, prices, volumes, colours and promotion rules are verified by a human in post; never let a model render final packaging text.

## Five steps to a reviewable first cut

1. Collect real product photos, packaging specs, test reports and promotion rules. List the labels, colours and claims AI must never alter.
2. Write the 15-second skeleton first (hook, hero, two or three benefits, proof, call to action), then expand to 30 seconds. Attach one proof to each benefit.
3. Break the 6-12 shot board into hero, detail, use, lifestyle, comparison and CTA rows, and draw 9:16, 1:1, 4:5 and 16:9 safe zones at the same time.
4. Keep the product itself as a real plate. AI adds background, light or micro-motion only; one movement per shot, with hands and labels inspected frame by frame.
5. Cut around a three-second hook and benefit beats. Add subtitles, prices and labels as vector overlays, proofread every character, then export every ratio.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Product & E-commerce Ad): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Product & E-commerce Ad, if not, go straight to the fallback rather than shipping first and fixing rights later. For Product & E-commerce Ad, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual brief; Qwen3 gap check; product fact, ingredient and claim evidence sheet; licence ledger | Manual brief + product truth sheet | Qwen3 8B gap check | Collect real product plates, packaging data and test reports first. Mark claims that cannot be made and text that must never be regenerated. |
| 01 Story | Human benefit ranking; Qwen3; Qwen2.5 | Human structure: hook, hero, two or three benefits, proof, CTA | Qwen3 8B drafts 15 s and 30 s variants | Rank benefits by what the buyer can perceive, bind each to evidence, and lock the 15-second skeleton before expanding. |
| 02 Script | Ad script template; Qwen3; Qwen3-TTS test read | Human 15/30-second voice or caption script + TTS test read | Qwen3 14B polish; Qwen3-TTS 0.6B test | Keep sentences short and concrete. Avoid absolute, medical or false comparison claims, and time the read before production. |
| 03 Storyboard | Product shot-list template; Qwen3; Qwen2.5 | Manual 6-12 shots: hero, detail, use, lifestyle, comparison, CTA; multi-ratio safe zones | Qwen3 8B polish | Mark product angle, hand action and live-versus-generated source per row. Reserve clean space for labels and prices, especially in 9:16. |
| 04 Keyframes | Real product plates; Qwen-Image 2512; Qwen-Image-Edit 2511; FLUX 3 Klein (under US$5M); MiniMax-H3-Image (default non-US/EU/UK/KR limited regions); MOSS-Image; Z-Image Turbo | Real plate + Qwen-Image-Edit 2511 for consistent scene and local retouch; Qwen-Image 2512 for backgrounds | FLUX 3 Klein under US$5M; H3-Image only in default non-US/EU/UK/KR limited regions; Z-Image Turbo drafts | Keep the physical product as source pixels. Generation adds background and light only, with zero change to shape, label, volume or colour; packaging type is overlaid later. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; ACE-Step 1.5; MiniMax Music 3 (under US$20M); Stable Audio 3 (under US$1M); MOSS-SoundEffect; procedural foley | Qwen3-TTS 0.6B voiceover; ACE-Step 1.5 score; MOSS or procedural foley for opening, steam and pouring | 0.6B or CosyVoice 3; MOSS-SoundEffect; Stable Audio 3 SFX | Food and beauty spots live on tactile, believable sound. Keep music below the voice and never clone a voice without authorisation. |
| 06 Shot generation | LTX-2.5; Wan 2.2 5B; Kandinsky 6.0; MiniMax H3 talking variant; Wan 2.2 S2V for presenter | LTX-2.5 for hero, macro and light micro-motion on tier A, under US$10M | Wan 2.2 5B I2V zero-condition/tier B; Kandinsky 6.0 MIT with audio | Products need micro-motion, not dramatic action: turntable, push-in, pour or steam. Inspect hands and labels every frame; fall back to a real plate when generation fails. |
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Blender optional | FFmpeg beat-cutting and multi-version export | Kdenlive hand polish | Open on a three-second hook and ship 15/30-second versions. Keep each benefit under three seconds and hold price or promo cards long enough to read. |
| 08 Finish | faster-whisper; FFmpeg loudnorm; Inkscape cards; SeedVR2/SeedVR2 optional; OFL fonts | FFmpeg 9:16, 1:1, 4:5 and 16:9 outputs; vector subtitles, prices and labels; -14 LUFS or platform target | SeedVR2 for product detail upscale | Check every product character and promotion rule by hand: zero typos, zero label warping, subtitles clear of platform UI. Keep colour and loudness consistent across ratios. |
| 09 Delivery | Archive script; licence ledger; decision-log; platform spec matrix | Six deliverables + product permission and live source files + multi-ratio versions + compliance sign-off | Clean or multilingual subtitle editions | Keep the real-to-generated source map and ad-compliance sign-off. Record which generation model and which human retouching changed each frame. |

## Worked example and case review: what good looks like

Example: a 15-second serum ad with a three-second dropper macro, a four-second bottle hero, four seconds of texture on skin, two seconds of ingredient proof and a two-second price/CTA card, eight shots in total. The bottle comes from a real plate with Qwen-Image-Edit 2511 changing only the background; LTX generates the droplet and light caustics. Deliver both 9:16 and 1:1 after a character-by-character subtitle check.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Packaging label turns into gibberish | Letting an image or video model redraw packaging or final type | Use the real product plate and generate background or light separately | Overlay label, price and claims as vectors and proofread every character |
| Hands bend while holding the product | Asking for complex hand interaction in a micro-motion shot | Reduce to one action, keep fingers out of frame or film hands live | If still unstable, return to a still product plate with FFmpeg movement |
| Ad gets flagged for exaggerated claims | Script uses absolute or medical-sounding promises | Edit every line against ad rules and the test report | Show the evidence as an on-screen proof card and keep sign-off on file |

## Acceptance checklist

- [ ] Shape, label, colour and volume match the physical product
- [ ] Price, promotion rules and claims have zero typos and written approval
- [ ] Each shot has one motion and hands are anatomically clean
- [ ] Safe zones hold in 9:16, 1:1, 4:5 and 16:9
- [ ] Subtitles clear platform UI and loudness meets -14 LUFS or platform spec
- [ ] Delivery pack maps real product plates to generated sources

## Input checklist: five things to gather before you start

- **Idea and script**: for Product & E-commerce Ad, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Product & E-commerce Ad: Local AI Video Pipeline (P3).
- **References and source assets**: for Product & E-commerce Ad, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 5B I2V for micro-motion + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Product & E-commerce Ad, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `product-ecommerce/brief.md`, `product-ecommerce/prompts.csv`, `product-ecommerce/audio/`, `product-ecommerce/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Product & E-commerce Ad, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | LTX-2.5 (tier A, under US$10M) for hero and macro micro-motion + real product plates with Qwen-Image-Edit 2511 scene compositing + Qwen3-TTS 0.6B voiceover + ACE-Step 1.5 score. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 5B I2V for micro-motion + Qwen-Image 2512/Edit 2511 + Qwen3-TTS 0.6B + ACE-Step 1.5; zero extra conditions. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses Wan 2.2 5B at 720p plus FLUX 3 Klein only under US$5M for multi-reference work; tier C uses live or still plates, FFmpeg moves and 2D kinetic type. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: FLUX 3 Klein needs company plus affiliates under US$5M, content moderation or human review, and AI disclosure. H3-Image excludes the US, EU, UK and South Korea and caps revenue at US$20M. MiniMax Music 3 requires under US$20M with a MiniMax-Music3 credit; Stable Audio 3 requires under US$1M and registration.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P3-product-ecommerce-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Product & E-commerce Ad: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P3-product-ecommerce/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- LTX-2.5 licence: https://ltx.io/model/license
- FLUX 3 Klein announcement: https://bfl.ai/blog/flux-3-image-klein/
- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Product & E-commerce Ad
> Status note (Product & E-commerce Ad): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
