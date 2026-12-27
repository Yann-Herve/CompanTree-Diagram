# Data model

Event-sourced: **entities** with lifespans + **events** connecting them.
Not static nodes with parent pointers — mergers (A+B->C), spin-offs, and
brand-vs-company distinctions break parent-pointer models.

## Entity
- `id`: stable slug, never reused
- `name`, `aliases[]` (with date ranges)
- `kind`: company | brand | division | holding | project (e.g. Meshtastic)
- `industries[]`, `segments[]` (e.g. lmr, cad-rms, video-evidence, aviation,
  marine, amateur, cb, military)
- `founded`, `dissolved` (+ precision)
- `hq_country`
- `identifiers`: wikidata, cik, lei, ticker
- `summary`, `sources[]`
- optional `lane_hint` for layout

## Event
- `id`, `type`, `date`, `date_precision`: day | month | year | circa
- `participants[]` with roles, `result_entity` where applicable
- `deal_value_usd`, `stake_percent` where known
- `description`
- `sources[]`: title, url, kind (sec-filing | company | regulator | news |
  reference)
- `confidence`: verified | reported | disputed

## Event types
founded, renamed, ipo, went-private, acquisition (with `target_continues`
flag), merger, spin-off/split, divestiture, bankruptcy,
emerged-from-bankruptcy, liquidation, dissolved/defunct, joint-venture,
stake. Bankruptcy is not death; liquidation is separate.

## Context markers
Spectrum/regulatory events (800 MHz rebanding, FirstNet/700 MHz, T-Band,
narrowbanding) are timeline annotations, not entities. Carriers live in a
future telecom tree, cross-linked.

## Validation (CI)
Schema check, referential integrity, date sanity (no events outside entity
lifespans without explanation), source presence, duplicate detection.
