---
name: prompts-system
description: Build and execute production-ready image, video, and audio workflows for AI film projects, including shot planning, audio production, and timeline review.
---

# Prompts System

Use this skill as the routing layer for AI-film prompt work. Preserve the user's selected renderer, visual direction, project assets, and approval boundaries.

## Route the request

- When onboarding to a new AI-film project or orienting an agent across the project folder and local tools, read [`PROJECT_ONBOARDING.md`](PROJECT_ONBOARDING.md) and the project's own `PROJECT.md`, then load only the task-relevant modules below.

- When a request needs a defined video category or format-specific creative constraints, read `content-formats/SKILL.md` first, then route to screenplay development and shot planning as appropriate.
- For sustained development of an initial idea into a user-approved screenplay/story outline, read `screenplay-development/SKILL.md`. Hand the completed outline to `shot-planning/SKILL.md` only when the user asks to plan scenes or shots.
- For visual DNA and reusable technical style language, read the matching file in `style-profiles/`.
- For prompt construction, read the relevant architecture in `prompts_structure/`:
  - `world_view/` for a visual constitution or world-building frames.
  - `concept/` for character, entity, location, prop, or VFX concepts.
  - `frame/` or `keyFrames/` for still camera references and keyframe sets.
  - `shot/` for a continuous single video shot.
  - `sequence/` for a result containing multiple timed cuts.
- For a script outline or scene that needs shot design, read `shot-planning/SKILL.md` to plan the shots and output a shot breakdown before storyboards or media generation.
- For an actual shot-to-media run, read `prompt-execution/SKILL.md` before submitting media work.
- For a scene with generated shots or a first edit, read `editing-review/SKILL.md` to review the actual timeline and plan revisions; use `prompt-execution/SKILL.md` to produce any new or revised shots.
- For character voice design, dialogue conversion, music, sound effects, mixing, or audio-track edits, read `audio-production/SKILL.md`. Use `editing-review/SKILL.md` to review how sound works with the cut; use `audio-production/SKILL.md` for audio craft and processing.
- For the local Flux.2 Klein → MiniMax H3 app at `D:\files\code\ai_image_video_generator`, also read `prompt-execution/references/ai-image-video-generator.md`.

## Production rules

- Treat renderer-specific limits as execution constraints, not creative defaults.
- In the local MiniMax H3 integration, every output width and height must be divisible by 32. The local app's default duration is 8 seconds only when duration is omitted; it is not a mandatory duration.
- Use a single-shot prompt for one continuous shot. Use a sequence prompt only when the requested result contains cuts.
- Inspect and approve reusable character, location, and prop anchors before generating dependent shots when continuity matters.
- Do not overwrite approved legacy assets unless the user asks to replace them.

## Reference

`README.md` is a human-facing directory map. It is not the instruction entry point.
