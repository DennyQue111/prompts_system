# TikTok Product Video from Reference Footage

Use this playbook when a user supplies a short social video and wants a new product-promotion video derived from it. The reference is evidence for product identity, visible use, and communication structure; it is not permission to reproduce another creator's exact script, person, setting, framing, or edit.

## 1. Inspect the source

1. Preserve the source file at its supplied path. Read its duration, aspect ratio, frame rate, audio presence, and dimensions.
2. Sample frames across the full video, including the opening hook, product reveal/use, and ending. Review audio or subtitles when available; distinguish spoken/source text from visual evidence.
3. Identify the product only to the level supported by packaging and source text. Record visible brand/product words verbatim where legible, and mark uncertain interpretation as provisional.
4. Separate the reference's reusable structure (hook, tension, product reveal, demonstration, close) from its creative expression. Invent a new script, presenter, location, wardrobe, shot compositions, and transitions unless the user asks to preserve a particular element.
5. If useful and permitted by available tools, extract a clean still or crop as a product identity reference. Keep the full source and extracted reference in `reference/` or `plate/`; never present a crop as a verified pack shot if text/pack details remain obscured.

## 2. Set claim boundaries

- Distinguish source-observable product category, brand/label, application method, and packaging from efficacy claims.
- Do not turn testimonial framing, on-screen copy, or an apparent before/after into verified evidence. Do not invent ingredients, clinical results, guarantees, safety claims, timelines, or endorsements.
- For eye-area cosmetics, do not imply medical treatment, lash growth, or guaranteed density/length unless substantiated product information was supplied. Keep demonstrations careful and avoid depicting product contacting the eye.
- Describe uncertain details as assumptions in the project record. Keep the script's benefit language inside the supplied facts.

## 3. Build the project

Use `project-structure/SKILL.md` and create `PROJECT.md`, script, paired concepts/shot-breakdown JSON, project references, concept assets, scene assets, per-shot prompts, video versions, QA frames, and export/editing records as applicable. Preserve the source; do not overwrite it. Keep intermediate and final generated assets versioned.

Create at least:

- a product/prop concept that is anchored to the source image when available;
- new presenter character concept(s) and a new use-context location concept;
- a short vertical 9:16 script, 15 seconds maximum, with a hook, clear product appearance/use, and concise close;
- a shot table whose planned durations fit the cap, leaving room for model frame alignment and transitions;
- a storyboard generated one panel per image call and assembled deterministically, plus standalone approved keyframes for shots that need them.

The product remains the visual focus. For realistic human presenters, use adults and cast for the intended market without caricature. Use direct-to-camera speech when it suits the reference and user's brief. Ensure phone-screen captions and product labels are legible in final editing; never rely on generated readable packaging copy.

## 4. Generate and verify

- Carry the user's explicit renderer and platform preferences through the full pipeline. For GPT image generation, persist actual generated files and record prompt/version/source. For RunningHub video, use the configured AI App route and current width/height inputs; do not infer node mappings from a stale export.
- Bind reference image order to each model's adapter and record it in the request JSON. Submit shots individually unless the app exposes a verified batch facility.
- After each video completes, inspect the downloaded file with `ffprobe` for actual duration, resolution, frame rate, frame count, and audio. Check representative frames and watch/listen to the generated result when playback is available.
- Maintain visual continuity across the presenter, setting, wardrobe, prop, and shot order. If a correction requires another paid or credit-consuming generation, use user authorization already given for re-renders; otherwise stop at the concrete revision request and explain the extra generation cost/credit exposure.
- Place the completed clips into the target editing-studio project in shot order. Verify that saved clip asset paths resolve and that project frame rate and total duration match the actual media.

## 5. Handoff

Summarize the identified product and what source evidence supports it, the new script's core approach, project location, actual output metadata, editing project name, claim limitations, and any remaining QC/revision item. Do not call a saved timeline an exported final master.
