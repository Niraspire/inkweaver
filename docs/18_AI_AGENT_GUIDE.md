# 18 — AI Coding Agent Guide

## 1. Role

AI agents are implementation collaborators. They do not get to redefine product laws implicitly. `docs/` and versioned `catalog/` files are the source of truth.

## 2. Mandatory startup procedure

Before coding:
1. Read `README.md` and relevant documents.
2. Inspect the current repository and identify existing stack/conventions.
3. Summarize the requested task, impacted modules, interfaces, and tests.
4. Check for conflicting or missing specs. Do not invent magic rules to fill a gap; propose a decision/ADR.
5. Implement the smallest vertical slice.

## 3. Agent roles (logical, not necessarily separate processes)

- **Orchestrator/System Architect:** scope, dependency boundaries, ADRs, acceptance criteria.
- **Domain/Ontology Engineer:** types, domain definitions, operators, rule schemas.
- **Canvas/Glyph Engineer:** strokes, drawing tools, recognition pipeline.
- **Compiler/Runtime Engineer:** graph normalization, IR, execution, deterministic simulation.
- **UI/UX Engineer:** paper design system, notebook, observatory, accessibility.
- **QA/Reviewer:** tests, invariants, regression, security review.

One primary agent may orchestrate specialist tasks. Avoid concurrent edits to the same core files without an agreed contract.

## 4. Coding rules

- Keep domain logic framework-independent.
- Use TypeScript strict mode if TypeScript is selected.
- Validate runtime data at trust boundaries.
- Use schema-first definitions for content catalogs.
- No `eval`, `Function`, dynamic code injection, or arbitrary script in user spell data.
- Avoid spell-specific conditional branches in runtime.
- Prefer declarative rule composition and trusted generic operator handlers.
- Every new operator needs signature, rule definition, provenance, and tests.
- Every new glyph needs visual recognition examples and semantic binding.
- Every diagnostic needs stable code and a user-facing explanation.
- Deterministic execution must not depend on object iteration order, wall-clock time, or uncontrolled random values.
- Keep UI rendering separate from semantic truth.

## 5. Task output format

For every substantial task, agent reports:
- files changed;
- architecture decisions;
- behavior added;
- tests run and results;
- limitations/known risks;
- docs/catalog updates required.

## 6. Definition of done

A feature is done only when:
- acceptance criteria pass;
- tests cover normal, invalid, and edge cases;
- errors are explainable;
- docs/contracts are updated;
- no unrelated refactor was included;
- no placeholder claims of working behavior remain.

## 7. When spec is ambiguous

Do not fabricate a rule. Implement only unambiguous scaffolding or produce a short decision proposal with options and consequences. If the ambiguity materially affects the world model, create an ADR draft.

## 8. Avoid overengineering

Do not create microservices, plugin marketplaces, complex event brokers, generalized workflow engines, or AI agents inside the product unless a validated requirement exists. Complexity belongs in the magic model, not accidental infrastructure.
