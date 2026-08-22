# Why the New Permaculture Section Matters in MyZubster

Today MyZubster gained something more important than a new folder of images.

We added a structured **Permaculture visual catalog** that connects ecological references to the wider MyZubster evidence model.

At first glance, the new batch looks like a collection of images about permaculture, biodiversity, soil regeneration, agroforestry, companion planting and circular economy.

But the goal is not to build a decorative gallery.

The goal is to turn visual material into **structured ecological knowledge** that can later connect to observations, measurements, MRV and verifiable project records.

## From image gallery to ecological knowledge graph

The new catalog introduces a simple relationship:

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

That distinction changes how we treat every image in the project.

An image is no longer just "a photo about agriculture".

It can represent a specific role in the ecosystem: soil cover, plant guild design, biodiversity, orchard management, agroforestry, regenerative case studies or circular resource flows.

## The first functional sectors

The initial catalog maps the new visual batch into several MyZubster sectors.

### Permaculture Design

`agricoltura-permacultura.jpg` and `giardino-biodiversita-permacultura.jpg` are high-level references for whole-system ecological planning and biodiversity-oriented garden design.

Their role is to help define how a future MyZubster Garden Node could be understood as an ecosystem rather than as a collection of isolated plants.

### Plant Guilds and Polyculture

`tree-guild-permacultura.jpg`, `consociazioni-policolture-guilds.jpg` and `companion-planting-tabella-consociazioni.jpg` represent relationships between species.

They can become knowledge-base references for questions such as:

- which plants can coexist;
- how multi-species planting can be represented;
- how a tree guild can be modeled around a central woody plant;
- how companion-planting rules could eventually become machine-readable recommendations.

### Soil and Regeneration

`suolo-pacciamatura-agricoltura-rigenerativa.jpg` and `foglie-biodiversita-suolo.jpg` are connected to soil protection, mulching, decomposition, organic matter and soil habitat.

This sector is especially interesting for MyZubster because visual observations can later be connected to measurable properties such as moisture, temperature, soil cover or other environmental indicators.

### Tree and Orchard Management

`calce-bianca-tronchi-alberi.jpg` is catalogued as an external practice reference for tree and orchard management.

The important point is not to say that MyZubster performed the practice. The image provides a reference pattern that can be documented, compared or discussed inside a Garden Node.

### Agroforestry and Biodiversity

`maya-forest-garden-biodiversita.jpg` is treated as a forest-garden and biodiversity reference.

Its role is to illustrate stratified vegetation and long-lived polyculture design — useful concepts for future habitat and garden modeling.

### Regenerative Case Studies

`sekem-egitto-agricoltura-sostenibile.jpg` is explicitly catalogued as an **external comparative case**.

It must never be presented as a MyZubster pilot, partnership or field activity unless separate evidence establishes such a relationship.

### Circular Economy

`economia-circolare.jpg` acts as a bridge between permaculture and the wider circular-economy side of MyZubster.

The underlying idea is that gardens are not isolated from resource flows: biomass, organic matter, water, reuse and waste reduction can eventually become part of the same observable system.

## The most important change: evidence classes

The catalog now separates four different states:

```text
EVIDENCE
OBSERVATION
REFERENCE
CONCEPT
```

**EVIDENCE** means direct and attributable documentation of MyZubster project activity.

**OBSERVATION** means a real-world observation that is relevant to the project but does not prove that MyZubster performed an intervention.

**REFERENCE** means educational, scientific, comparative or external-case material.

**CONCEPT** means a representation of a proposed design, workflow or future state.

The current permaculture batch is catalogued as `REFERENCE` unless separate provenance proves otherwise.

That may sound conservative, but it is an important architectural decision.

A picture of a forest garden should not automatically become a claim that MyZubster built that forest garden.

A picture of sustainable agriculture in Egypt should not become evidence of a MyZubster partnership.

A visual about circular economy should not become evidence that a measured circular-economy result has already been achieved.

Story, reference, observation and proof need to remain separate.

## Why this matters for MRV

This structure also creates a natural path toward MRV — Measurement, Reporting and Verification.

Imagine a future MyZubster Garden Node containing:

```text
site
  ↓
plants / guild
  ↓
soil observation
  ↓
photo
  ↓
sensor measurement
  ↓
timestamp + location
  ↓
methodology
  ↓
verified record
```

The visual catalog gives us the vocabulary for the first half of that chain.

Later, real observations can be attached to the same ecological sectors and promoted from `REFERENCE` or `OBSERVATION` into actual `EVIDENCE` only when their provenance is sufficient.

## GitHub becomes part of the evidence layer

The catalog is stored directly in the MyZubster visual repository.

Each future asset is expected to record at least:

- source / provenance;
- import date;
- SHA-256;
- ecological sector;
- intended MyZubster role;
- evidence class;
- whether it proves project activity;
- canonical / duplicate relationship when applicable.

We already identified two exact duplicate pairs in the source batch and keep only one canonical asset while preserving provenance information for the duplicates.

That might look like a small implementation detail, but it is part of the same philosophy: **the repository should tell us what an asset is, where it came from and what we are allowed to claim from it.**

## Why the Permaculture section is strategically important

The addition gives MyZubster a clearer ecological model for the Plants and Gardens side of the ecosystem.

Instead of treating a garden as a pin on a map, it can eventually become a structured node containing relationships between:

```text
plants
soil
biodiversity
water
organic matter
management practices
observations
measurements
evidence
```

And that can connect naturally to other MyZubster components:

```text
Permaculture
     ↓
Garden / Site
     ↓
Plant Guild
     ↓
Soil + Biodiversity
     ↓
Observation
     ↓
Measurement / MRV
     ↓
Evidence
     ↓
MyZubster Map
     ↓
GitHub history
```

This is why the new section matters more than the 11 unique images themselves.

We are defining a method for turning ecological visual material into **documented knowledge**, and later — when proper provenance and measurements exist — into **verifiable evidence**.

## What comes next

The next step is to keep building the catalog around real MyZubster Garden Nodes.

That means connecting ecological references to actual site observations, species records, photos, timestamps, sensor data and reproducible evidence trails.

The long-term goal is not to claim more than the project can prove.

It is to make the transition from:

```text
reference → observation → measurement → evidence
```

explicit, inspectable and reusable.

That is the direction the MyZubster Permaculture layer is now taking.

---

Repository: https://github.com/MyZubster-Ecosystem/MyZubster-Visual

Visual catalog: `docs/permaculture/CATALOG.md`

Metadata: `metadata/permaculture-assets.yaml`
