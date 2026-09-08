# Argentina Administrative Divisions / Argentina



## Overview

| Item | Details |
|------|---------|
| Province | 24 |
| Department | 525 |
| Locality | 2,381 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/ar](https://openadmindata.org/ar/) |
| API | [openadmindata.org/api/ar](https://openadmindata.org/api/ar/) |
| Flag | [PNG](https://onlygames.me/flags-png/ar/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Argentina National Anthem MP3](https://onlygames.me/national-anthems/ar/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/arg) · [Population](https://nationdata.org/population/country/arg) — via [NationData.org](https://nationdata.org) |

## Browse by Province

| # | Province | Departments | Localitys | Link |
|---|----|----|----|------|
| 1 | Chaco | 25 | 0 | [Browse](divisions/chaco-ar022/) |
| 2 | Buenos Aires | 134 | 0 | [Browse](divisions/buenos-aires-ar006/) |
| 3 | Misiones | 17 | 0 | [Browse](divisions/misiones-ar054/) |
| 4 | Río negro (Rio negro) | 13 | 0 | [Browse](divisions/rio-negro-ar062/) |
| 5 | San Juan | 19 | 0 | [Browse](divisions/san-juan-ar070/) |
| 6 | Santa Fe | 19 | 0 | [Browse](divisions/santa-fe-ar082/) |
| 7 | Santiago del Estero | 27 | 0 | [Browse](divisions/santiago-del-estero-ar086/) |
| 8 | Neuquén (Neuquen) | 16 | 0 | [Browse](divisions/neuquen-ar058/) |
| 9 | Catamarca | 16 | 0 | [Browse](divisions/catamarca-ar010/) |
| 10 | Salta | 23 | 0 | [Browse](divisions/salta-ar066/) |
| 11 | Tierra del Fuego | 2 | 0 | [Browse](divisions/tierra-del-fuego-ar094/) |
| 12 | La Rioja | 18 | 0 | [Browse](divisions/la-rioja-ar046/) |
| 13 | La Pampa | 22 | 0 | [Browse](divisions/la-pampa-ar042/) |
| 14 | San Luis | 9 | 0 | [Browse](divisions/san-luis-ar074/) |
| 15 | Corrientes | 25 | 0 | [Browse](divisions/corrientes-ar018/) |
| 16 | Formosa | 9 | 0 | [Browse](divisions/formosa-ar034/) |
| 17 | Chubut | 15 | 0 | [Browse](divisions/chubut-ar026/) |
| 18 | Tucumán (Tucuman) | 17 | 0 | [Browse](divisions/tucuman-ar090/) |
| 19 | Córdoba (Cordoba) | 26 | 0 | [Browse](divisions/cordoba-ar014/) |
| 20 | Mendoza | 18 | 0 | [Browse](divisions/mendoza-ar050/) |
| 21 | Jujuy | 16 | 0 | [Browse](divisions/jujuy-ar038/) |
| 22 | Entre Ríos (Entre Rios) | 17 | 0 | [Browse](divisions/entre-rios-ar030/) |
| 23 | Ciudad de Buenos Aires | 15 | 0 | [Browse](divisions/ciudad-de-buenos-aires-ar002/) |
| 24 | Santa Cruz | 7 | 0 | [Browse](divisions/santa-cruz-ar078/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-province.json](data/all-province.json) | JSON | All 24 province records |
| [all-department.json](data/all-department.json) | JSON | All 525 department records |
| [all-locality.json](data/all-locality.json) | JSON | All 2,381 locality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-province.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['department']} departments")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-province.json", "utf-8"));
console.log(`Total: ${data.length} provinces`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=province, 2=department, 3=locality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{province-slug}/
divisions/{province-slug}/{department-slug}/
```

Localitys are listed inline in each department's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-province links
- [Per-province data](docs/llms-full/) — Full data by province

## Citation

```
Argentina Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/argentina-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
