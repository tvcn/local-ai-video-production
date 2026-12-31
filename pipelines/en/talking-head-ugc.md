---
title: "Talking Head, Avatar & UGC: Local AI Video Pipeline (P4)"
summary: "Rights first, cloning second: a vertical talking-head and UGC pipeline covering three-line storyboards, avatar anchors, voice-clone boundaries, the choice between H3, Wan 2.2 S2V and Kandinsky 6.0, and ad-compliance plus takedown records."
lang: en
slug: pipeline-talking-head-ugc
section: pipelines
type: pipeline
pipeline_id: P4
pipeline_order: 4
pipeline_slug: talking-head-ugc
pipeline_group: dialogue
pipeline_status: evidence
premium_stack: "MiniMax H3 primary for talking-head shots (US/EU/UK/KR regional exclusions apply: limited release outside those markets only; never on global public pages; under US$20M; visible “Powered by MiniMax H3” credit) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5; zero-condition fallback Wan 2.2 S2V-14B/5B."
zero_stack: "Wan 2.2 S2V-14B/5B (Apache-2.0, licensed presenter or original synthetic avatar) + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional or revenue conditions."
budget_stack: "Tier B: Kandinsky 6.0 (MIT, lip sync) or LatentSync 1.6/MuseTalk for re-voicing existing footage; tier C: film a real person on a phone with a teleprompter and edit locally."
license_note: "H3 is permitted only for a limited release outside the US, EU, UK and South Korea (never on global public pages), under US$20M and with a visible Powered by MiniMax H3 credit. IndexTTS2 needs registration and written commercial authorisation. Voice cloning is limited to people who signed a release; Qwen3-TTS, Wan S2V and Kandinsky 6.0 are zero-condition options."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P4 · TALKING HEAD, AVATAR & UGC"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-product-ecommerce","ai.pipeline-vertical-drama"]
---
## Start with the answer (fit and anti-fit): how the talking head, avatar & ugc pipeline runs from brief to delivery

Talking-head content turns on trust, not on whether a model can move a mouth. Never clone a real face or voice without written permission. Even with permission, lock the voice before the visuals, time the script at four to five Chinese characters or about 2.5 English words per second, and put the hook in the first three seconds.

- **Tier A primary (when conditions fit)**: MiniMax H3 primary for talking-head shots (US/EU/UK/KR regional exclusions apply: limited release outside those markets only; never on global public pages; under US$20M; visible “Powered by MiniMax H3” credit) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5; zero-condition fallback Wan 2.2 S2V-14B/5B.
- **Zero-condition fallback**: Wan 2.2 S2V-14B/5B (Apache-2.0, licensed presenter or original synthetic avatar) + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional or revenue conditions.
- **Tier B / C route**: Tier B: Kandinsky 6.0 (MIT, lip sync) or LatentSync 1.6/MuseTalk for re-voicing existing footage; tier C: film a real person on a phone with a teleprompter and edit locally.
- **Licence and market note**: H3 is permitted only for a limited release outside the US, EU, UK and South Korea (never on global public pages), under US$20M and with a visible Powered by MiniMax H3 credit. IndexTTS2 needs registration and written commercial authorisation. Voice cloning is limited to people who signed a release; Qwen3-TTS, Wan S2V and Kandinsky 6.0 are zero-condition options.

**Use it for**: knowledge talks, product explainers, UGC selling, re-voicing real presenters and authorised avatars. **Do not use it for**: impersonating experts, doctors or customers, cloning celebrities without permission, or complex body performance. **Prerequisite**: signed portrait, voice and appearance releases before production; add AI labels wherever platforms require them.

## Five steps to a reviewable first cut

1. Decide first whether this is a real presenter, an avatar or voice-only narration. Sign portrait, voice, appearance and publishing releases, and write a banned-claims list.
2. Write a three-second hook, identity proof, three points, a turn and a call to action. Test-read at a natural pace and keep breathing room.
3. Draw three storyboard lines: A-roll presenter framing, B-roll inserts and keyword cards. Lay out the vertical safe zone before generating anything.
4. Lock the voice first: Qwen3-TTS 0.6B CustomVoice for an authorised clone, or CustomVoice/VoxCPM2 without cloning. For an avatar, lock five to eight face anchors before motion.
5. Choose the shot path: on the limited non-US/EU/UK/KR route (never on global public pages) use H3 (under US$20M, visible credit); for US/EU/UK/KR-targeted releases or revenue above the cap use Wan 2.2 S2V-14B or Kandinsky 6.0. Change the visual every 3-5 seconds and add cards and subtitles in post.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Talking Head, Avatar & UGC): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Talking Head, Avatar & UGC, if not, go straight to the fallback rather than shipping first and fixing rights later. For Talking Head, Avatar & UGC, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual brief; Qwen3 gap check; portrait, voice-clone and appearance releases; licence ledger | Manual brief + signed appearance/voice releases first | Qwen3 8B gap check | Decide between real presenter, avatar or voice-only before anything else. No written release means no clone and no digital double. |
| 01 Story | Human topic and persona; Qwen3; Qwen2.5 | Human arc: three-second hook, identity/trust, three points, turn, action | Qwen3 8B drafts five hook options | Talk like a person: lead with a pain point or surprise. Never invent first-hand tests the creator did not perform. |
| 02 Script | Talking-head script template; Qwen3 14B/8B; Qwen3-TTS test read | Human-locked script + Qwen3-TTS test read to time the cut | Qwen3 14B polish; CosyVoice 3 for English test | Keep each sentence within one subtitle line, strip written-style phrasing, time it at 4-5 Chinese characters or about 2.5 English words per second, and leave breaths. |
| 03 Storyboard | Manual three-line A-roll, B-roll and card table; Qwen3; Qwen2.5 | Three lines: presenter camera, B-roll inserts, keyword cards | Qwen3 8B adds B-roll ideas | Match every point with a literal visual. Keep B-roll relevant and draw the vertical safe zone and subtitle line before generation. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; Z-Image Turbo; MOSS-Image; FLUX 3 Klein (under US$5M); MiniMax-H3-Image (default non-US/EU/UK/KR limited regions) | Qwen-Image 2512 avatar/scene anchors; Qwen-Image-Edit 2511 locks wardrobe and lighting | Z-Image Turbo drafts; FLUX 3 Klein under US$5M multi-reference | Lock five to eight consistent face, wardrobe and background anchors. Never use a real person photo without permission, and never script fake testimony. |
| 05 Voice and sound | Qwen3-TTS 0.6B CustomVoice; VoxCPM2; CosyVoice 3; CosyVoice 3; Chatterbox archived; ACE-Step 1.5; MOSS-SoundEffect; faster-whisper | Authorised clone Qwen3-TTS 0.6B CustomVoice; otherwise CustomVoice or VoxCPM2; ACE-Step 1.5 score | 0.6B CPU; CosyVoice 3 dialect; CosyVoice 3 English | Choose voice before face. Cloning requires a signed release; listen for filler words, breaths and number pronunciation. Never pretend to be a doctor, expert or real customer. |
| 06 Shot generation | MiniMax H3 native dialogue/lip sync; Wan 2.2 S2V-14B; Kandinsky 6.0; LatentSync 1.6; MuseTalk; MultiTalk; EchoMimicV3; Wan 2.2 5B or LTX-2.5 for B-roll | Tier A: H3 on the limited non-US/EU/UK/KR route (never on global public pages), under US$20M and with credit; or Wan 2.2 S2V-14B with a licensed presenter. Tier B: Kandinsky 6.0. Re-voicing live footage: LatentSync 1.6 or MuseTalk | Wan 2.2 5B + narration + live B-roll for zero conditions; tier C films live and edits | Native audio-video models cut lip-sync work; H3 leads but needs under US$20M, a visible credit and higher VRAM. For US/EU/UK/KR-targeted releases fall back to Wan 2.2 S2V or Kandinsky 6.0. For pure B-roll use LTX or Wan; inspect hands, mouth and performance shot by shot; skip unverified models.
| 07 Edit | FFmpeg; Kdenlive/Shotcut; Audacity | FFmpeg removes dead air and inserts cards/B-roll on speech beats | Kdenlive or Shotcut hand polish | The hook must land in the first three seconds and the picture should change every 3-5 seconds. Keep big captions in sync and hit platform loudness. |
| 08 Finish | faster-whisper; Qwen3-ASR; FFmpeg loudnorm; Inkscape cards; OFL fonts | faster-whisper subtitles + human pass + emphasised keywords; FFmpeg 9:16 | Qwen3-ASR for difficult audio; SeedVR2 for soft source | Zero subtitle typos; recheck digits, prices and claim words. Cover and title must match the actual content, and ad disclosure must be present where required. |
| 09 Delivery | Archive script; portrait and voice releases; licence ledger; decision-log | Six deliverables + releases + source media + platform variants | Multilingual subtitle or dub versions | The clone release chain must be auditable. Label avatars where platforms require and keep a takedown or withdrawal process ready. |

## Worked example and case review: what good looks like

Example: a 45-second kitchen-appliance talk with a three-second hook, seven seconds of presenter trust, three benefits each backed by five seconds of B-roll, then a demo and CTA. The creator signs a voice release and records three Qwen3-TTS 0.6B takes. On the limited non-US/EU/UK/KR route (never on global public pages) with revenue under US$20M, H3 can handle lip sync with a visible credit; for US/EU/UK/KR-targeted releases use Wan 2.2 S2V on filmed presenter footage.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Avatar lips drift or expression freezes | Visuals generated before the final voice track or stitched across sentences | Lock final audio and generate lip sync sentence by sentence | If still uncanny, film the real presenter and re-voice instead |
| Account flagged for fake testimony or unlicensed cloning | Script impersonates an expert or uses a voice without a release | Take the post down, keep the takedown record and rewrite | Use only the creator-approved voice with a visible AI label |
| Viewers scroll past the first three seconds | Opening is a greeting with no tension or benefit | Move the sharpest contrast or result to the opening | Add a bold caption hook and shorten the setup |

## Acceptance checklist

- [ ] Portrait, voice and appearance releases signed with scope and expiry
- [ ] Hook appears within three seconds and visuals change every 3-5 seconds
- [ ] Lips, teeth and hands show no obvious collapse
- [ ] Zero subtitle typos; numbers, prices and claims checked
- [ ] Avatar or synthetic voice labelled as platforms require
- [ ] Takedown path, source audio and release copies archived

## Input checklist: five things to gather before you start

- **Idea and script**: for Talking Head, Avatar & UGC, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Talking Head, Avatar & UGC: Local AI Video Pipeline (P4).
- **References and source assets**: for Talking Head, Avatar & UGC, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Wan 2.2 S2V-14B/5B (Apache-2.0, licensed presenter or original synthetic avatar) + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional or revenue con) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Talking Head, Avatar & UGC, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `talking-head-ugc/brief.md`, `talking-head-ugc/prompts.csv`, `talking-head-ugc/audio/`, `talking-head-ugc/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Talking Head, Avatar & UGC, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | MiniMax H3 primary for talking-head shots (US/EU/UK/KR regional exclusions apply: limited release outside those markets only; never on global public pages; under US$20M; visible “Powered by MiniMax H3” credit) + Qwen-Image 2512 + Qwen3-TTS 0.6B + ACE-Step 1.5; zero-condition fallback Wan 2.2 S2V-14B/5B. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Wan 2.2 S2V-14B/5B (Apache-2.0, licensed presenter or original synthetic avatar) + Qwen3-TTS 0.6B + ACE-Step 1.5; no regional or revenue conditions. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B: Kandinsky 6.0 (MIT, lip sync) or LatentSync 1.6/MuseTalk for re-voicing existing footage; tier C: film a real person on a phone with a teleprompter and edit locally. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: H3 is permitted only for a limited release outside the US, EU, UK and South Korea (never on global public pages), under US$20M and with a visible Powered by MiniMax H3 credit. IndexTTS2 needs registration and written commercial authorisation. Voice cloning is limited to people who signed a release; Qwen3-TTS, Wan S2V and Kandinsky 6.0 are zero-condition options.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P4-talking-head-ugc-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Talking Head, Avatar & UGC: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P4-talking-head-ugc/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- MiniMax H3 announcement: https://www.minimaxi.com/news/minimax-h3-open-source
- Wan 2.2 S2V model card: https://huggingface.co/Wan-AI/Wan2.2-S2V-14B
- Qwen3-TTS repository: https://github.com/QwenLM/Qwen3-TTS
- Kandinsky repository: https://github.com/kandinskylab/kandinsky-5
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Talking Head, Avatar & UGC
> Status note (Talking Head, Avatar & UGC): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
