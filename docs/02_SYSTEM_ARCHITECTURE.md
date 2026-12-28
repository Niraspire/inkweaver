# 02 — System Architecture

## 1. Architectural stance

Gunakan **modular monolith** terlebih dahulu. Satu aplikasi web dan satu deployable backend (bila diperlukan), tetapi setiap domain memiliki interface dan dependency rules yang jelas. Jangan memecah ke microservices sebelum bottleneck dan batas deployment terbukti.

## 2. Logical subsystems

1. **Atelier Workspace** — input stroke, tools, canvas, document editing.
2. **Glyph Intelligence** — stroke segmentation, candidate recognition, confirmation.
3. **Magic Ontology** — domain, types, entities, properties, relationships, world axioms.
4. **Semantic Graph Builder** — mapping glyph instances dan connectors menjadi graph.
5. **Rule Engine** — declarative pattern/rule evaluation.
6. **Constraint Solver & Validator** — type compatibility, preconditions, boundary, resource and invariant checks.
7. **Spell Compiler** — graph normalization, IR generation, execution plan.
8. **Magic Runtime** — execute trusted primitive operations against World State.
9. **Simulation & Observatory** — deterministic world simulation, event trace, replay, visualization.
10. **Research Archive** — hypotheses, experiment runs, spell versions, notes, discoveries.
11. **Learning Layer** — concept mapping, explanations, progression, challenges.
12. **Game Modes** — PvE objectives and PvP duel orchestration. It consumes runtime outputs; it does not implement magic effects.
13. **AI Research Companion** — optional assistant that queries ontology/rules and proposes drafts, never authoritative.

## 3. Data flow

```text
Pointer/Stylus Input
  -> Stroke Document
  -> Stroke Segmentation
  -> Glyph Candidate Recognition
  -> User Confirmation
  -> Semantic Graph Builder
  -> Type & Rule Validation
  -> Constraint Solver
  -> Spell Compiler
  -> Intermediate Representation (IR)
  -> Magic Runtime + World State
  -> Event Trace / State Diff
  -> Observatory / Result Sheet
  -> Research Archive
```

## 4. Authoritative sources

- Glyph Catalog defines identity and declared semantics of glyphs.
- Ontology defines types, properties, domains, and relations.
- Operator Catalog defines typed primitive operations and trusted evaluator references.
- Rule Registry defines preconditions, effects, constraints, and costs.
- World State defines the current simulation facts.
- Runtime defines how approved primitive operation handlers execute.

UI labels, AI messages, tutorial text, and PvP presentation are not authoritative.

## 5. Dependency direction

- `domain/ontology` must not import UI.
- `domain/rules` must not import React, canvas, database, or game mode.
- `compiler` consumes canonical graph + rule snapshot.
- `runtime` consumes compiled IR + world state + deterministic config.
- `ui` calls application use-cases through interfaces.
- `game-modes` consumes runtime outcomes and scenario rules; it cannot bypass runtime.
- `ai-adapter` can propose data objects but must pass through validation.

## 6. Suggested code organization

```text
src/
  app/                         # routes and composition only
  modules/
    atelier/                   # canvas, tools, drawing state
    glyph-intelligence/        # stroke recognition adapters
    ontology/                  # types, domains, entities, properties
    semantic-graph/            # graph model, builders, normalizers
    rules/                     # rule schema, registry, evaluator
    validation/                # diagnostics, constraints, solvers
    compiler/                  # parser, IR, execution plan
    runtime/                   # operators, world state, simulation
    observatory/               # trace and result presentation
    research/                  # hypothesis, experiment, archive
    learning/                  # curriculum, mirror, mastery
    game-modes/                # trials and duels
    ai-companion/              # optional provider adapter
    persistence/               # repositories and migrations
  shared/
    contracts/
    events/
    errors/
    utils/
  content/
    ontology/
    glyphs/
    operations/
    rules/
    challenges/
```

Folder structure can evolve, but module ownership must remain explicit.

## 7. Execution pipeline contracts

Every stage returns typed result objects. Do not throw generic errors for expected invalid user constructions.

- Recognition: `RecognizedGlyph | AmbiguousGlyph | UnrecognizedStroke`.
- Graph build: `SemanticGraph + mapping diagnostics`.
- Validation: `ValidSpell | InvalidSpell + diagnostics[]`.
- Compilation: `CompiledSpellIR | CompileDiagnostics[]`.
- Runtime: `RunResult { finalState, events, metrics, provenance }`.

## 8. Extensibility

New domains and operators should be data/config additions where possible. A new primitive requiring new runtime behavior needs a trusted handler and tests. New spells should not require source-code changes when their behavior can be composed from existing primitives.

## 9. Performance strategy

Start with in-memory execution and local persistence. Use Web Workers for expensive recognition/validation/simulation only after profiling or to keep pointer interactions smooth. Do not introduce distributed queues or separate services for MVP.
