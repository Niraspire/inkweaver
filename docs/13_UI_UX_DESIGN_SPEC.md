# 13 — UI/UX Design Specification

## 1. Visual direction

**Selected direction:** aged parchment + open desk + hybrid feedback + hybrid drawing.

Aplikasi terasa seperti meja atelier dan jurnal penelitian. Kertas bertekstur halus, tinta hitam kebiruan, diagram teknis, margin notes, serta typography editorial. Hindari neon HUD, panel sci-fi transparan, dan terlalu banyak floating overlays.

## 2. Design tokens (starter)

| Token | Value | Usage |
|---|---|---|
| `paper.base` | `#F3EBDD` | Main paper |
| `ink.primary` | `#182633` | Main writing/drawing |
| `ink.secondary` | `#657D8C` | Secondary notation |
| `ink.muted` | `#77736B` | Less important notes |
| `paper.line` | `#D8D1C5` | Rules/grid |
| `annotation.warm` | `#A28B68` | Editorial annotations |
| `status.success` | semantic green with restrained use | Validated result |
| `status.warning` | semantic amber | Needs attention |
| `status.error` | restrained red | Blocking diagnostic |

Color must be tested for contrast. Do not encode status by color alone; add icon/label/pattern.

## 3. Main workspace: Open Desk

Desktop layout:
- **Left tool rail:** pen, eraser, compass, ruler, selection, pan, zoom, layers.
- **Center paper canvas:** largest region; freehand construction.
- **Right research notebook:** contextual library page, properties, rules, notes.
- **Bottom observation ledger:** collapsed by default; contains Validate, Compile, Run, diagnostics, trace, result.
- **Top document header:** title, revision, save status, undo/redo, share/export when available.

Notebook is part of the workspace, not a game-style modal. It can be resized or collapsed when canvas needs room.

## 4. Notebook IA

Notebook sections:
- Glyph Index;
- Material & Domain Studies;
- Signs / Operations / Relations;
- World Laws;
- Examples;
- Personal Notes;
- Bookmarks;
- Discovered Pages.

Each page structure: theory, illustration, properties, rules, examples (valid/invalid), experiment prompt, related pages.

## 5. Main navigation

1. Atelier
2. Library
3. Research
4. Trials
5. Dueling Grounds
6. Archive/Profile (secondary)

Navigation should look like a book index or labeled tabs, not a fantasy RPG HUD.

## 6. Feedback states

1. **Recognition:** subtle candidate outline and margin note.
2. **Validation:** diagnostic annotations anchored to the relevant glyph/edge.
3. **Activation:** ink travels through the graph; ring/boundary activates.
4. **Result:** simulation changes world scene; a result sheet is added to the notebook.

Ordinary experiments use subtle effects. Major discoveries and important trials may use cinematic effects. Reduced-motion mode must remain available.

## 7. Result sheet

Show:
- outcome (success/partial/failure);
- goal satisfaction;
- world-state changes;
- resource cost;
- stability/precision if measured;
- operation trace;
- key diagnostics;
- replay and save-to-journal actions.

Avoid unexplained 0–100 scores. Each metric must explain its scale and formula or be labeled qualitative.

## 8. Mirror of Logic

A collapsible learning panel shows synchronized views:
- visual construction;
- semantic graph/data flow;
- programming concept explanation or pseudo-code.

It must clearly label pseudo-code as an educational analogy, not executable application source.

## 9. Responsive behavior

Desktop is the primary authoring target. Tablet can use collapsible notebook and tool palettes. Mobile prioritizes notebook, archive, and viewing/replay; full precision authoring may be simplified. Do not shrink desktop three-column layout until unusable.

## 10. Accessibility

- keyboard shortcuts for core tools;
- high-contrast ink mode;
- reduced motion;
- scalable text;
- non-color status indicators;
- mouse-only and stylus support;
- undo always accessible;
- drawing help and recognition correction path.

## 11. Motion and feedback principles

Animation should explain causality, not distract. Show execution order and data flow. Keep ink flow aligned with semantic graph steps. A failed validation should not trigger a dramatic explosion; it should annotate the notebook/canvas with useful information.
