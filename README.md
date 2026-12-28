# Arcane Systems Engine — Implementation Pack

**Status:** Product & system design baseline, pre-implementation  
**Version:** 0.1.0  
**Bahasa dokumen:** Indonesia (nama teknis memakai istilah umum industri)  
**Tujuan:** Menjadi sumber kebenaran bagi manusia dan AI coding agents selama merancang serta mengimplementasikan produk.

## Apa yang sedang dibangun?

Arcane Systems Engine adalah *paper-based visual programming game* tempat pemain menggambar konstruksi glyph, menghubungkannya menjadi program sihir, memeriksa hukum yang berlaku, menjalankan simulasi, lalu mempelajari hubungan antara konstruksi visual dan konsep komputasi.

Sihir tidak disimpan sebagai daftar efek jadi. Efek muncul dari komposisi operasi dasar, relasi, parameter, kondisi dunia, dan aturan yang terdefinisi. Pemain dapat membuat resep sihir baru tanpa harus meminta developer membuat satu fungsi khusus untuk setiap mantra.

## Prinsip yang tidak boleh dilanggar

1. **Magic rules are the source of truth.** UI, AI, quest, dan duel tidak boleh menciptakan hasil sihir sendiri.
2. **Composition over spell-specific code.** Spell baru terutama dibuat dengan menyusun primitive operations dan rules yang sudah tersedia.
3. **Drawing is the primary interaction.** Pengguna menggambar dengan tinta; drag-and-drop glyph siap pakai hanya menjadi bantuan opsional.
4. **Visual form and semantic meaning are separate.** Bentuk gambar, graph makna, dan hasil simulasi disimpan sebagai representasi berbeda yang saling terhubung.
5. **Every execution is explainable and reproducible.** Setiap hasil memiliki trace, input, versi rules, dan alasan validasi.
6. **Discovery is evidence-based.** Hipotesis boleh dibuat bebas; hukum dunia hanya berubah melalui definisi rule yang tervalidasi dan berversi.
7. **Learning is gameplay.** Kegagalan memberi informasi, bukan sekadar penalti.
8. **Original visual identity.** Gunakan inspirasi abstrak seperti simbol, segel, komposisi geometris, dan aturan kombinasi. Buat bentuk glyph, artwork, istilah khusus, karakter, serta branding original; jangan menyalin gambar atau desain simbol spesifik dari manga/anime.
9. **No premature microservices.** Implementasi awal menggunakan modular monolith dengan batas domain tegas.
10. **Deterministic first.** Simulasi kompetitif harus dapat direproduksi sebelum menambahkan simulasi yang lebih bebas atau mahal.

## Isi paket

| Path | Kegunaan |
|---|---|
| `docs/00_PRODUCT_VISION.md` | Visi, positioning, prinsip produk, non-goals. |
| `docs/01_PRD.md` | Kebutuhan produk dan kriteria penerimaan. |
| `docs/02_SYSTEM_ARCHITECTURE.md` | Arsitektur subsistem dan aliran data. |
| `docs/03_MAGIC_WORLD_MODEL.md` | Hukum dunia, entitas, state, resource, dan transformasi. |
| `docs/04_ONTOLOGY_SPEC.md` | Domain, tipe, properti, hubungan, dan extensibility. |
| `docs/05_GLYPH_LANGUAGE_SPEC.md` | Bahasa visual glyph, peran simbol, port, dan grammar. |
| `docs/06_DRAWING_AND_RECOGNITION.md` | Freehand drawing, recognition, precision, dan ring detection. |
| `docs/07_SEMANTIC_GRAPH_SPEC.md` | Model graph yang mewakili arti konstruksi. |
| `docs/08_RULE_ENGINE_SPEC.md` | Rule registry deklaratif dan evaluasi rule. |
| `docs/09_CONSTRAINTS_AND_VALIDATION.md` | Type checking, constraint solving, diagnostics. |
| `docs/10_COMPILER_AND_IR.md` | Parsing, intermediate representation, compile pipeline. |
| `docs/11_RUNTIME_AND_SIMULATION.md` | Runtime deterministik dan simulasi dunia. |
| `docs/12_RESEARCH_AND_DISCOVERY.md` | Hipotesis, eksperimen, archive, dan penemuan spell. |
| `docs/13_UI_UX_DESIGN_SPEC.md` | Visual system, layar, interaksi, dan feedback. |
| `docs/14_GAMEPLAY_PVE_PVP.md` | Trials PvE, Logic Duel, scoring, fairness. |
| `docs/15_LEARNING_DESIGN.md` | Peta konsep programming dan pembelajaran bertahap. |
| `docs/16_DATA_AND_PERSISTENCE.md` | Model persistensi, versi, save/load, keamanan data. |
| `docs/17_MODULE_CONTRACTS.md` | Batas modul dan interface antarsubsistem. |
| `docs/18_AI_AGENT_GUIDE.md` | Cara AI coding agents bekerja di repository. |
| `docs/19_TEST_AND_QUALITY_STRATEGY.md` | Test pyramid, determinism, property tests, regression. |
| `docs/20_IMPLEMENTATION_ROADMAP.md` | Vertical slices dan urutan implementasi. |
| `catalog/` | Data awal ontology, operations, glyph classes, rules, learning map. |
| `schemas/` | JSON Schema untuk dokumen, glyph, rules, dan semantic graph. |
| `examples/` | Contoh spell, termasuk teleportation/restoration sebagai hipotesis sistem fiksi. |
| `adr/` | Architecture Decision Records. |
| `agent/` | Prompt awal untuk orchestrator/coding agent. |

## Urutan baca sebelum coding

1. `00_PRODUCT_VISION.md`
2. `01_PRD.md`
3. `03_MAGIC_WORLD_MODEL.md`
4. `04_ONTOLOGY_SPEC.md`
5. `05_GLYPH_LANGUAGE_SPEC.md`
6. `07_SEMANTIC_GRAPH_SPEC.md`
7. `08_RULE_ENGINE_SPEC.md`
8. `09_CONSTRAINTS_AND_VALIDATION.md`
9. `10_COMPILER_AND_IR.md`
10. `11_RUNTIME_AND_SIMULATION.md`
11. `17_MODULE_CONTRACTS.md`
12. `18_AI_AGENT_GUIDE.md`

Baca dokumen UI/gameplay ketika mulai mengerjakan lapisan presentasi.

## Cara menggunakan paket

- Letakkan folder ini di root repository proyek sebagai `/product-spec` atau salin isinya ke `/docs`.
- Minta AI agent membaca dokumen sesuai urutan di atas sebelum membuat perubahan.
- Jangan minta agent membangun semua subsistem sekaligus. Ikuti vertical slices pada roadmap.
- Setiap keputusan yang mengubah prinsip arsitektur harus dicatat di `adr/`.
- Jika implementasi berbeda dari dokumen, agent harus mengusulkan perubahan dokumen dan menjelaskan trade-off; jangan diam-diam mengubah kontrak.

## Ruang lingkup versi 0.1

Paket ini merupakan **spesifikasi implementasi**, bukan aplikasi jadi. Beberapa nilai data awal masih bersifat starter/provisional dan harus divalidasi lewat vertical slice. Fokus pertama adalah membuat satu loop lengkap: gambar → recognize/confirm → semantic graph → validate → compile → run → explain → save experiment.

## Keputusan penting

- Nama produk dan istilah final masih provisional.
- Next.js + TypeScript adalah rekomendasi awal untuk aplikasi web, bukan kewajiban arsitektur domain.
- Simulasi awal 2D dan deterministik; fluid dynamics atau physics engine umum bukan target MVP.
- PvP belum boleh dianggap fair sebelum ruleset deterministik, replay, dan test balance tersedia.
- Sihir healing/teleportation adalah konsep fiksi untuk simulator; bukan instruksi atau model medis/fisika dunia nyata.
