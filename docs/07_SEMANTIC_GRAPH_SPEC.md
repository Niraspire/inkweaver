# 07 — Semantic Graph Specification

## 1. Peran graph

Semantic Graph adalah representasi kanonis dari maksud konstruksi sihir setelah glyph dikonfirmasi. Canvas bukan sumber kebenaran logika; canvas adalah representasi visual yang dapat diedit dan dipetakan ke graph.

## 2. Node kinds

- `input`: material, entity, location, literal, world query.
- `operation`: operasi dari trusted operator catalog.
- `modifier`: parameter atau constraint.
- `control`: condition, sequence, bounded loop, branch.
- `target`: reference ke entity/region.
- `boundary`: scope dan activation context.
- `subgraph`: reusable composite construction.

## 3. Edge kinds

- `data_flow`: mengirim output ke input.
- `control_flow`: menentukan urutan eksekusi.
- `relation`: menyatakan relasi ontology.
- `constraint`: memberikan batas/precondition.
- `activation`: menghubungkan trigger ke scope.
- `containment`: menyatakan node berada pada boundary/subgraph.

## 4. Node/edge identity

Setiap node/edge punya ID stabil dalam dokumen. `glyphInstanceId` menghubungkan node dengan representasi visual. Jika satu glyph menghasilkan beberapa semantic nodes, mapping harus eksplisit.

## 5. Graph invariants

- Tidak ada edge ke port yang tidak ada.
- Tipe output dan input harus kompatibel.
- Required input harus terpenuhi sebelum compile.
- Graph tidak boleh memiliki cycle pada data flow kecuali ada control construct yang memang mendukung loop.
- Cycles yang valid harus memiliki termination/bound constraints.
- Boundary activation harus memiliki scope yang jelas.
- Semua node executable harus punya operator definition atau declarative behavior yang dikenal.

## 6. Graph building

Graph Builder membaca:
- glyph instances terkonfirmasi;
- explicit connectors;
- relation marks;
- boundary geometry;
- user-confirmed semantic interpretation.

Jangan menebak data flow hanya dari jarak node. Spatial layout dapat membantu candidate matching, tetapi final relation harus dapat dilihat dan diperbaiki pengguna.

## 7. Normalization

Compiler dapat menormalisasi graph dengan:
- stable ordering;
- removing duplicate non-semantic annotations;
- resolving references;
- inserting explicit default literals hanya bila catalog mendefinisikan default;
- canonicalizing equivalent connector ordering.

Normalization tidak boleh mengubah hasil semantik.

## 8. Graph equivalence

Dua graph dapat dianggap candidate-equivalent jika canonical graph signature sama. Untuk equivalence perilaku, bandingkan output pada sekumpulan test worlds; jangan menyatakan dua spell setara hanya karena tampilannya mirip.

## 9. Graph debugging

Setiap diagnostic merujuk ke `nodeId`, `edgeId`, dan/atau `glyphInstanceId`, sehingga UI dapat menyorot bagian kertas yang relevan.
