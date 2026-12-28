# 20 — Implementation Roadmap

## Guideline

Build thin vertical slices that prove the rule-driven system. Do not build every subsystem in isolation for months. The first useful product is one complete loop from drawing to explained simulation.

## Phase 0 — Repository and contracts

- Create app shell and test setup.
- Add specs/catalog/schema files.
- Establish strict module boundaries and ADR workflow.
- Add schema validation and catalog loading.

Exit: catalogs load and schema checks pass.

## Phase 1 — Paper workspace

- Aged parchment design tokens.
- Open Desk layout.
- Pointer/stylus stroke capture.
- Pen, eraser, pan, zoom, undo/redo.
- Save/load local SpellDocument.

Exit: user can draw and persist freehand strokes.

## Phase 2 — Glyph recognition v0

- Glyph reference page.
- Group strokes into candidate symbol.
- Manual confirmation fallback.
- Simple geometric candidate matching.
- Glyph instance metadata.

Exit: at least one glyph can be drawn, identified/confirmed, and mapped to catalog ID.

## Phase 3 — Semantic graph v0

- Ports and connector drawing.
- Build canonical graph.
- Graph inspector.
- Type signatures.

Exit: graph tests pass for valid/invalid examples.

## Phase 4 — Rule engine and validator v0

- Declarative predicate AST.
- Operator registry.
- Rule matching.
- Diagnostics with source mapping.
- Constraint validation.

Exit: valid/invalid examples produce expected diagnostics without spell-specific code.

## Phase 5 — Compiler, IR, runtime v0

- Graph normalization.
- Compile verified graph to IR.
- One or two generic trusted operations.
- Deterministic world-state transformation.
- Event trace and replay.

Exit: one complete spell runs deterministically and displays its result.

## Phase 6 — Research journal and learning mirror

- Experiment hypothesis and notes.
- Result sheet.
- Replay and compare runs.
- Mirror of Logic.
- Notebook pages linked to diagnostics.

Exit: user can understand and explain a result.

## Phase 7 — More domains and emergent compositions

- Add material, force/energy, then spatial operations.
- Add subgraphs and modifiers.
- Add test fixtures for new combinations.
- Introduce teleportation/restoration as hypotheses over the available domain rules, not magic-specific hardcoded handlers.

Exit: multiple distinct spells emerge from reusable primitives.

## Phase 8 — PvE Trials

- Trial schema and scenario world states.
- Hint ladder.
- Evaluation rubrics.
- Progression unlocks.

Exit: a short curriculum teaches types, data flow, composition, and debugging.

## Phase 9 — PvP Logic Duel

- Turn-based mirrored scenario.
- Ward/Construct Integrity interaction.
- Immutable ruleset snapshots.
- Deterministic replays and fairness tests.

Exit: match result is explainable and reproducible.

## Phase 10 — Community and AI companion

- Recipe sharing and import safety.
- AI explanation/proposal layer.
- Research collaboration.

Exit: AI output always passes normal validation; community recipes are version-compatible.

## MVP boundary

MVP stops after Phase 6 with a small number of tested operations and domains. It should not wait for PvP, cloud accounts, advanced recognition, or full simulation.
