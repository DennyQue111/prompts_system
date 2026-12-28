---
name: scene-spatial-design
description: 为影视场景建立可核对的三维空间结构参考图与 Sculta 生产 layout，校准拓扑、尺寸、家具位置和人物比例，并为机位图/故事板提供空间依据。Use before shot blocking when the 3D scene layout must match approved location concepts.
---

# Scene Spatial Design

## Purpose

Translate an approved location concept and the screenplay's spatial needs into a measurable scene structure, then build and visually verify a Sculta blockout. The goal is spatial agreement: room topology, fixed landmarks, furniture positions, clearances, and scale must be dependable enough for shot blocking. Hero-level geometry and final materials are out of scope.

The location concept remains the visual authority for appearance. The structural reference diagrams and Sculta model become the spatial authority for dimensions, topology, object positions, and camera blocking. Neither authority silently replaces the other.

This skill does not assume that an image model can infer dimensions from a perspective concept image. It creates an explicit spatial proposal, marks inferred data, and compares views systematically.

## When to use

Use this skill after the location concept is selected and before shot-level camera blocking, storyboards, or keyframes when any of these are true:

- The location concept shows multiple objects whose placement affects composition or action.
- The scene repeats across shots or needs consistent character movement and camera axes.
- A perspective concept has ambiguous depth, scale, entrances, or furniture layout.
- Current 3D blockout visibly disagrees with the concept's large-scale structure.

Skip a new structural package when an approved, dimensioned layout already matches the current concept and story requirements. Make only a versioned local adjustment when one shot introduces a clear change.

## Inputs

Inspect:

1. Approved location concept image(s) and design notes.
2. Screenplay and shot breakdown for entrances, exits, activities, interactions, and camera needs.
3. Approved character/entity production concepts for human scale and proxy silhouettes.
4. Existing room plan, prior Sculta scripts/GLBs, or layout notes. Preserve approved anchors; identify superseded or conflicting data explicitly.

Separate evidence into:

- **Observed/approved:** visible in an approved reference or explicitly stated by the user.
- **Inferred:** hidden dimensions, unseen walls, depths, or clearances proposed to make the scene work.
- **Shot-specific:** temporary props or positions required by a particular beat.

Do not present an inferred measurement as recovered fact. If two plausible interpretations would move a major landmark, entrance, or character route, make a concise proposal and ask the user to resolve that blocking choice before locking the layout.

## Structural reference package

Create a compact spatial package before detailed Sculta authoring. It can be a single labeled board or coordinated images; choose the arrangement that keeps each view readable. The views must share dimensions, axes, landmark IDs, and object names.

For this user's workflow, default to one well-organized, readable production design board combining the overall cutaway, orthographic top plan, relevant section/elevation and character-to-furniture scale comparison. The approved PKQ01 v005 board in `scenes/1_PKQ01/layout/structure_reference/v005/` is a format reference: consistent landmark IDs, a legend, a clearly visible use path, and a section revealing the interior capacity of an important enclosed area. Adapt panel sizes and layout to the scene; add separate detail images when one board cannot remain readable. Label inferred dimensions and reference heights; if measurements are unknown, mark them provisional rather than inventing precision. An AI-rendered board is a proposal: verify all panels for matching topology, correct wall contacts, clearance and dimensions before treating it as a modeling reference.

### Required views

1. **Whole-scene overview:** elevated isometric or axonometric view showing the complete room/site boundary, wall openings, major furniture, activity zones, fixed landmarks, and plausible movement paths. Keep enough wall/roof removed or transparent to reveal the layout. This view communicates how the space is assembled, not surface finish.
2. **Dimensioned top view:** true orthographic plan, not a perspective image. Show the room outline, doors and swing/opening direction, major furniture footprints, interaction/hiding zones, circulation clearances, grid or scale bar, north/axis marker, and labeled dimensions. Add a legend and stable IDs for objects that recur in shots.
3. **Elevation or section views:** at least one view along the dominant camera/action axis and one cross-section when height or occlusion affects staging. Show door, shelves, table, barriers, ceiling/ducts, and sightline/clearance heights. Use orthographic projection and shared dimensions.
4. **Scale reference:** include one or more simple human/character silhouettes at the agreed reference height next to major furniture. State the assumed height in metres and show a scale bar. Use production-concept proportions for the proxy silhouette; do not over-model a hero character.

When a single perspective location concept does not disclose a floor plan, propose a functional plan from the story's actions and clearly flag the inferred measurements. Do not distort the approved image to force a false top-down interpretation.

### Optional views

- A reverse elevated view for a complex room with important far-side anchors.
- A camera-axis strip showing representative sightlines and likely occluders.
- A simple object inventory/detail view where a prop's footprint or relationship is unclear.

Only add views that answer a spatial question. Avoid decorative boards and redundant angles.

## Sculta build and comparison

Use the current Sculta CLI and follow [`../prompt-execution/references/sculta-layout.md`](../prompt-execution/references/sculta-layout.md) for CLI verification, coordinate conversion, export, app integration, and version retention.

1. Convert the structural reference package into a named model inventory: room envelope, openings, fixed landmarks, furniture, route/hide zones, scale proxies, and camera anchors. Record dimensions and source status.
2. Author a versioned Sculta scene in metres with documented X/Y/Z axes. Name major parts so they can be checked against diagram IDs. Keep individual furniture/character/entity assets separable where stage transforms will be needed.
3. Export an isometric overview, true top view, and required elevations/sections alongside the GLB and source script. Use one consistent crop/scale or include axes and scale bars so proportions can be compared.
4. Compare the Sculta views against each structural reference view, not against a single attractive render. Check:
   - Room outline, door/window locations, and relative distances.
   - Furniture footprint, orientation, and relationship to fixed landmarks.
   - Character height against doors, tables, seats, barriers, and each other.
   - Clear walking, hiding, interaction, and camera sightline space.
   - Whether the key concept image's large visual anchors can be arranged in a compatible topology.
5. Revise and render again when any major anchor, scale, or route is wrong. A successful CLI export or visually pleasing isometric view alone does not pass the spatial review.
6. Save the diagram images, dimensions/assumptions note, `.sculta`, GLB, and comparison renders under the scene's `layout/` directory. Retain earlier approved versions.

## Acceptance gate

Do not proceed to shot blocking until:

- The user-approved/known facts and provisional assumptions are distinguishable.
- Major landmarks, entrances, object footprints, and actor-scale proportions are consistent across plan, overview, and sections.
- Sculta output has been compared to every required view and corrected where needed.
- Remaining differences are listed as known limitations, not hidden by a camera angle.
- The layout version and its coordinate convention are clear to the next stage.

If the location concept itself conflicts with a story requirement, do not silently pick one. Explain the conflict and propose a layout change for review.

## Handoff

After the gate passes, `prompt-execution` owns shot-level staging and invokes `sculta-layout` to place actors, props, and cameras. Export a separate camera blocking image for each requested shot. For subsequent storyboard or keyframe generation, assign references explicitly:

- Camera blocking image: framing, perspective, screen position, scale relationships, and visible/occluded areas only.
- Character/entity/prop production concepts: identity, silhouette, clothing, materials, and details.
- Location production concept: environmental appearance, palette, architecture language, and lighting.
- Structural reference package and approved Sculta layout: topology, dimensions, object placement, and continuity.

Do not ask an image model to reproduce the graybox appearance. If the camera blocking image and a concept image conflict spatially, resolve the layout or camera first; do not expect prompt wording to repair incompatible references.
