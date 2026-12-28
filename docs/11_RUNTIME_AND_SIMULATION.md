# 11 — Magic Runtime & Simulation

## 1. Runtime contract

Input: verified IR + immutable ruleset/ontology snapshot + World State snapshot + execution config.  
Output: `RunResult` berisi final state, event trace, diagnostics, resource usage, metrics, and provenance.

## 2. Deterministic-first strategy

MVP menggunakan simulasi 2D/abstract state dengan operasi deterministik. Hindari menjanjikan simulasi fluida, biologis, atau ruang yang realistis. Model cukup konsisten untuk mempelajari aturan dan memecahkan tantangan.

## 3. Operator handler registry

Setiap runtime operator ID dipetakan ke trusted handler yang:
- memiliki typed input/output;
- pure bila memungkinkan;
- memvalidasi precondition;
- menghasilkan event/state delta;
- memiliki test fixture;
- tidak membaca UI state atau network.

## 4. World state

World State terdiri dari:
- entities;
- properties;
- relations;
- spatial map;
- resources;
- environment conditions;
- simulation tick/time.

Semua mutation harus melewati runtime transaction API. Jangan memberi operasi langsung untuk memodifikasi database atau object global.

## 5. Event trace

Setiap langkah menghasilkan event seperti:
- `operation.started`;
- `input.resolved`;
- `constraint.checked`;
- `resource.consumed`;
- `entity.state.changed`;
- `relation.created`;
- `operation.completed`;
- `operation.failed`.

Event harus punya step ID, timestamp/tick, source node, rule/operator provenance, before/after values yang aman ditampilkan, dan diagnostic bila gagal.

## 6. Transactionality

Untuk operasi atomik, validasi seluruh preconditions dan resource sebelum commit. Jika gagal, state tidak berubah. Composite spells dapat memiliki checkpoint; kebijakan rollback harus eksplisit.

## 7. Visualization separation

Runtime menghasilkan semantic events. Simulation renderer menerjemahkan events menjadi animasi tinta, garis, partikel, displacement, atau perubahan objek. Animasi tidak boleh menentukan hasil logika.

## 8. Replay

Replay menggunakan IR, initial state snapshot, seed, dan version pins. Jika version tidak tersedia, tampilkan bahwa replay tidak dapat dijamin identik.

## 9. Future simulation engines

Domain tertentu dapat memiliki simulator plugin (spatial, material, temporal, biological fiction) selama mematuhi contract deterministik dan provenance. Tidak perlu memaksakan semua domain ke satu physical engine universal.
