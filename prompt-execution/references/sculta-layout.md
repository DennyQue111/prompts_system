# Sculta Scene Layout Workflow

Use this workflow whenever a production scene needs a spatial blockout for staging, camera planning, or continuity. Sculta is the default layout modeler for this workflow. Do not wait for the user to ask for Sculta by name.

When the scene's structure, proportions, or furniture positions are not already dimensioned and approved, run [`../../scene-spatial-design/SKILL.md`](../../scene-spatial-design/SKILL.md) first. The structural reference package is the comparison target for Sculta; do not begin detailed layout from a mood/concept image alone and silently invent its plan. Once the Sculta layout passes that comparison, use it for shot blocking. A shot blocking render is a spatial camera reference only and must be paired with approved appearance concepts for storyboard/keyframe generation.

## What Sculta does

Sculta is an independent local modeling tool. Its native CLI evaluates Sculta-Pipe scripts and exports GLB geometry, a renderer preview, and a technical SVG blueprint. It does not inspect reference images or infer a room automatically. The agent interprets the approved concepts and story needs, writes the spatial model script, runs Sculta, reviews the outputs, and revises the script when needed.

Use the current local binary when it is available:

```powershell
D:\files\code\sculta\target\release\sculta.exe
```

Before each layout task, check that binary and its version. If it is missing, read the independent Sculta repository's `AGENTS.md` and CLI docs; build or use another locally installed official Sculta CLI. Do not invent an AI Image Video backend endpoint or assume the app has a Sculta MCP connection. If no runnable CLI is available, report the exact blocker and preserve the source script.

## Inputs and design decisions

1. Read the scene's screenplay and shot plan. Extract the room/site footprint, entrances and exits, fixed landmarks, required activities, character positions and routes, camera needs, and continuity-critical relationships.
2. Read the approved location concept and the relevant character/entity concepts. Use the location concept for architecture, materials, broad palette, lighting cues, and spatial anchors. Use character/entity concepts to set proxy scale, silhouettes, and blocking positions. Concepts guide the model; they are not sent to Sculta as image input.
3. Separate established facts from layout proposals. Preserve approved anchors and label any inferred dimensions or unseen structure as provisional in the layout note.
4. Choose a viewable staging layout: use a floor with walls/roof selectively removed or lowered when needed so the room's depth and focal areas remain legible. Keep exits, paths, hiding places, work areas, and interaction zones readable. Do not model decorative details that do not improve blocking, camera planning, or continuity.

## Target modeling detail

Use a readable production blockout, comparable to PKQ01 Sculta Layout v002: accurate room-scale proportions, an open/cutaway shell, clear fixed anchors, distinct activity zones, recognizable furniture/props, and a small set of material/color cues. Include enough detail to answer where a character can stand, hide, move, interact, and be framed. Do not pursue final-render surface detail, tiny hardware, or complex character modeling. Use simple proxy geometry for people and entities; retain their approved concept images as visual references beside the layout.

## Build and review loop

1. Write a versioned `.sculta` file using named parts and explicit units. Keep X/Y/Z orientation and dimensions documented. Use Sculta's primitives, transforms, materials, patterns, and boolean operators; prefer a few meaningful named assemblies over one anonymous merged mesh.
2. Export at least a GLB, an isometric PNG preview, and a top/orthographic SVG blueprint. Example:

   ```powershell
   & 'D:\files\code\sculta\target\release\sculta.exe' eval --strict --critique --scene `
     --out 'layout.glb' --render 'layout_preview.png' --draw 'layout_blueprint.svg' `
     --view iso --size 1024 'layout.sculta'
   ```

3. Inspect the CLI result and open the preview and blueprint. Strict manifold success only confirms mesh validity; it does not prove that layout proportions, access paths, clearances, or design intent are right. Review critique warnings and distinguish intentional assembly contacts from actual blocking errors. Revise and re-export if the approved room anchors or action paths are obscured or contradictory.
4. Save the script, GLB, PNG, SVG, and a short layout note together under the scene's `layout/` directory. Keep prior versions; do not overwrite an approved layout. Record binary version, units, provisional assumptions, review findings, and known limitations.

Sculta authors geometry Z-up; GLB export converts `(x, y, z)` to glTF Y-up `(x, z, -y)`. AI Image Video Director Stage stores DCC Z-up vectors and maps them internally as `(x, z, y)`. For separately exported components placed back into a Sculta-authored room, use Director Stage object positions `[x, -y, z]` from the Sculta source coordinates, and set the camera side accordingly. Confirm the environment and component previews agree before saving.

## Add it to Free Canvas Director Stage

1. Copy the GLB into the active user's Free Canvas model asset directory and confirm the app can serve it through its authenticated static project path.
2. In the existing scene layout project, add a Director Stage model object referencing that GLB. Keep the prior stage/layout available as a separate comparison node or version; do not silently overlay the new model on the old proxies.
3. Add the approved location concept image and only the character/entity concepts relevant to the planned blocking as image reference nodes next to the Director Stage. Label each reference with its role. They remain visual references and are not part of the Sculta mesh.
4. Save the Free Canvas project, reopen or reload it, and confirm that the GLB and all reference images load. If the app is not running, update the saved project only when its user-owned project path is known and make a backup first; state that live rendering could not be verified.

Current Director Stage imports the complete GLB as one transformable model object. Named meshes inside the GLB do not become separately selectable Director Stage objects. If independent stage transforms are required, export separate GLBs for those assets or use stage primitives for the independently blocked pieces.

## Scene handoff

Before storyboards or shot-level camera views, use the approved layout to locate characters, entities, paths, landmarks, and camera stations. The layout is a spatial source of truth for staging; the location concept remains the visual authority for appearance. If a shot needs a view not established by the layout, derive a local view from its camera position and orientation instead of treating the whole layout preview as that shot's background.
