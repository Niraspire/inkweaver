# 09 — Constraints & Validation

## 1. Validator outputs

Validator mengembalikan:
- `status`: valid / invalid / needs_confirmation / experimental;
- `diagnostics[]`;
- `proofs[]` untuk constraint yang berhasil;
- `unsatisfiedConstraints[]`;
- `resourceEstimate`;
- `graphRevision` dan `rulesetVersion`.

## 2. Diagnostic format

Setiap diagnostic minimal berisi:
- stable `code`;
- `severity` (info, warning, error);
- short title;
- player-facing explanation;
- optional technical explanation;
- affected node/edge/glyph IDs;
- suggested next action;
- related notebook article.

Contoh codes:
- `GLYPH_UNCONFIRMED`
- `PORT_TYPE_MISMATCH`
- `MISSING_REQUIRED_INPUT`
- `UNRESOLVED_TARGET`
- `MISSING_CAPABILITY`
- `BOUNDARY_OPEN`
- `BOUNDARY_SCOPE_AMBIGUOUS`
- `RESOURCE_INSUFFICIENT`
- `RULE_PRECONDITION_FAILED`
- `RULE_CONFLICT`
- `UNBOUNDED_CYCLE`
- `DESTINATION_OCCUPIED`
- `STATE_PRESERVATION_UNDEFINED`

## 3. Validation layers

1. Drawing/recognition completeness.
2. Glyph identity and catalog version.
3. Port and type validation.
4. Graph topology validation.
5. Boundary and activation validation.
6. Ontology capability validation.
7. Rule preconditions and invariants.
8. Resource/cost validation.
9. Runtime safety and determinism policy.

## 4. Constraint solving

Mulai dari deterministic graph constraints dan predicate evaluation. Jangan langsung memilih SMT/SAT solver berat tanpa kebutuhan nyata.

A scalable path:
- MVP: typed graph checks + explicit predicate AST + deterministic topological ordering.
- Later: rule dependency analysis and bounded search.
- Advanced: SAT/SMT or planning solver hanya untuk puzzle/authoring cases yang terbukti memerlukannya.

## 5. Explainable failures

Jangan hanya bilang “spell invalid”. Contoh pesan:

> Operasi `Apply Transformation` membutuhkan `SpatialMapping`, tetapi input yang terhubung menghasilkan `MaterialRef`. Buka halaman *Spatial Relations* atau hubungkan output yang bertipe sesuai.

Atau:

> Tujuan belum dapat dipenuhi: ruleset ini belum menyediakan capability untuk memetakan satu lokasi ke lokasi lain. Kamu dapat menyimpan konstruksi sebagai hypothesis, tetapi belum bisa menjalankannya sebagai spell canonical.

## 6. Precision vs semantic validity

Precision adalah kualitas gambar, bukan bukti hukum sihir. Validasi semantik tetap berdasarkan graph. Konstruksi dengan gambar kurang rapi bisa valid jika glyph dikenali dan dikonfirmasi. Konstruksi dengan gambar indah tetap invalid jika relasi/type tidak sesuai.

## 7. Validation caching

Cache hasil berdasarkan hash dari:
- canonical graph;
- ontology version;
- rule registry version;
- validator version;
- relevant world-state snapshot.

Invalidate cache ketika salah satu berubah.
