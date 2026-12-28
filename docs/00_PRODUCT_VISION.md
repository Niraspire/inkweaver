# 00 — Product Vision

## 1. Ringkasan

Arcane Systems Engine adalah game edukasi berbasis *visual programming* yang memakai pengalaman menggambar di atas kertas sebagai antarmuka utama. Pemain mempelajari sebuah sistem hukum fiksi, membangun program sihir melalui glyph dan hubungan antar-glyph, menjalankan eksperimen, dan menemukan resep sihir baru melalui komposisi logis.

Produk harus terasa seperti **meja penelitian / atelier**, bukan IDE biasa dan bukan game fantasy dengan HUD neon. Estetika kertas, tinta hitam kebiruan, diagram, marginal notes, serta buku penelitian adalah identitas pengalaman.

## 2. Misi

Mengajarkan computational thinking dan pemrograman secara progresif melalui aktivitas yang terasa kreatif: merancang, menguji, gagal, menganalisis, memperbaiki, dan membagikan konstruksi sihir.

## 3. Pilar produk

### 3.1 Every spell is a program

Sebuah spell adalah program visual yang terdiri dari input, operator, relasi, parameter, constraint, dan aktivasi. Hasil tidak ditentukan dari nama spell, melainkan dari semantik graph dan rule dunia.

### 3.2 Every experiment is a lesson

Setiap run menghasilkan observasi yang dapat dijelaskan. Pemain dapat mengulang simulasi, memeriksa trace, dan membandingkan eksperimen.

### 3.3 Every failure is information

Kegagalan harus mengidentifikasi bagian yang gagal, jenis kesalahan, dan jalur perbaikan. Jangan hanya menampilkan `Invalid Spell`.

### 3.4 Creativity within consistent rules

Pemain bebas mengombinasikan glyph, tetapi hasil tetap tunduk pada hukum dunia. Bukan semua kombinasi valid; bukan pula semua hasil harus ditulis manual satu per satu.

### 3.5 Learn progressively, create freely

Materi pengenalan bertahap, tetapi editor tidak boleh membatasi ekspresi setelah pemain memahami aturan. Sistem bisa memberi petunjuk atau batas tantangan tanpa mengunci seluruh kreativitas.

## 4. Target pengguna

- Pemula yang ingin memahami logika, data flow, fungsi, kondisi, debugging, dan modularity.
- Pemain kreatif yang suka puzzle, eksperimen, sandbox, dan sistem emergent.
- Pelajar/programmer yang ingin memvisualisasikan konsep abstrak.

## 5. Positioning

Bukan pengganti IDE profesional, bukan game action-reflex, dan bukan sekadar drawing app. Positioning: **creative logic sandbox with structured learning and competitive problem solving**.

## 6. Pengalaman inti

1. Pengguna membuka notebook / library untuk memahami konsep.
2. Pengguna menggambar simbol atau struktur di atas canvas.
3. Sistem mengenali atau meminta konfirmasi glyph.
4. Semantic Graph dibentuk dari glyph dan connector.
5. Rule Engine mengevaluasi tipe, precondition, dan constraint.
6. Compiler menyusun execution plan.
7. Runtime menjalankan transformasi terhadap World State.
8. Observatory menampilkan hasil dan trace.
9. Experiment Journal menyimpan hipotesis, versi konstruksi, serta observasi.
10. Pemain memperbaiki atau mengembangkan konstruksi menjadi spell baru.

## 7. Non-goals versi awal

- Multiplayer real-time.
- Simulasi fisika 3D yang realistis atau simulasi fluida penuh.
- Penggunaan AI untuk menentukan kebenaran hukum sihir.
- Pengguna menulis JavaScript/Python arbitrary di dalam game.
- Marketplace atau ekonomi item kompleks.
- User-generated world laws langsung masuk ke ruleset resmi tanpa validasi.
- Menggunakan artwork, karakter, atau bentuk glyph spesifik dari karya pihak lain.

## 8. Prinsip keberhasilan produk

- Pemain bisa menjelaskan mengapa konstruksinya berhasil/gagal.
- Spell baru dapat dibuat dari primitive yang sama tanpa penambahan kode spell-specific.
- Satu konstruksi menghasilkan hasil yang sama pada kondisi dan versi rules yang sama.
- Pengguna dapat menggambar manual; bantuan geometris bersifat opsional.
- Materi belajar relevan dengan tantangan dan tindakan pengguna, bukan tutorial panjang terpisah.
