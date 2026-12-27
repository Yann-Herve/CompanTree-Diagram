# Company History Trees — Project Plan

*Drafted Dec 27, 2026. Working title only — name TBD.*

A highly visual, navigable website showing how industries consolidated: which companies merged, were acquired, split/spun off, went bankrupt, or disappeared — as flowing tree diagrams in the style of UsefulCharts' music/movie industry consolidation charts, but interactive, sourced, and scalable from a few curated industries to most companies.

## 1. Vision and positioning

- **The product is curation + visualization, not a raw database.** A tree of every merger ever is a hairball; a tree showing how a handful of survivors absorbed 50–100 years of an industry is a story.
- **Lineage view is the hero:** time flows left → right (past → present), lanes converge into today's surviving companies. This is the UsefulCharts framing and the most compelling one.
- **Every fact is sourced.** Click any merger/acquisition/bankruptcy edge and see date, deal value (if known), and source links (SEC filing, reputable article, Wikidata). Trust is the differentiator vs. a pretty poster.
- **Scale path:** curated industries first (hand/AI-assisted, verified), then semi-automated ingestion for breadth. "Most companies" is the endgame, reached industry by industry — each new industry is a data contribution, not a rewrite.

## 2. Scope strategy (phased)

### Phase 0 — Foundations (before content)
- Data schema + validation tooling (see §4). This is the make-or-break decision; get it right before entering data.
- Repo setup with the same GitHub-native handoff loop as Mario Kartdle: structured issues, Copilot implements via PRs, Muse reviews, owner merges.
- Static site deploy (Cloudflare Pages, like mariokartdle.com).

### Phase 1 — MVP: one industry, beautifully
- Pick ONE industry with a great consolidation story and manageable size (~30–80 entities). Candidates:
  - **Music labels** (proven interest via UsefulCharts; but they already did it — differentiation must be interactivity/sources)
  - **Film/TV studios** (same caveat)
  - **Telecom** (AT&T breakup → re-consolidation is a perfect tree story, and personally relevant)
  - **Airlines** (many mergers + bankruptcies; dramatic)
  - **Banks** (huge, maybe too big for MVP)
  - **Oil & gas** (Standard Oil breakup → ExxonMobil etc.)
  - **Railroads** (classic consolidation, well documented)
  - **Video games** (publishers/studios; audience overlap with Mario Kartdle)
- Features: pan/zoom tree, time axis, click entity → detail panel (lifespan, events, sources), click event → deal details, search, filter by event type, shareable URL per industry/entity.
- Data hand-curated in-repo as versioned JSON/YAML, validated in CI.

### Phase 2 — More industries + polish
- Add 3–6 industries using the same schema/pipeline. Each is mostly a data PR.
- Industry index/home page organized by sector (GICS-style categories, as originally envisioned from stock sectors).
- Visual upgrades: lane width scaled by revenue/market cap at time, logos, era annotations ("Telecom Act of 1996"), minimap, timeline scrubber ("show industry as of year X").
- Company pages: full event timeline for one company across industries.

### Phase 3 — Scale toward "most companies"
- Semi-automated ingestion pipelines (Wikidata SPARQL, SEC EDGAR) that propose candidate entities/events into a review queue; human/AI verification before publish. Never publish raw scraped data unverified.
- Cross-industry conglomerates (GE, Berkshire, Disney) handled via multi-industry entity membership.
- Public contributions via GitHub PRs with schema validation + source requirement in CI.
- Possible backend (Postgres) only when static JSON stops scaling (thousands of entities is still fine statically; tens of thousands with search may justify an API).

## 3. Data sources

| Source | Strengths | Limits | Role |
|---|---|---|---|
| **Wikidata** | Free, structured, SPARQL-queryable; has merged-into (P7888), separated-from (P807), replaces/replaced-by (P1365/P1366), parent/owner, inception/dissolution dates, industry | Incomplete, inconsistent modeling, dates often missing | Seed candidate entities/events; cross-check |
| **SEC EDGAR** | Authoritative for US public companies; free APIs (submissions, XBRL company facts, full-text search since 2001); 8-Ks announce mergers/acquisitions/bankruptcies; former names + SIC codes | US public companies only; prose, not structured events; nothing pre-EDGAR era in full text | Verification + primary source links; financials for lane scaling |
| **Wikipedia** | Narrative history, infobox predecessor/successor, references | Unstructured; variable quality | Curation research starting point |
| **GLEIF (LEI database)** | Legal entity identity + direct/ultimate parent relationships, global | Current ownership mainly, thin history | Entity resolution/identity at scale |
| **OpenCorporates** | Global company registry aggregation | API costs; registry data ≠ M&A history | Later-phase breadth |
| **News/archives** | Deal values, context, private companies | Paywalls, effort | Per-event sourcing for curated industries |

Key judgment: **SEC filings are the verification layer, not the discovery layer.** Discovery/curation comes from Wikidata + Wikipedia + domain knowledge; EDGAR (and reputable reporting) provides the citable proof attached to each event.

Licensing note: Wikidata is CC0; SEC data is public domain; Wikipedia text is CC BY-SA (facts are fine, don't copy prose wholesale). Company logos are trademarks — use nominatively/small, or use text wordmarks initially to avoid issues.

## 4. Data model (the critical design)

Do **not** model companies as static nodes with parent pointers. Model **entities with lifespans** plus **events**. This handles acquire → spin back out, bankruptcy → emerge, rename → rename back, partial stakes, etc.

### Entities
```yaml
- id: att-inc                 # stable slug, never reused
  name: AT&T Inc.
  aliases: [SBC Communications]  # with date ranges where known
  kind: company               # company | brand | division | holding
  industries: [telecom]
  founded: 1983               # year or full date; precision flag
  dissolved: null             # null = still exists
  hq_country: US
  identifiers: { wikidata: Q123, cik: "0000732717", lei: "...", ticker: T }
  summary: "One or two sentences, original writing."
  sources: [url, ...]
```
Brand vs. company distinction matters (e.g., Fiat the brand vs. Fiat S.p.A. the company) — `kind` captures it.

### Events (edges with provenance)
```yaml
- id: evt-2005-sbc-att
  type: acquisition           # see taxonomy below
  date: 2005-11-18
  date_precision: day         # day | month | year | circa
  participants:
    - { entity: sbc, role: acquirer }
    - { entity: att-corp, role: target }
  result_entity: att-inc      # when a new/renamed entity emerges
  deal_value_usd: 16000000000 # optional, with note if stock/cash mix
  stake_percent: 100          # partial acquisitions allowed
  description: "SBC acquired AT&T Corp. and took its name."
  sources:
    - { title: "...", url: "...", kind: sec-filing | news | wikidata | reference }
  confidence: verified         # verified | reported | disputed
```

### Event taxonomy
- `founded`, `renamed`, `ipo`, `went-private`
- `acquisition` (A absorbs B; B may continue as subsidiary/brand — flag `target_continues: true/false`)
- `merger` (A + B → C, new entity; distinct from acquisition)
- `spin-off` / `split` (A → A + B, or A → B + C)
- `divestiture` (A sells division D to B)
- `bankruptcy` (Chapter 11 filing; separate `emerged-from-bankruptcy`, `liquidation` — bankruptcy ≠ death)
- `dissolved` / `defunct`
- `joint-venture`, `stake` (minority investment, optional at scale)

### Rules
- Every event requires ≥1 source; `verified` requires a primary/authoritative source (SEC filing, court record, reputable outlet).
- Dates carry precision; never fake day-level precision.
- Entity IDs are forever; renames are events, not new entities (unless legally a new entity — then merger/succession event links them).
- Validation in CI: schema check, referential integrity, date sanity (no events after dissolution except liquidation), source presence, duplicate detection.

## 5. Visualization design

- **Layout:** horizontal time axis; each surviving company gets a lane; predecessor lanes flow in and merge. Deterministic layout algorithm from entity/event graph (lane assignment by survivor, ordering to minimize crossings). This layout engine is the hardest technical piece — prototype it early with real MVP data, not lorem ipsum.
- **Rendering:** SVG via D3 for crispness + accessibility, inside React. Pan/zoom (d3-zoom), click targets, keyboard navigation, reduced-motion support. Canvas only if entity counts per view exceed ~1–2k.
- **Styling:** editorial/poster quality — this is the brand. Strong typography, restrained palette per industry, era bands, annotations. Mobile: simplified vertical flow or guided tour mode (trees are desktop-first; don't pretend otherwise).
- **Interactions:** hover highlights lineage path; click opens detail panel; timeline scrubber filters to a year; search jumps to entity; deep links (`/industry/telecom`, `/company/att-inc`, `?year=1996`).
- **Accessibility:** non-color encodings for event types (icons/labels), text alternative list view of events, focus states. (Lessons from Mario Kartdle issue #8 apply.)

## 6. Tech stack

- **Frontend:** React + Vite + TypeScript (TypeScript matters here — schema-heavy data; Mario Kartdle is JS, this project justifies TS). D3 for layout/scales/zoom; no heavy chart framework.
- **Data:** YAML/JSON files in repo (`data/industries/<slug>/entities.yaml`, `events.yaml`), compiled at build time into static JSON. Zod (or JSON Schema) validation in CI.
- **Ingestion tooling (Phase 3):** Python or Node scripts under `tools/` for Wikidata SPARQL pulls and EDGAR lookups, outputting candidate files for review — never writing directly to published data.
- **Hosting:** Cloudflare Pages (static), custom domain when ready.
- **Workflow:** same GitHub-native loop — Muse writes structured issues/reviews, Copilot implements, owner merges. Data PRs require sources; CI validates schema.

## 7. Repo structure (proposed)

```
company-trees/            # name TBD
  data/
    industries/
      telecom/entities.yaml, events.yaml, meta.yaml
    schema/               # JSON Schema / Zod definitions
  src/
    components/           # TreeView, DetailPanel, Timeline, Search
    layout/               # lane assignment + edge routing engine
    pages/                # Home, Industry, Company
  tools/
    validate-data.*
    wikidata-pull.*
    edgar-lookup.*
  docs/
    data-model.md         # contributor guide: taxonomy, sourcing rules
    curation-guide.md     # how to add an industry
  .github/                # copilot instructions, issue template (reuse Mario Kartdle templates)
```

## 8. Risks and open questions

- **Layout engine complexity** — the tree must look designed, not auto-generated spaghetti. Mitigation: prototype with MVP industry data before building the full site; allow manual lane-order hints in data (`lane_hint`) for curated industries.
- **Data accuracy/reputation** — one visible error undermines trust. Mitigation: source-per-event rule, confidence flags, correction process.
- **Scope creep** — "most companies" is the vision, not the MVP. Mitigation: phase gates; one industry live before starting the second.
- **Name/domain** — needs choosing (check trademark/domain availability).
- **Monetization** (later, optional): poster/print sales like UsefulCharts, premium data/API, sponsorship. Decide nothing now; keep data licensing clean (CC0/CC BY for data) to preserve options.
- **Open decisions for owner:** MVP industry; name; TypeScript yes/no; how much financial scaling (lane width) matters for v1; public repo from day one (enables contributions) vs. private until launch.

## 9. First issues to create (when repo exists)

1. Scaffold React+Vite+TS app with routing and deploy pipeline.
2. Define data schema (entities/events) + CI validation.
3. Curate MVP industry dataset v1 (entities + events + sources).
4. Layout engine prototype: lanes, merges, splits from real data.
5. Tree view: pan/zoom, time axis, era bands.
6. Detail panel + event view with sources.
7. Search + deep links.
8. Home/industry index page.
9. Accessibility pass (keyboard, non-color encoding, list view).
10. Contributor/curation docs.
