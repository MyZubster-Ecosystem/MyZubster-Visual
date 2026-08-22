# MyZubster Permaculture — Visual Catalog

This catalog assigns the 2026-08-22 permaculture/biodiversity Drive batch to functional MyZubster sectors.

## Evidence rule

These images are **not automatically proof of MyZubster field activity**. Unless separate provenance says otherwise, they are catalogued as `REFERENCE`: educational, conceptual or external visual material that helps explain an ecological pattern or a design role in the ecosystem.

Use these classes consistently:

- `EVIDENCE` — direct, attributable documentation of MyZubster project activity.
- `OBSERVATION` — a real-world observation relevant to the project, but not proof of a MyZubster intervention.
- `REFERENCE` — educational, scientific, comparative or external-case material.
- `CONCEPT` — visual representation of a proposed design, workflow or future state.

## Sector map

| Asset | Primary sector | Ecological meaning | MyZubster role | Class |
| --- | --- | --- | --- | --- |
| `agricoltura-permacultura.jpg` | Permaculture Design | Whole-system agricultural/permaculture reference | High-level reference for garden-node design and ecological planning | REFERENCE |
| `giardino-biodiversita-permacultura.jpg` | Biodiversity / Permaculture Design | Biodiversity-oriented garden reference | Visual reference for diversified garden layouts and habitat-rich nodes | REFERENCE |
| `tree-guild-permacultura.jpg` | Plant Guilds / Agroforestry | Tree-guild organization around a central woody plant | Reference for species-association design in MyZubster garden nodes | REFERENCE |
| `consociazioni-policolture-guilds.jpg` | Plant Guilds / Polyculture | Polyculture and plant-association pattern | Reference for companion relationships and multi-species planting logic | REFERENCE |
| `consociazioni-policolture-guilds-2.jpg` | Plant Guilds / Polyculture | Exact duplicate of `consociazioni-policolture-guilds.jpg` | Duplicate source; keep one canonical copy and retain provenance in metadata | REFERENCE |
| `companion-planting-tabella-consociazioni.jpg` | Companion Planting | Tabular/diagrammatic consociation reference | Candidate knowledge-base asset for compatibility rules and garden recommendations | REFERENCE |
| `suolo-pacciamatura-agricoltura-rigenerativa.jpg` | Soil & Regeneration | Mulching / soil-cover regenerative practice reference | Reference for soil-protection, moisture-retention and organic-matter workflows | REFERENCE |
| `foglie-biodiversita-suolo.jpg` | Soil & Biodiversity | Leaf litter / soil biodiversity reference | Reference for litter layer, decomposition and soil-habitat observations | REFERENCE |
| `calce-bianca-tronchi-alberi.jpg` | Tree & Orchard Management | Whitewashed tree-trunk management practice | External practice reference for orchard/tree-care documentation | REFERENCE |
| `calce-bianca-tronchi-alberi-2.jpg` | Tree & Orchard Management | Exact duplicate of `calce-bianca-tronchi-alberi.jpg` | Duplicate source; keep one canonical copy and retain provenance in metadata | REFERENCE |
| `maya-forest-garden-biodiversita.jpg` | Agroforestry / Biodiversity | Forest-garden / biodiversity case reference | External pattern for stratified vegetation and long-lived polyculture design | REFERENCE |
| `sekem-egitto-agricoltura-sostenibile.jpg` | Regenerative Case Studies | Sustainable-agriculture case-study reference | Comparative external case; never present as a MyZubster pilot or partnership | REFERENCE |
| `economia-circolare.jpg` | Circular Economy | Circular-resource-flow reference | Bridge asset between permaculture, biomass/resource reuse and circular-economy narratives | REFERENCE |

## Recommended repository placement

```text
assets/permaculture-design/
  agricoltura-permacultura.jpg
  giardino-biodiversita-permacultura.jpg

assets/plant-guilds/
  tree-guild-permacultura.jpg
  consociazioni-policolture-guilds.jpg
  companion-planting-tabella-consociazioni.jpg

assets/soil-regeneration/
  suolo-pacciamatura-agricoltura-rigenerativa.jpg
  foglie-biodiversita-suolo.jpg

assets/trees-orchards/
  calce-bianca-tronchi-alberi.jpg

assets/agroforestry/
  maya-forest-garden-biodiversita.jpg

assets/case-studies/
  sekem-egitto-agricoltura-sostenibile.jpg

assets/circular-economy/
  economia-circolare.jpg
```

The `-2` copies are byte-identical duplicates and should not be duplicated in the canonical asset tree. Their Drive provenance remains recorded in `metadata/permaculture-assets.yaml`.

## Ecosystem relationship

```text
VISUAL REFERENCE
      ↓
Ecological Pattern
      ↓
MyZubster Sector
      ↓
Garden / Habitat Node
      ↓
Observation
      ↓
Measurement / MRV
      ↓
Evidence
      ↓
GitHub record
```

A reference image becomes `EVIDENCE` only when a separate record establishes where, when and by whom the documented project activity occurred.

## Catalog policy

Every future asset should record at least:

- source/provenance;
- import date;
- SHA-256;
- ecological sector;
- intended MyZubster role;
- evidence class;
- whether it proves project activity;
- duplicate/canonical relationship where applicable.
