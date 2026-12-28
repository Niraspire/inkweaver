# 01 — Product Requirements Document

## 1. Problem statement

Visual programming sering terlalu dekat dengan blok instruksi konvensional, sedangkan game puzzle sering menyembunyikan logika di balik tombol dan efek. Produk ini menggabungkan kreativitas menggambar dengan bahasa program visual yang memiliki hukum dan hasil yang dapat ditelusuri.

## 2. Goals

- Membuat user dapat menggambar konstruksi glyph, bukan hanya drag-and-drop.
- Mengubah konstruksi menjadi semantic graph yang terstruktur.
- Menilai validitas melalui deklarasi rule, type system, dan constraint solver.
- Menjalankan spell melalui runtime deterministik.
- Menampilkan feedback dan debug trace yang dapat dipahami.
- Menyimpan eksperimen dan memungkinkan duplikasi/variasi.
- Mengajarkan konsep komputer melalui Mirror of Logic.

## 3. Functional requirements

### FR-01 Workspace

Pengguna dapat membuat, membuka, menyimpan, menggandakan, dan mengganti nama dokumen spell.

Acceptance:
- Dokumen punya ID dan versi schema.
- Undo/redo tersedia untuk stroke, glyph confirmation, connector, dan boundary.
- Save/load mempertahankan geometri dan identitas glyph.

### FR-02 Freehand drawing

Pengguna menggambar dengan mouse, stylus, atau touch. Sistem menyimpan stroke points dan style. Drawing tools meliputi pen, eraser, pan, zoom, compass/circle, ruler/line, selection, dan optional snapping.

Acceptance:
- Tidak wajib drag simbol siap pakai untuk membangun spell.
- Tekanan stylus opsional; mouse tetap didukung.
- Precision assistance dapat dimatikan.

### FR-03 Glyph recognition & confirmation

Sistem mengidentifikasi candidate glyph dari stroke group, memberi confidence, dan memungkinkan konfirmasi/koreksi manual.

Acceptance:
- Confidence rendah tidak boleh diam-diam dianggap valid.
- Pengguna dapat membuka referensi bentuk dan fungsi glyph di notebook.
- Recognition uncertainty terpisah dari semantic validity.

### FR-04 Semantic graph

Setiap glyph terkonfirmasi dipetakan ke node/port. Connector yang digambar atau ditambahkan dengan alat bantu membentuk edge bertipe.

Acceptance:
- Graph dapat diekspor ke JSON.
- Edge menghubungkan port yang eksplisit.
- Posisi visual bukan satu-satunya sumber makna data flow.

### FR-05 Rule evaluation

Rules didefinisikan sebagai data berversi, bukan daftar kombinasi spell khusus.

Acceptance:
- Rule punya preconditions, constraints, effects, cost model, dan provenance.
- Evaluasi mengembalikan diagnostic codes dan references.
- Rule data tidak boleh mengeksekusi arbitrary code.

### FR-06 Compiler & runtime

Graph valid dikompilasi ke IR dan dijalankan pada World State simulasi.

Acceptance:
- IR memuat versi rules, seed, input, dan execution plan.
- Run deterministik pada mode kompetitif.
- Runtime tidak membaca UI state secara langsung.

### FR-07 Result & debugger

Pengguna melihat hasil simulasi, replay, trace operasi, perubahan world state, dan penyebab kegagalan.

### FR-08 Research journal

Pengguna dapat menyimpan hipotesis, expected outcome, actual outcome, catatan, dan versi spell.

### FR-09 Learning mirror

Pengguna dapat melihat padanan konseptual antara visual construction, semantic graph, dan konsep programming. Representasi kode hanya ilustratif/edukatif dan tidak perlu menjadi source code yang dieksekusi.

### FR-10 PvE / PvP

PvE memberikan tantangan dengan objective dan batasan yang eksplisit. PvP turn-based menggunakan engine dan ruleset yang sama. Damage dalam duel direpresentasikan sebagai perubahan pada Ward/Construct Integrity di dunia game.

## 4. Non-functional requirements

- Deterministic execution untuk ruleset kompetitif.
- Modular monolith dengan module boundaries yang dapat diuji.
- Schema versioning dan migration path.
- Tidak menggunakan `eval`, dynamic code execution, atau user-provided executable scripts.
- UI tetap dapat digunakan dengan keyboard dan pointer.
- Stroke storage mendukung normalisasi koordinat dan zoom-independent editing.
- Waktu validasi interaktif harus terasa responsif pada konstruksi ukuran MVP; optimasi berdasarkan profiling nyata, bukan asumsi.
- Error messages harus punya user-facing explanation dan machine-readable code.

## 5. MVP acceptance gate

MVP belum selesai hanya karena canvas terlihat bagus. MVP dianggap tercapai ketika:

1. Pengguna menggambar setidaknya satu glyph dari starter library.
2. Sistem mengenali atau meminta konfirmasi glyph.
3. Connector menghubungkan port node.
4. Semantic graph terbentuk.
5. Validator menemukan contoh valid dan invalid.
6. Konstruksi valid di-compile menjadi IR.
7. Runtime menjalankan sedikitnya satu transformasi world-state.
8. Result sheet menjelaskan hasil dan execution trace.
9. Pengguna dapat menyimpan dan memuat ulang eksperimen.
10. Automated tests membuktikan determinism untuk seed/input/ruleset yang sama.

## 6. Success metrics

Produk awal sebaiknya memakai metrik pembelajaran dan keterpahaman, bukan hanya retention:
- Completion rate eksperimen pertama.
- Persentase error yang dapat diperbaiki tanpa bantuan eksternal.
- Waktu rata-rata sampai pengguna memahami satu konsep.
- Persentase pengguna yang dapat menjelaskan penyebab hasil.
- Jumlah spell unik yang dibuat dari primitive yang sama.
- Tingkat determinisme/replay success.
- Fairness metrics PvP setelah mode duel diuji.

Jangan memakai jumlah glyph atau kompleksitas visual sebagai proxy otomatis untuk kualitas solusi.
