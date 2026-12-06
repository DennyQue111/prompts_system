## Description
Use this architecture when the user uploads any reference image and wants to **extract a location/environment** from it, then generate a renderer-neutral concept-location prompt that reproduces the location — preserving spatial layout, architectural character, atmosphere, and the source's intentional art direction.

The core problem this solves: reference images contain spatial and rendering evidence that pure text-to-image prompts struggle to reproduce. This structure bridges that gap by systematically deconstructing the source's visual DNA and translating it into renderer-neutral prompt language.

**Input:** Reference image + user instruction (e.g., "用这个风格生成第一幕的场景", "取这个环境的光影和色调", "保持这个构图但换成城市边缘的高架路")

**Output:** A location prompt in `core-t2i.md` format, but filled with observed (not imagined) content, plus style preservation keywords.

---

## Workflow (5 Steps)

First choose the target layout by production stage. If the user is designing the whole property or building before shots exist, use a **site master plan** and/or separate floor plan/cutaway; do not default to HDR. Use **camera-station HDR** only for a named shot-planning station after site topology is known. A reference image does not reveal unseen geography: separate observed evidence from user-approved or clearly labeled design inference.

### Step 1: Source Observation — What the Image Actually Shows

Describe ONLY what is objectively visible. Do not invent, do not embellish.

| Category | What to Observe |
|----------|----------------|
| **Geography** | Terrain type (urban/rural/mountain/coastal/industrial/void), elevation changes, natural vs built ratio, scale impression |
| **Spatial layout** | Depth planes: what's in foreground (close, detailed) → midground (main subject area) → background (depth, vanishing point). Width-to-depth ratio of the space |
| **Architecture** | Building style, era, materials, structural language (brutalist/organic/cyberpunk/vernacular/minimalist), height range, density, condition (pristine/weathered/ruined/under construction) |
| **Infrastructure** | Roads, bridges, power lines, street furniture, signage, public transport elements — what human systems are visible |
| **Time & weather** | Time of day (golden hour/midnight/overcast noon), season (if discernible), weather (clear/rain/fog/snow/haze), sky condition |
| **Light sources** | Every visible or implied light source: natural (sun/moon direction), artificial (streetlights/neon/windows/headlights/security lights), ambient (sky glow/bounce). Note color temperature and spread pattern of each |
| **Atmosphere** | Mood conveyed by the lighting and weather alone — before any narrative context. Particulate: fog/haze/rain/dust/smoke/fire embers |
| **Material palette** | Dominant surface materials visible: wet asphalt, rusted metal, smooth glass, rough concrete, polished wood, mirror surfaces, etc. How each material interacts with light |
| **Color distribution** | Background base color (% coverage) + midground accent colors + foreground detail colors. Saturation gradient across depth planes |
| **Lived-in details** | Scuffs, rust, debris, overgrowth, abandoned objects, graffiti, wear patterns — traces of use and passage of time |
| **Scale reference** | What provides the size read: human figure, vehicle, doorway, streetlight, tree |

**Rule:** If an element is obscured by shadow, depth of field blur, fog, or another object, note "not visible / obscured" — do not guess.

---

### Step 2: Style Analysis — Deconstructing the Source Rendering Aesthetic

This is the most critical section. The source image has a specific rendering style that the selected renderer must approximate. Break it down into the following dimensions:

#### 2.1 Line Quality
| Aspect | Options / Examples |
|--------|-------------------|
| Line presence | Prominent visible line art / Subtle thin lines / No visible outlines |
| Line weight consistency | Uniform / Variable (thick on structural contours, thin on interior detail) |
| Line character | Clean mechanical / Expressive brush-stroke / Sketch-like / Ink-style / Architectural precision |
| Color of lines | Black / Dark brown / Colored to match adjacent area / No lines |

#### 2.2 Shading Method
| Aspect | Options / Examples |
|--------|-------------------|
| Shading type | Flat cel shading (1-2 shadow tones, hard edges) / Soft gradient shading (smooth light→dark) / Hard shadow (Gantz-style deep black shadows, sharp edge, high contrast) / Ambient occlusion only / No shading (flat color) |
| Shadow depth | Light shadows (low contrast) / Medium (naturalistic) / Deep black (8:1+ ratio) |
| Highlight style | Sharp specular (wet surface reflections) / Soft bloom / Rim light on silhouettes / No highlights |
| How light wraps surfaces | Hard light cutoff / Soft volumetric falloff / Diffuse ambient |

#### 2.3 Color Palette & Grading
| Aspect | What to Capture |
|--------|-----------------|
| Overall temperature | Cool-dominant / Warm-dominant / Neutral / Mixed temperature (warm light + cool shadows, or vice versa) |
| Saturation level | Highly saturated / Desaturated / Selective saturation (e.g., saturated neon accents against desaturated environment) |
| Color grading feel | Teal-orange blockbuster / Cold blue sci-fi / Warm nostalgic / Bleached dystopian / Natural / Monochromatic |
| Primary colors | The 2-4 dominant colors covering the largest area |
| Accent colors | Small-area high-impact colors (neon signs, glowing UI, fire, bioluminescence) |
| Shadow color | Pure black / Cool blue tint / Warm brown tint / Neutral gray |
| Highlight color | White / Warm gold / Cool cyan / Source-color-bleeding |

#### 2.4 Material & Texture Rendering
| Material | How It's Rendered |
|----------|-------------------|
| Concrete/stone | Rough matte with visible grain / Smooth polished / Weathered with cracks |
| Metal | Mirror chrome / Brushed matte / Rusted oxidized / Anodized colored / Wet reflection |
| Glass | Clear transparent / Tinted / Frosted / Cracked / Mirror-reflective |
| Asphalt/ground | Rough with visible aggregate / Smooth worn / Wet and reflective / Cracked with weeds |
| Water | Still mirror / Rippled reflection / Rain-streaked / Murky / Bioluminescent |
| Vegetation | Detailed individual leaves / Painterly masses / Overgrown wild / Manicured |
| Fabric/canvas | Woven texture visible / Worn and frayed / Clean and taut |
| Sky/atmosphere | Clear gradient / Cloud layer detail / Fog density / Light pollution glow / Stars |

#### 2.5 Composition & Camera Language
| Aspect | What to Capture |
|--------|-----------------|
| Focal length impression | Wide-angle (expanded depth, strong foreground) / Normal (~50mm) / Telephoto (compressed depth) |
| Camera angle | Eye-level / Low angle (awe, scale) / High angle (vulnerability, overview) / Dutch tilt |
| Depth of field | Shallow (bokeh in bg/fg) / Deep (everything sharp) / Selective focus |
| Composition rule | Rule of thirds / Symmetrical / Leading lines / Frame within a frame / Diagonal dynamic |
| Aspect ratio feel | Cinematic 16:9 / Vertical / Square / Ultra-wide |

#### 2.6 Atmosphere & Environmental FX
| Aspect | What to Capture |
|--------|-----------------|
| Particulate | Fog density / Haze color / Rain intensity / Snow / Dust motes / Ember float / Light rays (god rays) |
| Volumetric lighting | Visible light beams / Light cone scatter / Atmospheric density |
| Lens effects | Lens flare / Chromatic aberration / Bloom / Vignette / Film grain |

**Style Preservation Keywords (compile from above analysis):**
After filling 2.1–2.6, distill the analysis into a compact keyword string like:
```
[line quality keyword], [shading keyword], [color grading keyword], [material keyword], [camera keyword], [atmosphere keyword], [overall style category keyword]
```

This string will be prepended to the final prompt to anchor the style.

---

### Step 3: Location Extraction — Isolate the Target

Define exactly WHAT environment is being extracted from the image:

1. **Target specification**: Which location? (full establishing shot / specific building / street level / interior / etc.)
2. **Exclusions**: What is NOT the location? (characters/creatures, narrative action, UI overlays, specific props that belong to a character rather than the environment). **Scene concept images must contain no human figures — exclude all characters from the reference image and do not add any to the output.**
3. **User content override**: If the user wants the reference's style but a DIFFERENT location content ("用这个风格画废弃的游乐场"), separate style (from reference) from content (from user instruction)
4. **Contradiction resolution**: If the user asks for something that conflicts with the reference's physical logic (e.g., "keep the neon cyberpunk lighting but make it a medieval village"), flag the tension but proceed with user's content + reference's color/light logic where possible

---

### Step 4: Spatial Deconstruction — Choose by Target Layout

#### A. Early site / compound design

For a whole property, compound, campus, or homestead, extract only visible architectural/style evidence from the reference. Then translate the user's functional requirements into an explicitly proposed site topology: boundary, main building footprint, access, paths, outdoor zones, terrain, and adjacency. Do not infer a complete site from one façade image. Mark what is observed versus proposed. Use `master_plan_layout_instruction.md`.

For rooms and interior adjacency, prepare separate floor plans; use a separate cutaway/axonometric image only when vertical organization or interior character is needed. Do not cram a plot plan, floor plan, and façade turntable into one sheet.

#### B. Shot-planning camera-station HDR

Use only when a specific shot's camera station is known and the near/middle/far environment around it needs clarification. Fix one exact ground point, camera height, lens, time, and environment state. Change only camera heading by 90° for each view: front 0°, right 90°, back 180°, left 270°. This is four directions from the same point, not four positions around a house/building. Use `hdr_layout_instruction.md`. If the available reference only shows a façade, label hidden directions as inferred rather than observed.

#### Spatial Layer Map (for Panel 1 — 正面 0°)
```
Foreground (closest to camera):
- Observed elements: [list directly visible foreground objects/textures]
- Depth function: [frame within frame? Blocking element? Scale reference?]
- Dominant material & light quality: [...]

Midground (main subject zone):
- Observed elements: [list the core location features]
- Focal anchor: [the ONE thing the eye is drawn to — a building, a light source, a landmark]
- Dominant material & light quality: [...]

Background (depth / vanishing point):
- Observed elements: [buildings, skyline, mountains, sky, horizon]
- Depth treatment: [atmospheric perspective? Sharp detail? Silhouette?]
- Dominant material & light quality: [...]
```

#### Directional Views (Panels 2–4; same camera station)
```
Panel 2 (右侧 90°) — camera remains at the same shot station and turns right:
[What's actually visible in this direction from the fixed point — nearby foreground, midground, distant background, occlusion and light sources. Do not move to reveal another building face.]

Panel 3 (背面 180°) — camera remains at the same shot station and turns around:
[What's actually behind this camera point — approach path, foreground/midground/background and occlusion, only as supported by the site plan or labeled inference]

Panel 4 (左侧 270°) — camera remains at the same shot station and turns left:
[What's actually visible in this direction from the fixed point; do not move around the building]
```

**Rule for spatial deduction:** If the user wants the reference's STYLE but a DIFFERENT location's CONTENT, replace the geography/architecture with the target location while preserving the spatial composition logic (foreground→midground→background depth structure, camera angle, focal length feel) from the reference. Apply the same style treatment consistently across all 4 directional panels.

---

### Step 5: Renderer-Neutral Output Prompt

The final prompt follows the layout chosen in Step 4. For a site plan, use `master_plan_layout_instruction.md`; for a named shot-planning camera station, use `hdr_layout_instruction.md`. Do not force the HDR layout onto early site design.

```
[Style preservation keywords from Step 2.6] +

[Layout instruction: selected layout; if camera-station HDR, specify one fixed station and 90° in-place rotations; if site design, specify one orthographic top-down master plan] +

TOP-LEFT — 正面 0° (main establishing view):
[Location type + narrative function] +
[Atmosphere injection: from Step 1 atmosphere + Step 2.6 atmospheric FX] +
[Spatial composition: from Step 4 spatial layer map — foreground → midground → background] +
[Architecture & materials: from Step 1 architecture + material palette, textured by Step 2.4 material rendering] +
[Lived-in details: from Step 1] +
[Scale reference: from Step 1]

TOP-RIGHT — 右侧 90° (same camera station, turn right):
[Step 4 Panel 2 — actual foreground/midground/background in that direction; no camera relocation]

BOTTOM-LEFT — 背面 180° (same camera station, turn around):
[Step 4 Panel 3 — actual reverse direction and depth, supported by site topology or labeled inference]

BOTTOM-RIGHT — 左侧 270° (same camera station, turn left):
[Step 4 Panel 4 — actual environment in that direction; no camera relocation]

[Style suffix with Step 2 keywords]
```

---

## Key Rules

1. **Observe, don't invent.** If a building's interior is not visible through windows, write "interior: not visible." Do not guess what's inside.
2. **Style analysis is mandatory.** A location prompt without style keywords will produce the renderer default aesthetic, which will NOT match the MJ reference. Always complete Step 2 fully.
3. **Separate geography from style.** The reference image's spatial layout is content. Its color, light, and texture treatment is style. When the user asks for "this style but a different location," replace the geography but keep the visual DNA.
4. **Respect user content override.** If the user says "apply this style to a suburban ring road at midnight," the scene geography and architecture come from the user's description. The rendering style comes from Step 2 analysis of the reference.
5. **Light source logic must transfer.** If the reference is lit by neon signs from below, the generated location must also derive its lighting logic from in-scene sources, not generic ambient fill. The language of light is the strongest style signal.
6. **Weather and atmosphere are style, not content.** Rain, fog, time of day, particulate — these are transferable style elements. A user asking "this style but my location" almost always means "keep the weather and atmosphere too."
7. **No artistic reinterpretation.** The purpose is reproduction, not improvement. If the MJ image has fog that's a bit too thick, describe the fog — don't "fix" it.
8. **No characters in output.** Scene concept images are environment-only. If the reference image contains human figures, explicitly exclude them in the prompt: "exclude all characters from the reference image, environment only." Use architectural elements (doorways, vehicles, streetlights) for scale reference instead of human figures.

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Style analysis skipped → output looks generic | Always complete Step 2 — the style keywords are what make the reproduction possible |
| User's target location described too vaguely | Ask for specifics: time of day, weather, architectural style, key landmarks — otherwise the model defaults |
| Light source logic not transferred | The reference's lighting language (neon underlight, god rays through windows, sodium streetlight pools) must be explicitly described, not summarized as "dramatic lighting" |
| Weather discarded as "content" | Rain, fog, time of day, and atmospheric conditions are style transfer elements unless user explicitly says otherwise |
| Material palette ignored | "Wet asphalt with mirror streaks" vs "dry dusty concrete" — this IS the style difference. Always describe surface material + light interaction in the output prompt |
| Spatial depth flattened | If the reference has strong 3-plane depth (foreground silhouette → midground subject → background vanishing point), the output must replicate this depth structure |

---

## Usage Notes

- **When to use this**: User uploads a reference image (MJ or other) and asks to extract/reproduce a location environment from it, or apply its visual style to a project location.
- **When to use `core-t2i.md` instead**: User describes a location from imagination/script — no reference image provided.
- **When to use `midjourney.md`**: User wants a single-shot atmospheric location image generated directly in Midjourney.
- **Layout selection**: early site topology → `master_plan_layout_instruction.md`; shot-planning camera station → `hdr_layout_instruction.md`; mood/façade exploration → a single establishing view via `midjourney.md` or the selected renderer adapter.
- **Scale is critical in locations**: Always include at least one scale reference element (doorway, vehicle, streetlight) in the output prompt. Environments without scale cues feel like miniature dioramas.
- **For interior locations**: Add ceiling height, room dimensions, and contained/spacious feel to Step 4's spatial layer map.


