# 10 — Spell Compiler & Intermediate Representation

## 1. Why a compiler?

Compiler menjadi batas tegas antara bahasa visual pemain dan runtime. UI tidak boleh mengirim event canvas langsung ke Magic Runtime.

## 2. Compile stages

1. **Parse:** baca SpellDocument dan glyph mapping.
2. **Resolve:** resolve catalog IDs, types, references, and ports.
3. **Normalize:** canonicalize graph.
4. **Type-check:** pastikan signatures kompatibel.
5. **Rule-check:** evaluasi rule requirements.
6. **Plan:** susun execution order dan dependency graph.
7. **Estimate:** hitung resource/cost dan expected constraints.
8. **Lower:** hasilkan IR.
9. **Verify IR:** jalankan IR validator sebelum runtime.

## 3. IR requirements

IR harus:
- bebas dari detail rendering;
- berisi explicit operations, inputs, outputs, dependencies, boundaries, and activation;
- membawa `spellId`, `spellRevision`, `ontologyVersion`, `rulesetVersion`, `compilerVersion`, `simulationVersion`;
- menyimpan parameter yang sudah di-resolve;
- dapat direplay;
- memiliki source map ke graph node dan glyph instance.

## 4. IR shape (conceptual)

```json
{
  "irVersion": 1,
  "spellId": "spell-example",
  "rulesetVersion": "0.1.0",
  "worldInputs": [],
  "steps": [
    {
      "stepId": "step-01",
      "operatorId": "entity.select",
      "inputs": {},
      "outputs": {},
      "dependsOn": [],
      "sourceNodes": ["node-01"]
    }
  ],
  "activation": { "boundaryId": "ring-01" }
}
```

## 5. Deterministic execution metadata

Setiap compiled run harus menyimpan:
- random seed jika randomness diizinkan;
- canonicalized input state hash;
- content/rule snapshots or immutable version references;
- compiler and simulation versions.

## 6. Optimization

MVP hanya melakukan safe optimizations:
- remove unreferenced annotations;
- constant folding untuk literal operations yang murni;
- merge equivalent pure read operations jika terbukti aman;
- canonical ordering pada independent pure operations.

Jangan mengoptimalkan stateful operations tanpa semantic proof dan tests.
