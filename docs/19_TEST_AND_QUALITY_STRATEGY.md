# 19 — Test & Quality Strategy

## 1. Test layers

- Unit tests: ontology, types, predicates, operators, canonicalization, cost functions.
- Schema tests: catalog and user documents.
- Property-based tests: graph invariants, determinism, valid/invalid structure generation.
- Golden tests: known spell fixtures and expected diagnostics/outcomes.
- Integration tests: drawing -> graph -> validator -> compiler -> runtime.
- Replay tests: same snapshot/seed/versions produce same output hash.
- UI tests: drawing, confirmation, notebook links, undo/redo, result sheet.
- Security tests: malicious imports, oversized documents, arbitrary code fields, unsafe strings.

## 2. Core invariants to test

1. No unconfirmed glyph compiles in canonical mode.
2. Incompatible ports never pass type validation.
3. A graph with missing required inputs cannot compile.
4. Rule conflicts are surfaced, not silently resolved.
5. Failed atomic operations do not partially mutate world state.
6. Same IR + state + seed + versions yields same result.
7. UI animation cannot alter simulation output.
8. AI proposal cannot change canonical catalog without approval pipeline.
9. Simple valid graph can outperform a needless complex graph where efficiency is the objective.
10. Every state delta has event/rule/operator provenance.

## 3. Golden fixtures

Maintain fixtures for:
- basic valid material operation;
- missing input;
- wrong port type;
- open boundary;
- unconfirmed glyph;
- resource shortage;
- conflicting rules;
- valid composite subgraph;
- bounded cycle;
- spatial mapping hypothesis without spatial capability;
- restoration hypothesis with missing template/capability.

## 4. Property-based testing

Generate graphs under controlled constraints and assert invariants. Fuzz connector endpoints, catalog versions, stroke data, and rule ASTs. Bound generation size to avoid denial-of-service.

## 5. Balance testing

Do not balance PvP using arbitrary score adjustments until a stable runtime outcome model exists. Keep scenario test sets with common strategy families and record objective success, cost, stability, and counterplay.

## 6. Test data and seeds

Every nontrivial simulation fixture has a stable seed and immutable initial state. Tests should report the version tuple when failing.
