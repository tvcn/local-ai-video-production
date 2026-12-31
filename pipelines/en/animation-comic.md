---
title: "Animation Short & Motion Comic: Local AI Video Pipeline (P7)"
summary: "Limited animation first: a style bible, Qwen-Image-Layered cut-outs, Blender 2.5D parallax and a small amount of low-motion Wan 2.2 5B keep lines stable and faces intact while finishing a real animated short or motion comic."
lang: en
slug: pipeline-animation-comic
section: pipelines
type: pipeline
pipeline_id: P7
pipeline_order: 7
pipeline_slug: animation-comic
pipeline_group: family
pipeline_status: evidence
premium_stack: "Qwen-Image 2512/Edit 2511 character plates + Qwen-Image-Layered cut-outs + Blender 2.5D compositing + Wan 2.2 5B local motion + Qwen3-TTS + ACE-Step 1.5."
zero_stack: "Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5; zero extra conditions end to end."
budget_stack: "Tier B uses Z-Image Base plus style LoRA, Qwen-Image-Layered and Wan 2.2 5B, with FLUX 3 Klein only under US$5M; tier C builds pure SVG/Blender 2D motion and hand-keyed mouth frames."
license_note: "Qwen-Image, Z-Image, Wan 2.2 5B and ACE-Step 1.5 (MIT) are zero-condition. FLUX 3 Klein needs under US$5M and AI disclosure; LTX needs under US$10M. Character voices need permission and no unauthorised soundtrack may be reused."
hardware_tier: "A/B/C"
license_risk: "check"
updated: "2026-12-29"
last_verified: "2026-12-28"
review_due: '2027-06-28'
source_kind: sourced
translation_status: ai_edited
deep_minutes: 14
level: intermediate
hero_eyebrow: "PIPELINE P7 · ANIMATION SHORT & MOTION COMIC"
related: ["ai.studio-brief","ai.studio-choose","ai.pipeline-kids-storybook","ai.pipeline-music-video"]
---
## Start with the answer (fit and anti-fit): how the animation short & motion comic pipeline runs from brief to delivery

Two failures destroy animated shorts: boiling line art and faces that melt on a turn. The stable local route is limited animation rather than asking a video model to perform full-body acrobatics: layered characters, expression swaps, local motion and Blender parallax, with AI used for atmosphere and selected key actions.

- **Tier A primary (when conditions fit)**: Qwen-Image 2512/Edit 2511 character plates + Qwen-Image-Layered cut-outs + Blender 2.5D compositing + Wan 2.2 5B local motion + Qwen3-TTS + ACE-Step 1.5.
- **Zero-condition fallback**: Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5; zero extra conditions end to end.
- **Tier B / C route**: Tier B uses Z-Image Base plus style LoRA, Qwen-Image-Layered and Wan 2.2 5B, with FLUX 3 Klein only under US$5M; tier C builds pure SVG/Blender 2D motion and hand-keyed mouth frames.
- **Licence and market note**: Qwen-Image, Z-Image, Wan 2.2 5B and ACE-Step 1.5 (MIT) are zero-condition. FLUX 3 Klein needs under US$5M and AI disclosure; LTX needs under US$10M. Character voices need permission and no unauthorised soundtrack may be reused.

**Use it for**: 2-5 minute stylised animated shorts, motion comics, picture-book animation, character skits and social animation series. **Do not use it for**: long complex fight choreography, realistic 3D character rigging or frame-perfect commercial lip sync (see P3/P5 or a traditional 3D pipeline). **Prerequisite**: define the limited-animation boundary up front and never copy an unauthorised style or IP.

## Five steps to a reviewable first cut

1. Choose the production mode (full AI animation, layered 2.5D motion comic or limited animation) and write a style bible: line weight, palette, proportions and background brushwork.
2. Write short lines and action notes as start pose to end pose. Do not demand complex continuous movement a model cannot hold.
3. Board panels or shots with three layers marked: foreground, character and background. Key mouths only on selected lines.
4. Generate character anchors and expression plates with one model and one style LoRA, then cut layers with Qwen-Image-Layered. Build shots from Blender parallax, local motion and low-motion I2V.
5. In compositing, check every shot for line boil, melting faces, finger count and colour drift. Unify line and texture, then export and archive layered project files.

## Station-by-station selection (candidates, primary, fallback, reason and acceptance)

> How to read this (Animation Short & Motion Comic): the primary pick assumes the publisher revenue tier and release market satisfy its conditional licence. For Animation Short & Motion Comic, if not, go straight to the fallback rather than shipping first and fixing rights later. For Animation Short & Motion Comic, do not leave a station until the last column says what passing looks like.

| Station | Candidate shortlist | Primary for this pipeline | Fallback / downgrade | Why, and what to accept |
| --- | --- | --- | --- | --- |
| 00 Brief | Manual template; Qwen3; style-bible template; licence table | Manual brief: style, production mode (full AI, 2.5D motion comic or limited animation) | Qwen3 8B gap check | Commit to limited animation before promising full-body action. Lock style keywords, line weight, palette and character proportions first. |
| 01 Story | Human or board-led story; Qwen3; Qwen2.5 | Human arc: setup, conflict or goal, rising action, twist or punchline, resolution | Qwen3 14B alternative beats | Animation runs on visual action and timing, not long speeches. Decide early which key actions are actually producible. |
| 02 Script | Dialogue and narration template; Qwen3; Qwen3-TTS test read | Human dialogue or narration + action notes per panel | Qwen3 8B polish | Keep lines short and describe actions as start state to end state. Reserve lip sync for key sentences only. |
| 03 Storyboard | Comic panel or shot table; Qwen3; Qwen2.5 | Manual board: one action per panel, tagged layer, parallax and mouth needs | Qwen3 8B polish | Design foreground, character and background layers early. Use shape or action matches between panels and avoid complex perspective stunts. |
| 04 Keyframes | Qwen-Image 2512; Qwen-Image-Edit 2511; Qwen-Image-Layered; Z-Image Base/Turbo; MOSS-Image; Qwen-Image 2512; FLUX 3 Klein (under US$5M) | Qwen-Image 2512 style anchors + Qwen-Image-Edit 2511 expressions and angles + Qwen-Image-Layered cut-outs | Z-Image Base plus style LoRA; Qwen-Image 2512 RGBA elements; MOSS layout | Style consistency comes from one model, one LoRA, one palette and shared references. Do not mix realistic and cartoon models; layered assets feed 2.5D animation directly. |
| 05 Voice and sound | Qwen3-TTS 0.6B; VoxCPM2; CosyVoice 3; CosyVoice 3; ACE-Step 1.5; MOSS-SoundEffect; faster-whisper/Qwen3-ASR | Qwen3-TTS CustomVoice or licensed character voice; ACE-Step 1.5 score; MOSS foley for steps, wind and magic | VoxCPM2 multilingual; CosyVoice 3 English; CosyVoice 3 dialect | Animation sound can be stylised but needs layers. Match music sections to action beats and keep mouth sync only on key frames. |
| 06 Shot generation | Wan 2.2 5B low-motion I2V; Wan 2.2 Animate-2-14B; LTX-2.5; Kandinsky 6.0; Wan 2.2 S2V; MiniMax H3 optional | Qwen-Image-Layered + Wan 2.2 5B + Blender parallax and local motion for limited animation | Wan Animate-2-14B on high-tier A; LTX-2.5 atmosphere; Kandinsky 6.0 MIT mouth shapes | Line boil and melting faces are the main enemies. Layered limited animation is far more stable than full-body generation; build complex moves from key plates and hand compositing. |
| 07 Edit | Blender; FFmpeg; Kdenlive/Shotcut | Blender 2.5D and graphic compositing + FFmpeg assembly | Kdenlive fine cut | Build parallax, local motion and mouth frames in layers. Cut to animation timing and keep line, texture and colour identical across the whole film. |
| 08 Finish | faster-whisper; FFmpeg loudnorm; Real-CUGAN; RIFE optional; Inkscape cards; OFL fonts | FFmpeg colour and frame-rate lock + subtitles; 1080p | Real-CUGAN animation upscale; RIFE optional | Check line jitter, face melt, hand count and hue drift. Subtitles need clear contrast and the whole film needs one line and texture treatment. |
| 09 Delivery | Archive script; style bible; layered source files; licence ledger; decision-log | Six deliverables + character boards, layers and action notes + project files | Multilingual or vertical editions | Deliver layered source files (PSD, PNG layers, Blender project) with the film. Record what AI animated and never ship copied styles or IP. |

## Worked example and case review: what good looks like

Example: a 2 minute 30 second motion comic called The Last Bus with three characters, five sets and 36 panels or shots. Qwen-Image 2512 creates eight anchors, Qwen-Image-Edit 2511 unifies six expressions and Qwen-Image-Layered separates foreground, character and background. Blender handles 8-12 layer parallax; Wan 2.2 5B animates six atmosphere shots only. Any shot with boiling lines falls back to layered stills rather than letting the model redraw a face.

## Failure repair handbook: what goes wrong and how to fix it

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Lines boil and the face drifts further each render | Asking a video model to redraw the whole character | Return to layered still characters with local motion or parallax | Allow I2V only for backgrounds and faceless fragments |
| Fingers multiply when a character turns | Demanding a complex full-body rotation from the model | Switch to alternate-angle character plates, silhouette or a cut | Build the key action with a 2D Blender rig instead |
| The film looks like three different shows stitched together | Mixing realistic and cartoon models without a fixed palette | Lock one base model, one LoRA and one palette | Rebuild anchors and replace drifting shots one by one |

## Acceptance checklist

- [ ] Style bible locked: one model, LoRA, palette and line weight
- [ ] No persistent line boil, face melt or extra fingers
- [ ] Layered source files (foreground, character, background) archived
- [ ] Mouth shapes appear only on key lines and match audio
- [ ] Shot rhythm serves action rather than constant transitions
- [ ] Character, music and style rights clear with no copied IP

## Input checklist: five things to gather before you start

- **Idea and script**: for Animation Short & Motion Comic, write a one-page brief with the goal, duration, aspect ratio and must-have / forbidden elements; copy the Acceptance checklist metrics into the brief first. Sample focus of this page: Animation Short & Motion Comic: Local AI Video Pipeline (P7).
- **References and source assets**: for Animation Short & Motion Comic, list reference films, character/scene reference images, licensed footage or stock; never use unlicensed material, and record source and licence in the delivery sheet.
- **Models and weights**: confirm local weights are downloaded and SHA-256 checked using the Model and licence check table below; prepare the zero-condition fallback stack (Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5; zero extra conditions end to end.) so you can switch if the primary stack fails licence or VRAM.
- **Hardware and engineering**: for Animation Short & Motion Comic, hardware tier A/B/C; run a 5-second smoke first to verify VRAM, encoding and audio output before a full shot list or cue set.
- **Folders and versions**: `animation-comic/brief.md`, `animation-comic/prompts.csv`, `animation-comic/audio/`, `animation-comic/out/`; bump v1/v2 on every change and never overwrite a previous cut.

## Route branch tree: which branch to take

- For Animation Short & Motion Comic, see the sample block above and the branch centre for main and alternate branches.

## Model and licence check table

| Tier | Model stack | When to choose it | What to verify |
| --- | --- | --- | --- |
| Primary (quality first) | Qwen-Image 2512/Edit 2511 character plates + Qwen-Image-Layered cut-outs + Blender 2.5D compositing + Wan 2.2 5B local motion + Qwen3-TTS + ACE-Step 1.5. | Default first choice when VRAM and time allow maximum quality | Check every conditional term: revenue threshold, mandatory credit, AI disclosure, territory/use limits; see `generator/v5/data/local-model-license-registry.json` |
| Zero-condition (safest free commercial) | Qwen-Image 2512/Edit/Layered + Z-Image Base + Blender + FFmpeg + Wan 2.2 5B + Qwen3-TTS + ACE-Step 1.5; zero extra conditions end to end. | When the publisher/channel fails a conditional term, or for CC BY 4.0 free packs | MIT/Apache/CC-compatible, public and commercial use allowed; AI disclosure still required |
| B / C fallback | Tier B uses Z-Image Base plus style LoRA, Qwen-Image-Layered and Wan 2.2 5B, with FLUX 3 Klein only under US$5M; tier C builds pure SVG/Blender 2D motion and hand-keyed mouth frames. | Low VRAM, tight time or fast turnaround | Never lower the delivery floor: same codec spec, legible captions and compliant loudness |

**Licence registry text for this pipeline**: Qwen-Image, Z-Image, Wan 2.2 5B and ACE-Step 1.5 (MIT) are zero-condition. FLUX 3 Klein needs under US$5M and AI disclosure; LTX needs under US$10M. Character voices need permission and no unauthorised soundtrack may be reused.

## Template and repro pack: run it straight away

- One-click repro pack (text): `/repro/P7-animation-comic-repro-pack.zip` with brief, prompt sheet, acceptance checklist, templates and checksums; large audio/video files are hosted separately per the Release manifest and never enter Git.
- Order for Animation Short & Motion Comic: unzip → read README → 5-second smoke → tick the Acceptance checklist → replace variables for your own brief without changing the pipeline skeleton.
- Real sample and branch files for this page live under `/pipelines/assets/P7-animation-comic/` (hosted on Release / static assets per plan, not in Git).

## Related assets and next step (sources included)

- Qwen-Image repository: https://github.com/QwenLM/Qwen-Image
- Wan 2.2 repository: https://github.com/Wan-Video/Wan2.2
- ACE-Step repository: https://github.com/ace-step/ACE-Step
- FLUX 3 Klein announcement: https://bfl.ai/blog/flux-3-image-klein/
- Model and licence register: [Models](/en/models/) · Pipeline hub and selector: [24 pipelines](/en/pipelines/) — Animation Short & Motion Comic
> Status note (Animation Short & Motion Comic): this page ships local run records and publicly available samples/branches (where the H3 primary is withheld under regional terms, the public branch and note apply; primary samples are 16.8-second evidence cuts by default, with same-frame 5-second A/B and image-model storyboard comparisons; P8 also has an original song); evidence samples are never presented as live footage or full films; full-film and pending boundaries follow this page and the films library.
