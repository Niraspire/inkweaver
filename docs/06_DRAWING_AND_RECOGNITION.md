# 06 — Drawing & Recognition

## 1. Primary interaction

Freehand drawing adalah interaksi utama. Glyph palette menjelaskan dan memperlihatkan contoh glyph, tetapi pengguna membuat bentuknya sendiri di atas kertas digital. Drag-and-drop simbol jadi hanya tersedia sebagai accessibility/assisted option, bukan jalur utama.

## 2. Input model

Satu stroke adalah urutan point pada coordinate system canvas:
- `x`, `y` normalized atau canvas units;
- optional `pressure`;
- optional `timestamp`;
- optional tilt/azimuth jika device mendukung.

Stroke style menyimpan ink color, width, opacity, dan smoothing mode. Rendering style tidak boleh mengubah semantik.

## 3. Tools

MVP:
- Fountain/Fine Pen;
- Eraser;
- Pan/Hand;
- Zoom;
- Selection;
- Compass/Circle;
- Ruler/Line;
- Undo/Redo.

Tahap lanjut: angle guide, symmetry guide, snapping, measurement, layer lock, annotation pen, lasso, pressure-sensitive brush.

## 4. Recognition pipeline

```text
Raw strokes
 -> segmentation/grouping
 -> shape feature extraction
 -> candidate retrieval
 -> confidence scoring
 -> user confirmation or correction
 -> glyph instance + semantic binding
```

MVP boleh memakai recognition geometris yang sederhana atau manual candidate selection; jangan menunda engine karena menunggu machine-learning recognizer sempurna.

Suggested states:
- high confidence: highlight candidate and ask for confirmation;
- medium confidence: show a small candidate list;
- low confidence: mark as unknown and provide reference page.

Thresholds harus configurable dan dituning melalui data uji, bukan dianggap angka final sejak awal.

## 5. Recognition is not validation

Recognition menjawab: “gambar ini kemungkinan glyph apa?”  
Validation menjawab: “apakah glyph ini dipakai dengan benar dalam konstruksi?”

Glyph dapat dikenali dengan sempurna tetapi konstruksinya invalid. Sebaliknya, konstruksi dapat valid secara semantik tetapi gambar belum cukup dikenali.

## 6. Geometry quality

Simpan pengukuran terpisah:
- shape similarity;
- closure error;
- orientation deviation;
- proportion deviation;
- stroke continuity;
- confidence score.

Gunakan nilai ini untuk visual guidance dan precision metrics. Jangan menjadikan handwriting aesthetic sebagai faktor kekuatan spell.

## 7. Ring/boundary detection

Boundary dapat dibuat dengan freehand, compass, atau gabungan stroke. Sistem mengevaluasi:
- closed/open status;
- gap tolerance;
- self-intersection;
- boundary ownership;
- apakah node yang seharusnya berada di dalam scope memang berada di dalamnya.

Jangan mengasumsikan setiap lingkaran otomatis menjadi ring. Pengguna harus mengonfirmasi role boundary atau menggambar activation marker yang dikenali.

## 8. Accessibility and input modes

- Mouse-only tetap harus usable.
- Stylus pressure/tilt bersifat optional.
- Sediakan keyboard selection dan accessible labels.
- Precision assistance dapat dimatikan.
- Sediakan reduced-motion mode.
- Pengguna dapat menggambar dengan tangan lalu memilih candidate secara manual jika recognition gagal.

## 9. Performance

Stroke rendering harus terasa langsung. Recognition dan validation yang berat boleh berjalan asynchronous/worker, tetapi UI harus menandai status `analyzing`. Jangan memproses seluruh canvas dari nol pada setiap pointer move; gunakan incremental stroke data dan dirty regions.
