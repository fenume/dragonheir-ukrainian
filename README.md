# Dragonheir: Silent Gods — Ukrainian Localization

Community Ukrainian translation for **Dragonheir: Silent Gods** (UI, heroes, skills, buffs, bosses, monsters, items, equipment, and artifacts), translated from English with Russian context hints where helpful.

**Fan site:** https://dslr.77755777.xyz

## Branches

- **`main`** — translated JSON files:
  - `tables/*.json` — 14 per-table localization files (73,141 localized fields)
  - `tm.json` — deduplicated translation memory (27,151 unique EN → UK entries)
- **`bin`** — compiled binary `.bin` tables matching the game's SGR binary data format (`sgr_bindata/lang/uk/AB/*.bin`)

## Coverage

| Group | Unique Strings | Coverage |
| --- | ---: | ---: |
| UI Core (`UITextContent`, `FunctionLangData`, `ErrorCodeData`, `ResourceData`) | 2,366 | 100.0% |
| System & UI Strings (`LangData`, `diff@LangData`) | 7,850 | 100.0% |
| Heroes (`UnitData`, `UnitCardData`, `OrientationData`) | 1,242 | 100.0% |
| Buffs (`*BuffData`) | 1,820 | 100.0% |
| Bosses & Monsters (`*MonsterData`) | 1,406 | 100.0% |
| Skills (`*SpellData`) | 6,555 | 100.0% |
| Items & Equipment (`*ItemData`, `EquipmentData`, `EquipmentSuiteData`) | 7,890 | 100.0% |

## Included Tables (`tables/`)

- `UITextContent.json` (18,122 rows)
- `LangData.json` (8,565 rows)
- `SpellData.json` (7,772 rows)
- `ItemData.json` (6,651 rows)
- `MonsterData.json` (4,711 rows)
- `BuffData.json` (2,244 rows)
- `EquipmentData.json` (1,850 rows)
- `EquipmentSuiteData.json` (154 rows)
- `UnitData.json` (443 rows)
- `UnitCardData.json` (383 rows)
- `FunctionLangData.json` (387 rows)
- `ResourceData.json` (174 rows)
- `OrientationData.json` (55 rows)
- `ErrorCodeData.json` (32 rows)

## Links

- Fan site & database: https://dslr.77755777.xyz
