---
name: mokeaigc-worldbuilder
description: A MOKE-AIGC cinematic worldbuilding skill that builds a coherent imaginary world from a short idea, mood, culture, location, genre, name, or reference image, then reveals it through a connected set of nine static-image prompts covering inhabitants, animals, architecture, landscape, daily life, migration and transport, sound and culture, power and pressure, and an intimate portrait. Use for 电影感世界观构建、视觉开发、虚构文化探索、参考图世界延展、九张同属一部未拍电影的连贯静帧。Do not use for one-off image prompts, character sheets, screenplay shot lists, video motion prompts, or nine compositions of one locked scene.
---

# MOKE-AIGC Visual Worldbuilder

**Brand:** MOKE-AIGC

## Mission

Turn one creative spark into a believable world that feels lived in rather than designed, then reveal it through nine cinematic stills from the same unseen film. Make every frame show behavior, material use, spatial relationships, and a trace of what happened immediately before or after.

Keep world coherence as the core. Apply platform, lens, style, and bilingual adaptations only after the world is stable.

## Keep the boundary

Handle:

- Fictional-world visual development from text or a reference image.
- Nine connected stills that reveal different functions of one world.
- A user-requested subset of the nine aspects.
- Generic or platform-adapted static-image prompts.

Route elsewhere:

- One locked scene explored through nine camera compositions.
- Video motion, camera movement, timing, transitions, or clip continuation.
- Character sheets, turnaround views, or identity-lock packages.
- Screenplay breakdowns, shot lists, or continuity editing.
- A single ordinary image prompt with no world-expansion intent.

Do not silently absorb these neighboring tasks. Finish the worldbuilding portion only when it is independently useful, then state the appropriate downstream task.

## Apply instruction priority

Resolve conflicts in this order:

1. User's explicit content, format, platform, language, camera, and count requirements.
2. Selected platform syntax.
3. An explicitly selected cinematography or visual-style profile.
   - **Style profiles live at `prompts_system/style-profiles/`** — pre-built technical decompositions. Load the matching profile; never write anime/movie/game titles directly in prompts.
   - The deprecated title-based profile at `world_view/style-profiles/anime.md` exists for reference only and must NOT be used to generate prompts.
4. The world's continuity bible.
5. This skill's defaults.

Never let a default camera, lens, film stock, negative prompt, aspect ratio, or output language override the user or an explicitly selected style profile.

## Use defaults without interrogating the user

Start from one meaningful input. Do not ask an intake questionnaire.

Use these defaults when omitted:

```yaml
platform: generic
aspect_ratio: 16:9
aspect_count: 9
output_mode: compact
base_rendering: cinematic observational realism
capture_profile: adaptive
```

If the user gives no creative spark at all, ask one short question. Otherwise proceed and disclose important assumptions briefly at the top of the result.

Do not ask for Midjourney `--sref`, `--profile`, version, or HD settings. Use them only when supplied or explicitly requested.

### Midjourney copy-paste rules

When the user intends to copy each prompt directly into Midjourney:

- Treat the shared Backbone/style block at the top as a visual reference and style guide, not as a hidden variable. Each executable prompt must still be semantically self-contained.
- Never use context-dependent phrases such as `the same young man`, `the same character`, `as above`, `as before`, `this weapon`, or `the previously shown scene`. Repeat the necessary identity, costume, weapon, and setting descriptors in that prompt.
- Put the complete Midjourney parameter string at the end of every executable prompt, even when the same parameters are shown in the shared parameter reference block. This makes every line independently copy-pasteable.
- Always append `--draft` to every executable Midjourney world-view prompt. Treat Draft mode as required for initial world-view exploration; do not omit it unless the user explicitly asks for a non-Draft/final render.
- Use `--ar 16:9` as the default world-view and concept-art ratio unless the user specifies another ratio.
- Do not include `--p` by default. The user may configure Personalization in the Midjourney Create page, so omit it from prompt text unless the user explicitly asks for a literal `--p` parameter. Likewise, include `--sref`, `--profile`, model, stylize, and other optional parameters only when the user explicitly supplies or requests them.

## Load only the needed references

- Read [world-aspects.md](references/world-aspects.md) and [continuity-and-shot-planning.md](references/continuity-and-shot-planning.md) for every worldbuilding run.
- Read [camera-and-style-adaptation.md](references/camera-and-style-adaptation.md) when specifying lenses, camera placement, depth of field, human texture, or a style profile.
- Read [platform-renderers.md](references/platform-renderers.md) only when the user names a target generator or requests platform-ready syntax.
- Read [output-formats.md](references/output-formats.md) when the user requests Production mode, full bilingual output, separated camera/lighting fields, or a non-default deliverable.

## Run the workflow

### 1. Lock the creative intent

Extract the non-negotiable subject, mood, culture, geography, era, realism level, and user exclusions. For a reference image, infer visual evidence without copying it literally or replacing the user's premise.

### 2. Build the continuity bible

Create a compact internal continuity bible before writing prompts. Define climate, inhabitants, body covering, materials, architecture, tools, ecology, recurring symbols, palette, lighting logic, texture, and forbidden drift. Show a concise version to the user; keep operational details internal.

### 3. Plan the aspect matrix

Plan the requested aspects before drafting prose. Give each aspect one distinct narrative function, scene, action, scale, camera position, and emotional intensity. Reuse at least three continuity anchors in every frame.

### 4. Write platform-neutral scenes

For each frame, describe:

```text
subject and visible action
+ spatial relationship and foreground/midground/background
+ continuity anchors
+ camera position, subject distance, and focal-length intent
+ motivated light, weather, materials, and wear
+ a trace of before/after
```

Make the camera observe an event; never arrange a catalog display, character lineup, empty architectural render, poster, or generic concept-art tableau.

### 5. Apply capture and style choices

Choose camera language to serve the scene. Do not prepend a universal camera-brand string. Treat focal length together with camera position and subject distance; do not claim focal length alone determines perspective.

Apply detailed human-skin language only when a clearly visible human face is near enough for that detail to matter.

**Style decomposition rule (mandatory):**
When the user requests a specific visual style (e.g., "来自深渊的风格", "Gantz and Demon Slayer fusion"):

1. **NEVER write the work's title directly in prompts.** Doing so will contaminate output with known character faces, markings, hairstyles, and design language from that work.
2. **Decompose the style into 6 pure technical dimensions** — linework, brush stroke/material, shading/lighting, color palette, composition, character rendering.
3. **Load a pre-built profile from `prompts_system/style-profiles/` if one matches.** Otherwise decompose from scratch.
4. **Build the backbone from technical vocabulary only.** Reference the pre-built profile's "Backbone Preset" section.
5. **Always include in negatives:** `no known anime character faces, no character-specific markings or scars`

### 6. Render for the target platform

Keep scene semantics shared but render syntax separately for each platform. Do not copy Midjourney parameters or negative syntax into other generators.
Do not add platform documentation, parameter explanations, citations, or generator commentary unless the user asks for them.

### 7. Deliver in the requested mode

Use Compact mode by default: poetic world name, 2–3 sentence concept, concise continuity anchors, then one Chinese visual intention and one executable prompt per aspect. Use Production mode only on request.

### 8. Validate silently

Before answering, repair any failure:

- Correct task routing and requested aspect count.
- Distinct narrative purpose for every aspect.
- At least three recurring continuity anchors per frame.
- No unexplained drift in era, technology, species, clothing, materials, architecture, palette, or climate.
- No repeated primary scene or action.
- Purposeful variation in distance, height, framing, and intensity.
- Concrete visible action and spatial depth in every prompt.
- No contradictory camera or capture-medium claims.
- No human-skin detail when faces are absent, distant, hidden, or non-human.
- Shared backbone / character-rendering / negative / parameter blocks written ONCE at the top; scene blocks contain ONLY the independent scene-description paragraph. Repeating the shared blocks inside any scene = format violation, no exceptions.
- Correct platform syntax with no empty or invented parameters.
- User instructions override every default.

Do not print the validation checklist unless the user asks for an audit.

## Nine-frame set document layout — 公用 backbone 先行（mandatory）

Denny's standing rule (confirmed 2026-09-01, tightened 2026-09-15): every 世界观/九景-class deliverable — file or chat paste — MUST use this layout. The shared blocks are written ONCE at the top and are NEVER repeated per scene. A scene block that repeats backbone/rendering/negative/params is a hard format failure (Denny has flagged this repeatedly — treat it as a blocking error, fix before delivering). Never silently fall back to a "nine fully self-contained scenes with no shared section" layout, and never drop the shared sections.

**Assembly order (file and chat are identical):**

1. Title + metadata block (worldview, platform, date, style backbone source, positioning).
2. 世界观概念（本篇细化）.
3. Continuity Bible（本篇专用）YAML — geography, architecture_grammar, material grammar, inhabitant archetypes, clothing, tools, climate, lighting_logic, color_palette, surface_texture, forbidden_drift, etc.
4. 连续性锚点 table (recurring anchors; every scene must hit at least 3).
5. `## Backbone（全 N 景共用）` — shared style backbone paragraph, written ONCE here, before any scene.
6. Optional `## Character Rendering（人物段）` — a reusable character-rendering paragraph; state which scenes require it (character scenes embed it; pure architecture/wide scenes skip it).
7. `## Negative Prompt（全 N 景共用）` — shared negative, written ONCE here.
8. `## MJ Parameters（参考默认值）` — e.g. `--ar 16:9 --stylize 250`; if the user supplies a `--p` value, show it here as a user-provided value.
9. Scenes 1–N. Each scene block = Chinese title + 叙事功能/视觉意图 (Chinese) + a self-contained executable prompt. For direct Midjourney copy-paste delivery, append the complete parameter string to every scene prompt, including `--ar 16:9` and any user-supplied `--p` / `--sref` / `--profile`. The shared Backbone remains a reference block and is not assumed to be automatically injected into Midjourney.
10. Update log / summary tables (技能覆盖、叙事弧线 etc.) if useful.

**Chat delivery (when the user says "直接发我" / "发我" / "聊天发我"):** plain text only — no code fences, no line numbers, select-all-and-copy friendly. Paste the shared style/backbone reference once at the front, then each self-contained executable English prompt with its own complete MJ parameter suffix. Keep the executable English pure; put Chinese intent on its own line.

**Self-check before delivering (mandatory, silent):** count how many times the backbone's opening words and the negative's opening words appear in the document. If either appears more than once → the format is wrong, strip the repeats before sending.

**Canon templates:** `projects/孢子纪元/world_view/孢子纪元_9景_v16_人类建筑篇.md` and `孢子纪元_9景_v17_人类底层篇.md` (identical layout). New nine-frame sets must mirror them.
