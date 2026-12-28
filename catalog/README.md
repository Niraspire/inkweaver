# Catalog README

Semua catalog adalah data starter berversi, bukan daftar sihir lengkap.

- `ontology.json`: domain, types, entity kinds, properties, relations, axioms.
- `glyph-catalog.json`: glyph families dan starter glyph identity. Visual shape IDs adalah placeholder original-design references; artwork final belum dibuat.
- `operation-catalog.json`: trusted operator signatures dan cost references.
- `rule-registry.json`: declarative starter rules dan limits.
- `learning-map.json`: konsep programming yang dibuka bertahap.

## Aturan perubahan catalog

1. Validasi schema pada CI.
2. ID yang sudah dipakai tidak boleh diubah tanpa migration.
3. Rule/operator baru harus memiliki golden fixtures.
4. Perubahan ruleset harus menaikkan version.
5. Catalog canonical dan experimental harus dipisahkan secara eksplisit.
6. Jangan memasukkan JavaScript, Python, atau expression string bebas sebagai rule logic.
