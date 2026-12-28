# 04 — Ontology Specification

## 1. Prinsip

Ontology adalah kamus mesin mengenai apa yang ada di dunia sihir, tipe apa yang dimiliki, properties apa yang tersedia, dan hubungan apa yang sah. Ini bukan lore text. Data ontology digunakan oleh editor, validator, compiler, runtime, library, dan AI assistant.

## 2. Ontology entities

Setiap definisi memiliki `id` stabil, `version`, `label`, `description`, `category`, `tags`, dan `provenance`.

Jenis definisi:
- `domain` — kelompok konsep.
- `type` — tipe input/output.
- `entity_kind` — jenis objek dalam world.
- `property` — atribut state beserta value type/unit/range.
- `relation` — hubungan semantik antara entity/node.
- `capability` — kemampuan yang dapat disediakan oleh entity/operation.
- `axiom` — invariant tingkat dunia.
- `operation` — tindakan/observasi yang dapat dikomposisikan.

## 3. Type system

Gunakan typed ports, bukan string bebas. Starter types:

- `MaterialRef`
- `EntityRef`
- `OrganismRef`
- `LocationRef`
- `RegionRef`
- `Vector2`
- `Scalar`
- `Duration`
- `Boolean`
- `IdentityToken`
- `StateSnapshot`
- `MaterialPattern`
- `SpatialMapping`
- `Observation`
- `WorldEvent`

`Any` tidak boleh digunakan sebagai jalan pintas untuk semua port. Generic types boleh diperkenalkan kemudian dengan constraint yang eksplisit.

## 4. Properties

Property definition minimal memuat:
- stable id,
- value type,
- unit bila relevan,
- default/required status,
- valid range atau enum,
- mutability (`read_only`, `mutable`, `derived`),
- domain owner,
- visibility (player-facing/internal),
- provenance.

Contoh: `position`, `velocity`, `mass_class`, `temperature_state`, `composition`, `integrity`, `identity`, `is_occupied`.

## 5. Starter domains and entities

Lihat `catalog/ontology.json`. Starter library sengaja kecil. Tambahkan definisi berdasarkan kebutuhan vertical slice, bukan menumpuk ribuan entry sebelum engine berjalan.

Catatan kategorisasi:
- Water, Air, Earth/Stone dapat menjadi material/medium dalam model game.
- Flame lebih tepat direpresentasikan sebagai phenomenon/field atau state energi, bukan disamakan secara ilmiah dengan material. Dalam dunia fiksi, klasifikasi final dapat berbeda, tetapi harus konsisten.

## 6. Relations

Relasi graph harus mempunyai domain/range type dan arah:
- `feeds_into`
- `targets`
- `transforms`
- `constrains`
- `anchors_to`
- `contains`
- `activates`
- `preserves_identity_of`
- `observes`

Relasi yang ditampilkan pada UI bisa memakai label naratif, tetapi ID semantik harus stabil.

## 7. Extension protocol

Menambah domain/tipe baru:
1. Buat proposal dan alasan kebutuhan.
2. Tentukan tipe dan properties.
3. Tentukan operations yang membaca/mengubahnya.
4. Tambahkan rules dan constraints.
5. Tambahkan tests serta contoh valid/invalid.
6. Tambahkan materi library dan learning mapping.
7. Naikkan catalog version.
8. Buat migration jika dokumen lama terpengaruh.

## 8. Provenance and confidence

Bedakan:
- `canonical`: definisi ruleset resmi game.
- `experimental`: proposal yang hanya berlaku di sandbox.
- `player_hypothesis`: dugaan pemain yang belum tervalidasi.
- `derived`: fakta yang dihitung dari aturan lain.

AI-generated content selalu `proposed` sampai divalidasi schema dan rule tests.

## 9. Jangan mengunci ontology pada UI

Tidak boleh menyimpan `displayColor`, icon asset, atau layout-only property sebagai syarat validitas domain. Presentation metadata boleh berada pada bagian terpisah.
