# 05 — Glyph Language Specification

## 1. Tujuan

Mendefinisikan bahasa visual yang memungkinkan pemain mengomunikasikan struktur program sihir melalui gambar. Istilah `sigil`, `sign`, dan `ring` dapat dipakai sebagai inspirasi konseptual, tetapi glyph artwork, bentuk spesifik, nama unik, dan komposisi visual harus dibuat original.

## 2. Glyph families

Kategori berikut adalah desain bahasa original untuk produk:

| Family | Peran semantik | Analogi programming |
|---|---|---|
| `domain_sigil` | Memilih domain/medium/jenis target | Namespace atau typed input |
| `operation_sign` | Menyatakan operasi yang dilakukan | Function/operator |
| `relation_glyph` | Menyatakan hubungan antara node | Connector/relationship |
| `modifier_glyph` | Menentukan parameter/batas/karakteristik | Argument/parameter |
| `control_glyph` | Sequence, condition, repeat, branch | Control flow |
| `boundary_glyph` | Menentukan scope konstruksi | Scope/context |
| `activation_glyph` | Menyatakan kondisi aktivasi | Trigger/execute |
| `annotation_glyph` | Label, reference, atau nilai | Literal/metadata |

`ring` adalah struktur boundary/activation, bukan dekorasi wajib tanpa makna.

## 3. Glyph definition

Setiap glyph memiliki:
- `glyphId` stabil;
- family;
- semantic binding (domain, operation, relation, atau modifier ID);
- typed ports;
- geometry descriptor / recognition examples;
- allowed orientations/scales;
- stroke expectations;
- recognition tolerance;
- library article reference;
- programming concept tags;
- version and provenance.

## 4. Ports and edges

Setiap operation glyph mempunyai input/output ports. Port minimal memiliki `id`, `direction`, `type`, `required`, `multiplicity`, dan optional constraints.

Connector harus menghubungkan port yang valid. Posisi dekat/tumpang tindih tidak boleh otomatis membuat hubungan semantik tanpa aturan recognizer yang eksplisit dan dapat dijelaskan.

## 5. Grammar (high-level)

```text
SpellDocument := Canvas + Strokes + GlyphInstances + Connectors + Boundaries
SemanticSpell := TypedGraph + ActivationScope + Metadata
TypedGraph := Node* + Edge*
Node := DomainInput | Operation | Modifier | Control | Literal | TargetReference
Edge := DataFlow | ControlFlow | Relation | Constraint | Activation
```

Grammar formal untuk parser dapat diperketat setelah interaction prototype diuji.

## 6. Composability

Spell baru dibuat dengan menghubungkan operation outputs ke compatible inputs. Kombinasi kompleks terbentuk melalui:
- sequential composition;
- parallel branches;
- reusable subgraphs/modules;
- parameterization;
- conditionals;
- bounded repetition (tahap lanjut);
- nested scopes/boundaries.

Bukan semua family harus tersedia sejak awal. Control glyph diperkenalkan sesuai learning progression.

## 7. Geometry versus semantics

- Geometry: bentuk stroke, lokasi, rotasi, skala, keterhubungan visual.
- Semantics: glyph ID, ports, operations, typed edges, rules.
- Execution: IR dan state changes.

Ketiga lapisan ini harus dapat diserialisasi dan diuji terpisah. Pengguna dapat memperbaiki gambar tanpa mengubah semantics jika identitas glyph tetap sama; perubahan semantics harus terlihat pada graph.

## 8. Recognition states

- `unclassified`
- `candidate`
- `confirmed`
- `ambiguous`
- `rejected`

Sistem tidak boleh mengeksekusi glyph yang belum confirmed, kecuali mode eksperimen recognition khusus.

## 9. Original glyph creation

Desain glyph original harus mempertimbangkan:
- mudah dibedakan secara visual;
- konsisten pada skala kecil;
- dapat digambar dengan mouse/stylus;
- punya urutan stroke atau shape feature yang masuk akal;
- tidak terlalu mirip satu sama lain;
- memiliki versi dan reference page.

Gunakan bentuk baru, jangan trace atau meniru glyph spesifik dari manga/anime.
