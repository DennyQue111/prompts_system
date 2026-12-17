# Narrative-Driven Early Concept Design

Use this workflow when a screenplay and world have a working draft but character or location designs are not yet approved. Early design explains why a design looks and works as it does. It is distinct from a production concept image used only to condition keyframe or video generation.

## Workflow

1. **Extract story requirements:** list required actions, state changes, recognition cues, relationships, and spatial needs; link each to screenplay evidence and separate facts from proposals.
2. **Analyze user-selected references:** record visible shape, proportion, material, palette, mood, and spatial evidence. Treat only explicitly endorsed details as keep-candidates; explain conflicts with the story instead of silently inheriting them.
3. **Audit design elements:** mark each keep, adjust, remove, or undecided; explain story function, environmental fit, screen readability, and continuity impact. Justify new features; avoid decoration without narrative use.
4. **Propose a direction:** give one integrated proposal, with up to two alternatives only when they create materially different story effects. Explain silhouette, proportion, shape language, materials, color, story details, state changes, and rationale. For characters, check identity readability, performance poses, and action feasibility. For locations, check topology, entrances, concealment/action routes, motivated light, and environmental consequences.
5. **Compose the board for the design question:** choose a single image or a set of views based on what must be understood. Do not force a standard layout. A character may need a hero view, silhouette comparison, turnaround, expressions, costume/component details, or story poses; a crowd may need a cohesive ensemble with readable individual silhouettes, palette, and group interactions; a location may need a plan, section, perspective, key sightlines, routes, lighting, or material studies. Include only views that clarify the story function, spatial logic, continuity, or design decisions. Keep callouts short, legible, and tied to story function. If generated labels may be garbled, create clean art and add accurate editable labels afterward.
6. **Review before locking:** confirm endorsed details remain, story actions work, unsupported details did not leak from references, and views are consistent. Record decisions and open questions. Unapproved designs are not production anchors.
7. **Hand off to production concepts:** after review, derive clean, minimally annotated character/location concepts for keyframe and video conditioning. Keep rationale and exploration boards in design development.

## Board-format principles

- The design question determines the layout; no one template applies to every character, crowd, prop, or location.
- Keep a board coherent: repeated views of one design must agree in identity, topology, proportions, materials, and lighting unless a change is explicitly the subject.
- For ensemble designs, distinguish principal characters from background groups and track only the level of individual detail the story and shot plan require. Use group cohesion and individual readability together.
- For locations, select spatial views that resolve the current question. A top-down plan, section, perspective, or shot-specific orientation sheet is optional, not mandatory; use a multi-direction camera-point reference only when blocking or shot planning needs it.
- Establish the visual style from approved references and project direction, then adapt rendering, annotation density, and presentation to the subject. Avoid imposing one universal art style or board template.

## Reference decision table

| Element | Source/path | User preference | Story need | Decision | Rationale/open question |
|---|---|---|---|---|---|

Every major decision must trace to a story need or a user-selected reference; label other choices as proposals.

## Suggested project structure

```text
design_development/
├── design_brief_v001.md
├── character/{NAME}/{analysis_v001.md,prompts/,images/}
├── location/{NAME}/{analysis_v001.md,prompts/,images/}
└── review_log.md
```

Keep user source references in place and link to them from the analysis. After approval, file final production concepts under the project-structure `concept/` folders. Keep prompts and exploratory versions in `design_development/`.
