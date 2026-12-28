# ADR-0003: Semantic Graph Is Canonical Meaning

- Status: Accepted (initial)
- Date: 2026-12-28

## Context

Canvas geometry dapat berubah tanpa mengubah maksud, sementara dua gambar berbeda dapat menyatakan program yang sama.

## Decision

SpellDocument menyimpan strokes dan visual instances; SemanticGraph menyimpan arti canonical setelah glyph/connector dikonfirmasi. Compiler hanya membaca SemanticGraph, bukan raw canvas.

## Consequences

Positive: drawing, recognition, validation, dan runtime terpisah.  
Negative: perlu source mapping dari graph ke canvas agar diagnostics tetap mudah dipahami.
