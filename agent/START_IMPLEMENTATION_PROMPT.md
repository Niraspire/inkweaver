# Start Implementation Prompt

Read `AGENTS.md` and the implementation pack. Do not implement the entire product in one pass. Begin with Phase 0 and Phase 1 from `docs/20_IMPLEMENTATION_ROADMAP.md` only.

First inspect the repository, identify its framework and existing conventions, then produce a short implementation plan and list of files to change. Preserve the document contracts. Implement the paper-based Open Desk workspace and freehand stroke document persistence; do not implement the rule engine, PvP, cloud backend, or AI companion yet.

Acceptance criteria:
- A user can create a spell document and draw freehand strokes with mouse/stylus.
- Pen, eraser, pan, zoom, undo, and redo work.
- Stroke coordinates persist in a versioned `SpellDocument`.
- The workspace uses aged parchment, deep blue-black ink, and an open-desk layout with contextual notebook area.
- UI state is not coupled to magic runtime/domain logic.
- Tests cover stroke serialization, undo/redo, and basic interaction state.

Do not use prebuilt glyph drag-and-drop as the primary authoring flow. The user must draw. Provide progress report, tests, and known limitations.
