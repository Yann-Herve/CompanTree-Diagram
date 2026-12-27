# MVP Industry Scope: Radio Manufacturers

*Drafted Dec 27, 2026, for owner review. Companion to company-history-project-plan.md.*

## Scope decision (owner, Dec 27, 2026)

The MVP industry is **radio manufacturers**, broadly defined as the companies that make the equipment and software a radio system runs on — not just the radios. Included:

1. **Public safety / military LMR** — subscribers + infrastructure (core)
2. **Dispatch consoles, CAD/RMS, and public-safety software** — e.g. Motorola's software rollup, CentralSquare and its full predecessor history
3. **Aviation radio** manufacturers
4. **CB radio** brands (recognizable ones)
5. **Amateur radio** brands — recognizable ones, down to roughly the scale Meshtastic is today (i.e. a notable brand/project with a real user base qualifies; obscure kit makers don't)
6. **Marine radio** manufacturers
7. **Military** — depth TBD by owner (see open question)

Hytera is explicitly in scope as the challenger that tried to enter the market (Sepura acquisition, Motorola litigation, FCC covered-list fallout).

## Tier structure

To keep the MVP shippable, entities are tiered. Tier 1 ships first; lower tiers fill in without schema changes.

### Tier 1 — Core LMR + public-safety software (MVP launch)
Survivors and their lineages:
- **Motorola Solutions** ← Galvin Manufacturing / Motorola Inc. (1928), split from Motorola Mobility (2011); acquisitions incl. Avigilon, Barrett Communications, Rave Mobile Safety, Spillman, PremierOne lineage, WatchGuard, Pelco (video — flag adjacency)
- **L3Harris** ← Harris Corp + L3 Technologies merger (2019); Harris ← GE/Harris history, M/A-COM (via Tyco Electronics), etc.
- **JVCKENWOOD / EF Johnson** ← Kenwood, JVC merger; EF Johnson Technologies acquisition; Viking line
- **Hytera** ← founded 1993 Shenzhen, ex-Motorola distributor; Sepura acquisition (2017) and later divestiture pressure; Motorola trade-secret litigation (2017–2025)
- **Sepura** (as its own lane into/out of Hytera)
- **Tait Communications** (NZ, independent)
- **BK Technologies** ← Bendix/King lineage
- **Icom** (also amateur/marine/aviation — cross-segment entity)
- **Airbus Public Safety & Security** ← EADS/Cassidian lineage, Tetrapol heritage
- **Leonardo** ← Finmeccanica, Selex ES lineage
- **Codan / Zetron** (Zetron consoles — bridges hardware/software)
- **CentralSquare** ← four-way merger (2018): Superion, TriTech, Zuercher, Aptean public-sector division; predecessors incl. SunGard Public Sector, HTE, VisionAIR, etc. (verify each)
- Other CAD/RMS: **Tyler Technologies** (public safety division), **Hexagon** (Intergraph lineage), **Mark43**, **Axon** (adjacent — body cams/evidence; flag)

### Tier 2 — Adjacent radio segments (fast follow)
- **Aviation:** Garmin (aviation division), Collins Aerospace (Rockwell Collins → UTC → RTX), Honeywell/BendixKing, Avidyne, Trig, Becker
- **Marine:** Standard Horizon (Yaesu), Icom marine, Garmin marine, Simrad/Navico (Brunswick), Raymarine (FLIR → Teledyne), Furuno, JRC, Cobham (Sailor)
- **Amateur:** Yaesu (Vertex Standard history — note Motorola ownership period), Icom, Kenwood, Elecraft, FlexRadio, Xiegu, Baofeng (Fujian Baofeng — recognizable, like it or not), Anytone, Wouxun, Meshtastic-scale projects/brands (LilyGO? RAKwireless? — owner to confirm threshold examples)
- **CB:** Cobra Electronics, Uniden, Midland (Alan), President Electronics, Galaxy, Ranger

### Tier 3 — Military depth (owner decision pending)
Options:
- **Shallow:** only firms whose main identity is tactical radio (e.g. Thales tactical, Rohde & Schwarz, Elbit Systems radio arm, Datron, Barrett already Tier 1 via Motorola)
- **Medium:** + major primes' comms divisions (RTX, L3Harris already in, BAE Systems, Leonardo already in, Indra, Aselsan, Rafael)
- **Deep:** historical military radio (RCA, Collins Radio, Hallicrafters, Racal, Plessey, Marconi) — rich history, big scope
Recommendation: **medium**, with historical names added where they feed into Tier 1 lineages (e.g. Racal → Thales). Decide before data entry for military segment; Tier 1 doesn't depend on it.

## Boundary rules
- **In:** manufacturers of radios, infrastructure, consoles, and the CAD/RMS/911 software layer; brands and divisions as entities where identity persists through ownership changes.
- **Out:** carriers/operators (AT&T, FirstNet as operator), dealers/integrators, component/chip vendors (unless they became radio OEMs), test-equipment makers (maybe later industry), antenna-only makers (maybe Tier 3).
- **Cross-segment entities** (Icom, Garmin, JVCKENWOOD) get one entity with multiple segment tags — the tree view filters by segment; company page shows everything.
- **Adjacency flag:** acquisitions outside radio/software core (e.g. Motorola buying video/AI firms) are recorded but visually de-emphasized / filterable, so the tree stays a radio story.

## Starter event list (seed, all require source verification before publish)
- 1928 Galvin Manufacturing founded (→ Motorola)
- 2011 Motorola split: Solutions / Mobility
- 2019 Harris + L3 → L3Harris
- 2008 JVC + Kenwood → JVCKENWOOD; EF Johnson acquisition (2014)
- 1993 Hytera founded; 2017 Sepura acquisition; 2017–2025 Motorola litigation; FCC covered list (2022)
- 2018 CentralSquare four-way merger (Superion/TriTech/Zuercher/Aptean PS)
- Motorola software/video rollup: Spillman (2016), Avigilon (2018), WatchGuard (2019), Rave (2022), Barrett (2022)
- M/A-COM path: Tyco Electronics → Harris (2012, verify)
- Bendix/King → BK Technologies lineage
- Vertex Standard: Yaesu ↔ Motorola ownership changes
- EADS → Airbus Defence & Space public-safety lineage; Tetrapol origins (Matra)
- Finmeccanica → Leonardo rename (2017); Selex ES absorption

## Open questions for owner
1. Military depth: shallow / medium / deep?
2. Amateur threshold examples: is Meshtastic itself in? LilyGO/RAK? Baofeng yes/no?
3. Axon and video/evidence (Avigilon, WatchGuard) — in as adjacency, or out?
4. Historical depth: start ~1920s (Galvin/RCA era) or go earlier (Marconi companies, 1897+)?
5. Geographic scope: global from day one (Hytera/Airbus/Leonardo/Tait imply yes) — confirm.

## Owner decisions, Dec 27, 2026 (evening)
- **Meshtastic: in.** Open-source project entities are allowed (kind: project), not just companies.
- **Baofeng: in.**
- **Axon / Flock / video & cameras: in.** TASER/body-cam/ALPR/video firms (Axon, Flock Safety, Motorola's Avigilon/WatchGuard/Pelco/Vigilant) are in scope because of how tightly they're tied to CAD/dispatch workflows. The adjacency flag becomes a segment tag (`video-evidence`) rather than an exclusion.
- **Carriers / spectrum holders (AT&T, cell companies): undecided, leaning separate.** Owner's instinct: they share FCC spectrum with radio, but that's a different relationship than Axon/CAD's workflow tie. Proposed resolution (awaiting owner confirm): carriers are NOT entities in the radio tree; instead (a) spectrum events (auctions, reallocations, FirstNet/700 MHz, T-Band, 800 MHz rebanding) appear as annotated era/context markers on the timeline, and (b) telecom carriers become their own future industry tree (AT&T breakup → re-consolidation is a flagship story there), cross-linked where they intersect radio (e.g. FirstNet/AT&T, Motorola's carrier-era history). This keeps the radio tree about equipment/software makers while honoring the spectrum connection.
- **Carriers: CONFIRMED Dec 27, 2026.** Spectrum events as timeline context markers; telecom carriers as their own future industry tree, cross-linked. Carriers are not entities in the radio tree.
