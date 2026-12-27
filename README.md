# CompanTree Diagram

A highly visual, navigable website showing company histories as tree diagrams:
mergers, splits/spin-offs, acquisitions, and bankruptcies, organized by industry.

**MVP industry:** radio manufacturers — public safety/military, subscriber +
infrastructure, dispatch consoles/CAD/RMS/public-safety software, video/evidence
(Axon, Flock), aviation, marine, CB, and recognizable amateur brands down to
Meshtastic's scale. Rail manufacturers are industry #2; telecom carriers get
their own future tree (spectrum events appear as timeline context markers here).

## Status
Planning / repo seed. Private repo. Military depth is an owner decision still open. See `docs/project-plan.md` and
`docs/radio-industry-scope.md`.

## Planned stack
React + Vite + TypeScript + D3. Data as validated YAML in-repo
(`data/industries/<slug>/`), compiled to static JSON. Static deploy
(Cloudflare Pages). No backend until static data stops scaling.

## Data principles
- Event-sourced model: entities with lifespans + sourced events, not static
  parent pointers. See `docs/data-model.md`.
- Every event carries at least one source; `verified` requires a primary or
  authoritative source. SEC EDGAR is the verification layer, Wikidata the
  discovery layer. Never publish raw scraped data unverified.
- Never fake date precision: day/month/year/circa is recorded explicitly.

## Workflow
GitHub-native agent handoff: Muse writes structured issues and reviews PRs,
Copilot implements one issue per PR, owner is final approver/merger.
See `docs/agent-handoff.md`.
