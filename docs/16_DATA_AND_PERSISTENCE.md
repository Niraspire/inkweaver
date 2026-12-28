# 16 — Data & Persistence

## 1. Persistence phases

- **MVP:** local save/export/import; local journal storage.
- **Early online:** account/profile, cloud spell library, experiment records.
- **Later:** versioned community sharing, PvE progress, match history.

Do not add accounts/backend before local vertical slice is reliable.

## 2. Main aggregates

- `SpellDocument` — drawing, glyph instances, connectors, boundaries, annotations.
- `SemanticGraph` — canonical logic graph derived from document.
- `Experiment` — hypothesis, execution context, result, interpretation.
- `SpellRevision` — immutable revision snapshot.
- `OntologySnapshot` — catalog version references.
- `RunRecord` — IR hash, input state, seed, trace, output state.
- `TrialAttempt` — challenge ID, player solution, evaluation.
- `DuelMatch` — immutable ruleset/scenario references and replay log.

## 3. Versioning

Every schema and catalog is versioned separately:
- document schema version;
- ontology version;
- glyph catalog version;
- operator catalog version;
- ruleset version;
- compiler version;
- simulation version.

A saved spell must record compatible versions. Migration is explicit and reversible where feasible.

## 4. IDs and timestamps

Use stable IDs (UUID/ULID or equivalent) for player documents and content entities. Store timestamps in UTC; render local timezone in UI. Use monotonic execution tick for deterministic simulation ordering.

## 5. Import/export security

Treat imported spell documents and community content as untrusted data:
- schema validation;
- size limits;
- stroke count limits;
- no executable script fields;
- no dynamic imports/eval;
- safe rendering of text/labels;
- catalog compatibility check;
- optional sandbox simulation before sharing.

## 6. Suggested relational entities (future backend)

`users`, `spell_documents`, `spell_revisions`, `experiments`, `run_records`, `catalog_versions`, `community_shares`, `trial_attempts`, `duel_matches`. Keep simulation payloads as versioned JSON blobs where appropriate, with indexed metadata separated for query.

## 7. Source-of-truth policy

Canonical catalog data lives in version-controlled content files and is loaded by the application. Database stores player data and published content references. Do not allow an admin-editable database row to silently override a ruleset used in a ranked match.
