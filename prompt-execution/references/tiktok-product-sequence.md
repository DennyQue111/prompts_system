# TikTok Product Sequence Mode

Use this lightweight execution route for short, product-led TikTok demonstrations where the viewer mainly needs to understand the product, its use, and its setting. It complements the full shot-by-shot route; it does not replace it for story-driven work.

## When this route fits

Use sequence mode when all of these are true:

- The project is a TikTok product promotion or practical product demonstration.
- The product and its use are the main subject; the video does not depend on a dramatic character arc or complex plot.
- A screenplay/voiceover and an ordered shot breakdown can describe the beats clearly, but exact continuity between every adjacent shot is not essential.
- The selected video model can generate the intended duration and accept the chosen references in one sequence request. If the project exceeds a model's per-request limit, divide it into ordered segments (for example A/B) and record the boundary.

Prefer the full shot-by-shot route when exact hand/object choreography, spatial continuity, match cuts, complex camera paths, character acting, plot turns, or precise editing rhythm carry the meaning. If a test generation reveals that the sequence model cannot preserve the product or the ordered beats, revise the sequence prompt/references or switch to per-shot production.

## Lightweight sequence workflow

1. **Define the format and audience.** Confirm the product category, intended market, target user, practical use context, platform/aspect ratio, requested duration, and whether voice/audio should be generated or added later. Follow `content-formats` for the selected project type and the user's explicit requirements when they differ from its defaults.
2. **Develop the message and beats.** Use `screenplay-development` to establish the hook, product reveal/use, benefit supported by the supplied facts, and close. Use `shot-planning` to order the visual beats, assign approximate timings, describe framing/action/camera, and note only the continuity constraints that matter. Keep the shot breakdown as the planning and review source even when the video model will generate the sequence in one request.
3. **Create only the necessary visual references.** Prepare a product identity reference and one representative location reference. Add a presenter reference only when useful for consistency. For hands-only demonstrations, a clear hands/skin/wardrobe reference is sufficient; do not require a full-body or multi-view character sheet. For a visible face or recurring presenter, create the minimum reference needed to preserve appearance. Add other assets only when they solve a concrete continuity or generation problem.
4. **Choose a sequence reference strategy.** Read the chosen model's Prompt Structure and execution adapter. Use a storyboard/contact sheet only if it materially helps communicate the ordered beats and the model can interpret it; otherwise use the shot breakdown in the prompt. State each reference image's role explicitly (for example, storyboard for beat order/layout, product image for product identity, hands reference for visible hands, location image for environment). A layout reference must not redefine product or character design.
5. **Write and submit one request per sequence segment.** Describe the overall look and stable product/setting, then give a readable timed progression of beats, camera changes, dialogue/voiceover, and ending. Use native model syntax and the adapter's image order/fields. Keep a segment within the verified model/application duration limit. For multi-segment projects, preserve the approved order, segment durations, transition at each boundary, and any state reset needed at a hard cut. Do not claim per-shot generation when the model was submitted one sequence request for the whole segment.
6. **Track each submitted segment.** Save the exact rendered prompt, reference order and roles, width/height, frame rate, requested duration, task ID, submission time, output path, and actual media metadata. Treat each sequence segment as the unit of submission and status tracking; retain the shot breakdown as the unit of creative planning.
7. **Review the generated result.** Use `ffprobe` to check actual duration, frame rate, dimensions, frame count, and audio streams. Review representative frames across every beat and the segment boundaries; watch/listen to the result when playback is available. Verify product identity and function, beat order, intended users/context, hand/presenter consistency, setting, unwanted text/branding, and whether generated dialogue/audio is intelligible and matches the requested content. An audio stream's presence alone does not verify its content. Record defects and either revise within authorized generation scope or report what needs correction.
8. **Assemble and hand off.** Combine approved segments in the intended order, preserving or intentionally replacing their audio according to the project plan. Verify the final duration and media properties, and document which parts were generated as sequences versus individual shots. Keep raw segment outputs and the final export separately.

## Limits and safeguards

- Sequence mode is an execution shortcut for simple product-led work, not permission to skip screenplay intent, shot ordering, product/claim checks, media review, or project records.
- Do not promise exact per-shot timing, choreography, or dialogue synchronization unless the chosen model and result have been verified to support it.
- Do not infer a correct voiceover from the presence of an audio stream. Listen to it, or label its contents unverified and arrange a separate voiceover if exact words matter.
- Keep product claims within the source facts and customer brief. Do not invent performance, safety, endorsement, or comparative claims.
- A short TikTok guideline or preferred duration is not a hard cap when the user explicitly approves a longer multi-segment version; record the approved duration and ensure each individual model request stays within its verified limit.
