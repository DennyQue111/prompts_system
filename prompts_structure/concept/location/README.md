# Location (Environment / Setting)

## What This Is
Records prompt structures for **story locations and environments**. Choose the layout by production stage and question being answered; a four-direction HDR is not the default layout for every location concept.

### Choose the layout

| Layout | Use | What it establishes |
|---|---|---|
| Site / compound master plan | Early world and location design, before shot planning | One orthographic top-down plan showing the plot boundary, building footprints, paths, terrain, and functional zones in a shared coordinate system. It is the authority for site topology, not façade appearance. |
| Building floor plan / cutaway | Early architectural design | Separate floor plans for room adjacency and circulation; a separate axonometric cutaway when vertical relations or interior character need to be shown. Do not combine these with a site map into a crowded multi-panel image. |
| Single establishing view | Mood, material, or façade exploration | One view from one stated camera position. Useful for appearance, not a complete layout. |
| Camera-station HDR 4-view | Shot planning, after the location topology and shot station are known | Four views from one exact camera position and height; rotate in place toward front/right/back/left. Only camera heading changes. This clarifies the near, middle, and far environment around that shot station. It is not a property tour or a site plan. |

For a camera-station HDR, all four views must share the same ground point, camera height, lens, time, and environment state. If the images show different sides of a building because the camera moved around it, reject the sheet for this purpose.

## Files

| File | Purpose |
|---|---|
| `core-t2i.md` | Renderer-neutral location concept content from text |
| `core-i2i.md` | Renderer-neutral location extraction and spatial deduction from references |
| `hdr_layout_instruction.md` | HDR four-view layout specification |
| `master_plan_layout_instruction.md` | Early site / compound master-plan layout |
| `midjourney.md` | Midjourney-only establishing still workflow |
| `general_layout_instruction.md` | Archived | Old 6-panel design sheet layout — superseded by `hdr_layout_instruction.md` |

## Usage
- Select `core-t2i.md` or `core-i2i.md`, then select one global renderer Adapter.
- If no image model is specified → use `../../adapters/gpt-image.md`; explicit Gemini or Jimeng replaces only the Adapter.
- If the user specifically requests Midjourney → use `midjourney.md`
- For early site topology, use `master_plan_layout_instruction.md`.
- For shot-stage camera-station HDR, use `hdr_layout_instruction.md` in this directory.
- For GPT anti-noise methodology, also read `../../meta/gpt-image-hygiene.md`.
