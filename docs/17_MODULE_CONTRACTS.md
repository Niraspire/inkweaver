# 17 — Module Contracts

Contracts berikut adalah interface konseptual. Agent boleh mengubah syntax sesuai stack, tetapi tidak boleh mengubah semantik tanpa ADR.

## 1. Atelier -> Glyph Intelligence

Input: stroke groups, canvas transform, candidate catalog version.  
Output: candidate glyph IDs, confidence, geometry metrics, ambiguity diagnostics.

## 2. Glyph Intelligence -> Semantic Graph Builder

Input: confirmed glyph instances, connector strokes/relations, boundary interpretations.  
Output: semantic nodes/edges + source mapping + graph diagnostics.

## 3. Ontology -> Rule Engine / Validator

Expose immutable typed definitions, properties, relation definitions, and version snapshot.

## 4. Rule Engine -> Validator

Input: canonical graph + world facts + ruleset snapshot.  
Output: matched rules, precondition results, effect plans, rule provenance, diagnostics.

## 5. Validator -> Compiler

Only `valid` graph may compile in canonical mode. `experimental` mode may compile only against explicitly enabled experimental rules and must be watermarked.

## 6. Compiler -> Runtime

Input: verified IR and execution config. Runtime must not need to inspect canvas, React state, or notebook UI.

## 7. Runtime -> Observatory

Output: immutable RunResult with event trace, state diff, metrics, provenance, replay references.

## 8. Runtime -> Game Modes

Game mode can read outcome facts and apply scenario-specific arena rules. It cannot directly alter magic operation results.

## 9. Research -> Catalog publishing

Player discoveries create recipes/hypotheses. Only authoring pipeline can promote a proposed new world law into canonical catalog after tests and versioning.

## 10. AI adapter -> Application

AI returns structured proposals, questions, and explanations. All structured proposals pass schema validation, permission checks, and normal domain validators. AI has no direct database write to canonical catalogs.

## 11. Error model

Expected domain failures return typed diagnostics. Unexpected infrastructure faults use exceptions and are logged. Never display raw stack traces to players.
