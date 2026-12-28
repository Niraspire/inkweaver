# AGENTS.md — Arcane Systems Engine

Before making changes, read `README.md`, `docs/00_PRODUCT_VISION.md`, `docs/02_SYSTEM_ARCHITECTURE.md`, and all relevant domain specs. The authoritative design for magic is in `docs/03_MAGIC_WORLD_MODEL.md` through `docs/11_RUNTIME_AND_SIMULATION.md`, plus versioned files in `catalog/`.

Rules:
- Magic ontology/rules/runtime are the source of truth; UI and AI are clients.
- Spell behavior must emerge from composition of typed primitives and declarative rules. Avoid spell-name-specific branches.
- Canvas strokes are not canonical semantics; confirmed SemanticGraph is the compiler input.
- No arbitrary executable code in user spells or catalog JSON.
- Runtime must be deterministic for fixed inputs, seed, and version tuple.
- Every state change must be explainable by event and rule/operator provenance.
- Use modular monolith boundaries; do not add microservices without evidence.
- Do not copy specific copyrighted sigil artwork; create original glyph shapes and names.
- If a world-law decision is missing, propose an ADR rather than inventing a rule.
- Add tests for valid, invalid, edge, and regression behavior.

See `agent/ORCHESTRATOR_PROMPT.md` for the detailed working protocol and `docs/20_IMPLEMENTATION_ROADMAP.md` for phase order.
