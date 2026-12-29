---
title: "Local Life, Food & Store Visits: Local AI Video Pipeline (P19)"
summary: "Real store and dish footage leads, with AI only filling unfilmable atmosphere and information graphics: 15-60 second store visits, group-buy ads or recipes with every price, address, deal and food shot verifiable."
lang: en
slug: pipeline-local-life-food
section: pipelines
type: pipeline
pipeline_id: P19
pipeline_order: 19
pipeline_slug: local-life-food
pipeline_group: local
pipeline_status: evidence
premium_stack: "Real store/dish footage + Qwen-Image 2512 menu and info cards + Wan 2.2 5B zero-condition atmosphere B-roll + Qwen3-TTS 0.6B narration + ACE-Step 1.5 light score + FFmpeg."
zero_stack: "The entire stack uses permissive models and tools with no conditional models; all B-roll is labelled AI illustrative."
budget_stack: "Tier B uses real footage plus vector info cards only; tier C uses licensed merchant stills with fixed templates and no generated shots."
license_note: "Store, dishes, menu, trademarks and music need merchant/rightsholder permission; never scrape delivery or review-platform photos. AI only makes labelled illustrative shots and original music; no unlicensed celebrity/influencer likeness; health, alcohol and medical categories need sector ad review."
hardware_tier: "A/B/C"
license_risk: "check"
updated: 2026-12-29
last_verified: '2026-12-29'
review_due: '2027-06-29'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P19 · LOCAL LIFE, FOOD & STORE VISITS"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-event-highlight","ai.pipeline-property-interior"]
---
## Start with the answer: how the local life, food & store visits pipeline runs from brief to delivery

The fastest way to lose trust is a store video that does not match the shop. Real footage or authorised merchant material must carry storefront, menu, dishes, prices and room; AI only adds abstract intros, seasonal atmosphere, menu motion and clearly labelled illustrative B-roll.

- **Tier A primary (when conditions fit)**: Real store/dish footage + Qwen-Image 2512 menu and info cards + Wan 2.2 5B zero-condition atmosphere B-roll + Qwen3-TTS 0.6B narration + ACE-Step 1.5 light score + FFmpeg.
- **Zero-condition fallback**: The entire stack uses permissive models and tools with no conditional models; all B-roll is labelled AI illustrative.
- **Tier B / C route**: Tier B uses real footage plus vector info cards only; tier C uses licensed merchant stills with fixed templates and no generated shots.
- **Licence and market note**: Store, dishes, menu, trademarks and music need merchant/rightsholder permission; never scrape delivery or review-platform photos. AI only makes labelled illustrative shots and original music; no unlicensed celebrity/influencer likeness; health, alcohol and medical categories need sector ad review.

**Use it for**: restaurant visits, group-buy deals, menus/new dishes, recipe steps and local store leads. **Do not use it for**: passing AI dishes off as real, faking queues/reviews/sales, or medical-beauty claims. **Prerequisite**: verifiable store, menu, price and deal rules; real and AI shots labelled separately; no exaggerated health claims.

## Five steps to a reviewable first cut

1. Collect real store/dish footage, menu, prices, deal rules and authorisation from the merchant; write a verification sheet before shooting.
2. Design a 15-second deal cut and a 60-second visit cut: hook, real store/dish footage, deal/price info card, visit/group-buy CTA.
3. Edit real footage and vector info cards first, then fill only genuine gaps with a few Wan 2.2 5B atmosphere shots labelled AI illustrative — never fake dishes.
4. Test narration pace with Qwen3-TTS 0.6B; add light score with ACE-Step 1.5; proof every price, address and rule on screen.
5. Cross-check dishes/prices/store against reality, check captions and ad claims, deliver landscape/vertical, cover, deal verification sheet and licences.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this: the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. If not, go straight to the fallback rather than shipping first and fixing rights later. Do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Merchant verification sheet; rights list; Qwen3 8B gap check | Human confirms store, menu, prices, deal rules and permission | Recipe-step version only | Prices/deals/address must be verifiable; reject health claims or fake queues |
| 01 Story | Human structure; Qwen3 14B/8B suggestions | 15-second deal: hook, real dishes, deal card, CTA; 60-second visit adds storefront/room | Dish montage only | No invented rankings/sales records; no food-safety or health promises |
| 02 Script | Verification sheet; Qwen3; TTS test read | Human writes 3-5 short lines; numbers and rules from the sheet | No narration, live sound + captions | No absolute ad language; price/portion/validity follow merchant-approved copy |
| 03 Storyboard | Live-shot list; info-card templates; Qwen3 8B | Storefront, signature dish, price card, taste/room, visit info | Nine-grid dish display | Separate real dishes and AI illustrative shots; keep AI to true gaps |
| 04 Keyframes | Qwen-Image 2512; real dish photos; SVG info cards | Qwen-Image 2512 abstract atmosphere/seasonal cards + real dish photos | Pure SVG price cards with real collages | Never replace real dishes with AI dishes; proof every menu price character |
| 05 Sound | Live ambience; Qwen3-TTS 0.6B; ACE-Step 1.5; FFmpeg | Real ambience + light narration + light score | Live sound + captions only | No fake chef/customer quotes; music never buries ambience or narration; unify loudness |
| 06 Shots | Wan 2.2 5B; LTX-2.5 optional only if eligible; FFmpeg | Wan 2.2 5B for 2-4 atmosphere shots labelled AI illustrative | All real/licensed footage | No fake dishes/store/queues; LTX only with eligible publisher and disclosure |
| 07 Edit | FFmpeg; Kdenlive/Shotcut | Cut 15/60-second versions: hook, real footage, deal, CTA | Vertical 9:16 deal template | Hold shots long enough to read dish/price; info cards stay at least two seconds |
| 08 Finish | FFmpeg; captions; vector price card | 16:9 landscape + 9:16 vertical + cover + SRT | Vertical deal cut only | Captions never cover food/price; keep units, validity and conditions complete |
| 09 Delivery | Verification sheet; licence ledger; SHA-256 | Film, vertical, cover, captions, store sheet, releases and QC | Multi-store template | Keep merchant-approved version; tag AI illustrative shots and asset sources |

## Worked example: what good looks like

For a neighbourhood café: shoot six real setups (storefront, bar, pour-over, latte art, signature set, seating). The 15-second deal runs hook (15-yuan breakfast set), pour-over close-up, deal card with hours/location, and map CTA. Wan 2.2 5B adds only one morning-window light transition labelled AI illustrative; no dish is AI-generated.

## What goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Dish looks nothing like the video, complaint follows | AI dishes or over-retouched footage without checked price/portion | Use 100% real dish shots and keep originals | Merchant confirms price/portion/deal rules before on-screen |
| Info card flashes by, nobody reads the address | Short duration or too much copy per card | Limit each card to two facts and hold over two seconds | End card carries only store, address, deal and validity |
| Ad language triggers platform rejection | Absolute or health claims such as best/no.1/cures | Run banned-word check plus human review | Remove unprovable sales/rankings/reviews |

## Acceptance checklist

- [ ] Merchant confirms store/dishes/prices/deals/address and matches the cut
- [ ] All dish shots are real; AI shots clearly labelled illustrative
- [ ] No fake queues, sales, reviews or health claims
- [ ] Info cards readable with complete units and validity
- [ ] Music/font/trademark rights clear; narration never fakes customer reviews
- [ ] Landscape/vertical, captions, cover, verification sheet and licence ledger delivered

## Sources and next step

- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [23 pipelines](/en/pipelines/)

> Status note: this pipeline now ships a local 30s concept demo for the fictional shop Dawn Bakery on the Corner plus a 14s vertical deal-concept slice (2026-12-29), upgraded from spec to evidence. Shop name, food visuals, set and price are AI fiction labelled on every frame; it does not impersonate a real visit, queue or health claim and is not a purchase basis. A real store cut awaits merchant-licensed footage.
