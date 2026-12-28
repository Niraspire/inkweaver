# 08 — Rule Engine Specification

## 1. Design goal

Menghasilkan banyak perilaku baru dari sedikit primitive operations dan declarative rules. Jangan membuat satu kondisi `if element === X && modifier === Y` untuk setiap kombinasi spell.

## 2. Separation of concerns

- **Operator catalog:** signature tipe input/output dan trusted runtime handler.
- **Rule registry:** kondisi kapan operator/relasi berlaku, invariant, effects, dan cost.
- **Ontology:** vocabulary dan types.
- **Semantic graph:** konstruksi aktual pemain.
- **Runtime:** menjalankan IR yang sudah lolos validasi.

Operator handlers tetap membutuhkan implementasi kode yang tepercaya. Namun, komposisi spell dan sebagian besar variasi perilaku didefinisikan lewat data rules, bukan kode khusus per mantra.

## 3. Declarative rule structure

Minimal fields:
- `id`, `version`, `status`, `domain`;
- `description`, `provenance`;
- `when`: pattern matching terhadap node/graph/world facts;
- `requires`: predicate AST;
- `effects`: effect AST;
- `cost`: formula/config reference;
- `invariants`: postconditions;
- `diagnostics`: code/message/article reference;
- `tests`: fixture IDs.

Lihat `schemas/magic-rule.schema.json` dan `catalog/rule-registry.json`.

## 4. Predicate AST

MVP operators:
- `all`, `any`, `not`;
- `equals`, `not_equals`;
- `greater_than`, `less_than`, `in_range`;
- `exists`, `has_capability`;
- `type_compatible`;
- `resource_available`;
- `within_boundary`;
- `destination_is_clear`;
- `property_matches`.

Expression harus berbentuk data terstruktur, bukan string kode yang dievaluasi melalui `eval`.

## 5. Effect AST

MVP effect actions:
- `emit_event`;
- `set_property`;
- `add_relation`;
- `remove_relation`;
- `consume_resource`;
- `create_simulation_entity` hanya jika rule mengizinkan dan cost dipenuhi;
- `apply_transform` melalui trusted transform registry;
- `capture_snapshot`;
- `produce_output`.

Setiap effect memiliki target yang dapat di-resolve dan divalidasi sebelum commit.

## 6. Evaluation model

Proposed deterministic pipeline:
1. Load immutable ontology/rule snapshot.
2. Normalize semantic graph.
3. Match operator signatures.
4. Resolve graph references and input bindings.
5. Evaluate rule preconditions.
6. Build dependency/order plan.
7. Ask constraint solver to prove required invariants.
8. Calculate cost and resource availability.
9. Compile successful plan to IR.
10. Runtime executes trusted handlers and declared effects.

## 7. Rule ordering and conflicts

Jangan mengandalkan urutan file JSON. Setiap rule memiliki priority/phase dan matching scope. Jika dua rule memberi efek yang konflik, solver harus menghasilkan `RULE_CONFLICT` kecuali conflict resolution policy eksplisit mendefinisikan precedence. Hindari silent last-write-wins.

## 8. No arbitrary code

Rules, glyph definitions, dan player-created spells adalah data. Tidak boleh menyisipkan JavaScript/Python, SQL, atau script bebas yang dieksekusi. Trusted operator handlers harus direview dan diuji.

## 9. New spell vs new law

- **New spell:** player composition dari operators/rules yang tersedia; dapat disimpan dan dibagikan tanpa code change.
- **New hypothesis:** player proposal bahwa relasi/operasi baru mungkin berlaku; disimpan sebagai eksperimen sandbox.
- **New world law/operator:** perubahan ruleset resmi yang dibuat oleh author/dev, melalui schema validation, tests, balance review, dan version bump.

AI boleh membantu menghasilkan draft rules, tetapi tidak boleh mempromosikan hypothesis menjadi canonical rule otomatis.

## 10. Emergent outcomes

Engine tidak memiliki daftar semua spell. Ia menghitung akibat graph composition terhadap world state. Dua composition yang berbeda dapat menghasilkan output yang sama; kombinasi lain bisa gagal karena missing capability, incompatible types, atau conflicting constraints.
