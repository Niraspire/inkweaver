# 12 — Research & Discovery System

## 1. Tujuan

Mengubah proses trial-and-error menjadi pengalaman penelitian yang terstruktur. Pemain dapat membuat hypothesis, menguji, mencatat, membandingkan, lalu menyimpan resep baru.

## 2. Experiment lifecycle

```text
Question
 -> Hypothesis
 -> Construct Draft
 -> Validation
 -> Simulation Run
 -> Observation
 -> Interpretation
 -> Revision / Save Discovery
```

Experiment record menyimpan:
- question;
- hypothesis statement;
- expected outcome;
- spell document revision;
- graph hash;
- world snapshot;
- ruleset version;
- run result and trace;
- actual outcome;
- notes and conclusion status.

## 3. Discovery statuses

- `draft`: belum diuji.
- `hypothesis`: dugaan pengguna.
- `tested`: sudah dijalankan, tetapi kesimpulan belum stabil.
- `supported`: didukung beberapa eksperimen dalam kondisi yang dicatat.
- `contradicted`: eksperimen bertentangan dengan hipotesis.
- `canonical_recipe`: recipe yang telah disimpan/diterbitkan dalam library, bukan hukum dunia baru.

Status `supported` tidak berarti hukum universal; ia berlaku untuk kondisi/ruleset yang tercatat.

## 4. What-if laboratory

Pengguna dapat melakukan fork dari satu eksperimen dan mengubah satu atau beberapa variabel. UI menampilkan side-by-side comparison:
- input differences;
- graph differences;
- ruleset/world-state differences;
- outcome differences.

Sediakan mode *change one variable* untuk mengajarkan eksperimen terkontrol.

## 5. Reverse engineering

Berikan outcome atau objective, lalu minta pemain merekonstruksi konstruksi yang memenuhi syarat. Hindari puzzle yang hanya memiliki satu solusi visual kecuali memang itu tujuan pembelajaran; sediakan beberapa solusi sah bila memungkinkan.

## 6. Spell library

Recipe dapat dibagikan bersama:
- visual drawing;
- semantic graph;
- required ontology/ruleset version;
- known limitations;
- author notes;
- test cases;
- equivalence status jika diuji.

Jangan mengimpor recipe dari versi rules yang tidak kompatibel tanpa migration/compatibility check.

## 7. Equivalence and duplicate discovery

Tawarkan tiga tingkat:
- visual similarity;
- semantic graph equivalence;
- observed behavioral equivalence over named test worlds.

Jangan menyebut dua spell ekuivalen secara universal jika hanya diuji pada satu world state.

## 8. Research AI

AI dapat merangkum eksperimen, mengajukan pertanyaan, membuat draft graph, atau menjelaskan diagnostics. Semua output AI harus ditandai sebagai saran dan melewati schema/rule validator. AI tidak boleh menulis langsung ke canonical ontology/ruleset.
