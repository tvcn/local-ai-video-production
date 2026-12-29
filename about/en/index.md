---
related: [ai.start-route.en, ai.models.en, ai.deliver-export.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "About and editorial standards: how we write AI video guides"
summary: "Editorial rules behind AI Video: free commercial use comes first, quality second; local runs, plans and illustrations are labelled separately; numbers are traceable. English pages are AI-assisted edited, not signed off by a native-speaker human editor."
lang: en
slug: "about"
section: "about"
formats: [narrative-short, brand-corporate, product-ecommerce, talking-head-ugc, vertical-drama, kids-storybook, animation-comic, music-video, explainer-tutorial, documentary-archive, photo-memoir, motion-graphics-loop, game-tech-trailer, public-service]
stages: [initiation, story, script, storyboard, keyframes, sound, generation, editing, finish, delivery]
type: "ai"
level: "beginner"
deep_minutes: 5
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/about/"
legacy_path: "/en/about/"
translation_key: "ai.about"
hero_eyebrow: "About / editorial standards"
updated: 2026-12-29
review_due: '2027-06-29'
source_kind: sourced
last_verified: '2026-12-29'
task: {"Output":"Understand this site's structure, evidence rules and correction process.","Time":"5 minutes","Cost":"Free","Level":"Beginner","Not for":"Looking for a ready-to-ship template; go straight to /en/pipelines/ or /en/films/."}
meta: ["Site page","TVCN AI Desk","Edited 2026-12-29"]
---
## What this site is

AI Video (ai.tvcn.org) is TVCN's open-source AI video guide and local test log. It does not sell models or write sponsored pieces for vendors. Its single goal is to document AI video workflows that run locally, ship end to end and keep licences clear, in both Chinese and English.

Every article lives as Markdown in a separate open content repository. Generation facts on the page (models, seeds, durations, failures and fallbacks) try to map to real local run records. Anything not actually run is labelled plan or illustration; it is never passed off as live footage, original output or a native-speaker review.

## Four layers of content

| Layer | Entry | What you get |
| --- | --- | --- |
| Layer 1: pipelines | [/en/pipelines/](https://ai.tvcn.org/en/pipelines/) | Pick from 15 local pipelines by format; ten stations each with candidates, primary picks, zero-condition fallbacks and gates |
| Layer 2: Studio | [/en/studio/](https://ai.tvcn.org/en/studio/) | Walk ten stations on one fixed 50-second film, The Ferry Lamp, with a pack and tier chooser |
| Layer 3: full films | [/en/films/](https://ai.tvcn.org/en/films/) | Six 36–64 second local finished films with model lists, bilingual subtitles and test notes |
| Layer 4: column guides | [/en/articles/](https://ai.tvcn.org/en/articles/) | Older in-depth columns for glossaries, troubleshooting, case breakdowns and limits, tagged by format and station |

New readers should follow: choose a route, read one pipeline, run one test shot, then come back to columns for troubleshooting. Do not hoard tools first; lock format and sound first.

## Editorial standards: four hard rules

1. **Licence gate first**: candidates must be free for commercial use. Conditional models (revenue caps, territory exclusions, credits, AI disclosure) are logged item by item; when conditions fail, a zero-condition fallback is given. Models with unclear or non-commercial licences never enter the primary stack.
2. **Evidence tiers**: label locally generated, logged results as run; selection-only reasoning as plan; explanatory visuals as illustration. Every page touching models or prices keeps a last-checked date and a review due date, and returns to official pages before expiry.
3. **Traceability**: key parameters name model, version, resolution, frame rate, duration, seed or method; commands are complete; platform specs and prices carry a check date so a single observation is never written as permanent fact.
4. **No impersonation**: AI-generated footage is disclosed as AI; no outside MV, footage or third-party film is presented as ours; speech alignment is never passed off as line-synced singing; AI-assisted translation is never called a native human review.

## Bilingual status and English review

Chinese pages are the source; English pages are edited to English editorial norms with terminology checks rather than literal machine translation. **Honest disclosure**: as of 29 December 2026, English pages have been through AI-assisted editing plus consistency, link and leakage audits, but have not been signed off by an external native English editor. The English review log updates with project documents. If you find awkward English, wrong terminology or broken links, open an issue or PR in the content repository.

## Model licences and AI disclosure

Model and licence facts follow the [Model Atlas](https://ai.tvcn.org/en/models/) and the local model licence register as the single source of truth. The current primary stack includes Qwen-Image 2512 (Apache-2.0), Qwen3-TTS 0.6B (Apache-2.0), Qwen3-ForcedAligner 0.6B (Apache-2.0), ACE-Step 1.5 (MIT) and two conditional models: LTX-2.5 (operator revenue under US$10M, non-competing, AI disclosure) and MiniMax H3 (revenue under US$20M, excludes US/EU/UK/South Korea operators, Powered by MiniMax H3 credit). Publishers must verify eligibility for their own entity; this page discloses terms and is not legal advice.

## Corrections and updates

1. For factual errors, expired prices or wrong durations, open an issue or PR on the matching Markdown in the open content repository.
2. For disputes over a generated result, include the file name and timestamp so the run log and source assets can be traced.
3. Material corrections update the page's `updated` and `last_verified` fields and appear in the changelog.
4. The site needs no login and has no paywall; official docs and repositories take precedence over second-hand summaries.

## Sources and basis

- [Qwen-Image official repository (Apache-2.0)](https://github.com/QwenLM/Qwen-Image)
- [LTX model licence](https://ltx.io/model/license)
- [MiniMax H3 platform terms](https://platform.minimaxi.com/docs/guides/pricing-paygo)
- [ACE-Step official repository (MIT)](https://github.com/ace-step/ACE-Step)
- [Qwen3-TTS / Qwen3-ASR official repositories](https://github.com/QwenLM/Qwen3-TTS)

Update note, 29 December 2026: the four-layer structure, six full films and the Qwen3-ForcedAligner limit are now part of the editorial standard. Model terms and platform prices follow live official pages.