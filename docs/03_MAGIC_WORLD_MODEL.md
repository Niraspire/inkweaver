# 03 — Magic World Model

## 1. Purpose

Dokumen ini mendefinisikan model fiksi yang menjadi dasar seluruh spell. Semua mode permainan menggunakan model yang sama. Ini bukan simulasi ilmiah dunia nyata; ia adalah sistem formal dan konsisten untuk dunia permainan.

## 2. Core world concepts

- **World:** container untuk semua entity, lokasi, resource, dan state.
- **Entity:** sesuatu yang dapat dipilih atau diubah, misalnya material sample, objek, organism dummy, barrier, atau anchor.
- **Material:** representasi substansi/medium beserta properties-nya.
- **Field:** besaran atau pengaruh yang dapat berlaku pada area/entity, misalnya force-like influence atau heat field.
- **Location:** posisi/region yang teridentifikasi dalam world coordinate space.
- **State:** nilai properties entity pada waktu tertentu.
- **Operation:** transformasi atau observasi yang diizinkan.
- **Rule:** ketentuan kapan operasi/relasi valid dan konsekuensinya.
- **Resource:** budget fiksi yang dikonsumsi atau dibutuhkan oleh operasi.
- **Boundary/Ring:** batas konstruksi, scope pengaruh, atau syarat aktivasi.

## 3. Proposed domains

Domains ini adalah klasifikasi produk original, bukan taxonomy resmi dari karya inspirasi.

1. `material` — substance, sample, material properties, composition.
2. `force_energy` — influence, movement, pressure-like effect, heat/energy state.
3. `spatial` — location, distance, region, anchor, mapping, boundary.
4. `temporal` — duration, delay, ordering, persistence, synchronization.
5. `biological` — fictional organism state, structure template, growth/restoration state.
6. `perception_information` — observation, signal, light/illusion-like information, identity token.
7. `control_logic` — sequence, condition, repetition, reusable subgraph; diperkenalkan bertahap untuk belajar programming.

## 4. World axioms (starter proposal)

Semua axiom harus menjadi data berversi dan dapat diuji.

- **Axiom W-01 — State Explicitness:** perubahan hanya terjadi pada state yang teridentifikasi.
- **Axiom W-02 — Valid Inputs:** operasi memerlukan input dengan tipe yang kompatibel.
- **Axiom W-03 — Resource Accounting:** operasi yang membutuhkan effort/energy harus memiliki cost yang dapat dihitung.
- **Axiom W-04 — Boundary Scope:** operasi hanya memengaruhi target/region yang masuk scope konstruksi kecuali rule menyatakan lain.
- **Axiom W-05 — Identity Preservation:** operasi yang memindahkan atau mentransformasi entity wajib mendefinisikan apakah identity dan properties dipertahankan.
- **Axiom W-06 — Deterministic Mode:** pada mode ranked/trial, output ditentukan oleh input, world state, seed, rule version, dan simulation version.
- **Axiom W-07 — No Silent Creation:** material/entity tidak muncul dari ketiadaan kecuali rule dunia secara eksplisit mengizinkannya dan menghitung biaya.
- **Axiom W-08 — No Unexplained Effect:** setiap state diff harus punya event dan rule/operator provenance.

Axiom ini merupakan rancangan awal yang dapat direvisi melalui ADR dan eksperimen, bukan hukum fisika dunia nyata.

## 5. State transition model

Runtime menjalankan rangkaian operasi terhadap snapshot state. Setiap operasi menghasilkan event dan delta:

```text
WorldState[n] + Operation + RuleSnapshot
   -> {WorldState[n+1], Event, Cost, Diagnostics}
```

Perubahan harus atomik per execution step. Jika precondition gagal, operasi tidak menerapkan partial mutation kecuali operasi secara eksplisit mendukung partial result.

## 6. Resource model

Gunakan resource abstrak `arcane_work` untuk MVP, bukan banyak jenis mana sejak awal. Setiap operation dapat mendeklarasikan:
- base cost,
- variable cost factors,
- optional maintenance cost per duration,
- resource source/availability constraints.

Model resource belum perlu menyimulasikan semua bentuk energi. Tujuannya membuat trade-off terukur dan konsisten. Cost function harus menjadi data/rule, bukan tersebar di UI.

## 7. Stability, precision, complexity

Jangan campurkan semuanya menjadi satu angka tanpa definisi.

- `precision`: kualitas input geometri dan pengenalan glyph.
- `structural_validity`: terpenuhi/tidaknya aturan graph.
- `stability`: kemampuan konstruksi bertahan selama durasi yang diminta menurut rules.
- `efficiency`: resource cost dibanding outcome yang dicapai.
- `complexity`: jumlah/struktur operasi dan dependencies; metrik deskriptif, bukan otomatis nilai kekuatan.

MVP boleh menampilkan sebagian metrik. Semua metrik harus punya formula, unit, dan provenance sebelum dipakai untuk kompetisi.

## 8. Teleportation sebagai eksperimen formal

Teleportation adalah **nama tujuan eksperimen**, bukan primitive effect hard-coded.

Kebutuhan semantik yang harus dipenuhi oleh suatu konstruksi kandidat:
- target entity teridentifikasi;
- source location diketahui;
- destination location diketahui dan legal;
- ada spatial mapping/correspondence yang diizinkan oleh ruleset;
- identity dan properties yang wajib dipertahankan dideklarasikan;
- destination conflict diperiksa;
- state transition berlangsung atomik dan tercatat.

Kombinasi material dasar tidak otomatis menghasilkan manipulasi ruang. Jika pemain ingin menemukan jalur material-mediated, harus ada rule yang menghubungkan sifat material dengan operasi spatial secara eksplisit. Jika rule semacam itu tidak ada, solver harus menjelaskan missing capability, bukan mengarang hasil.

## 9. Restoration/healing sebagai eksperimen fiksi

Gunakan istilah `restoration` dalam data internal untuk menghindari klaim medis. Simulasi hanya memanipulasi state organisme dummy/fiksi:
- target entity bertipe `fictional_organism`;
- observed structure/state tersedia;
- reference pattern/template tersedia;
- operasi perubahan state diizinkan oleh biological rules;
- resource dan batas perubahan tervalidasi.

Jangan menggambarkan prosedur medis dunia nyata. Hasil adalah transformasi state fiksi, bukan saran kesehatan.

## 10. Batas domain

Mode kompetitif harus menggunakan subset hukum yang disetujui dan berversi. Eksperimen bebas boleh mengaktifkan rule sandbox eksperimental, tetapi hasilnya tidak langsung masuk PvP/ranked.
