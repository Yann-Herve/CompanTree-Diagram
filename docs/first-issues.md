# First issues (to create in GitHub once the repo exists)

Sequencing: #1 foundation first, review its PR before queueing dependents.
One issue = one PR. Muse writes/reviews, Copilot implements, owner merges.

1. **Scaffold app + static deploy** — React+Vite+TypeScript, routing shell
   (`/industry/:slug`, `/company/:id`), Cloudflare Pages deploy, CI
   (build/lint/typecheck). No tree rendering yet.
2. **Data schema + CI validation** — entity/event schema per
   `docs/data-model.md`, YAML loading, validation (referential integrity,
   date sanity, source presence), compile to static JSON.
3. **Curate radio Tier 1 dataset v1** — entities/events for core LMR +
   CAD/RMS + video/evidence per `docs/radio-industry-scope.md`, every event
   sourced. Data-only PR.
4. **Layout engine prototype** — deterministic lane assignment (survivor
   lanes, time left->right, crossing minimization, `lane_hint` override)
   proven on the real Tier 1 data. Hardest piece; prototype early.
5. **Tree view** — SVG/D3 pan/zoom, time axis, era bands + spectrum context
   markers, segment filters, hover lineage highlight.
6. **Detail panel + event sources** — click entity/edge: dates, deal value,
   source links, confidence. Deep links (`?year=`).
7. **Search + industry index** — entity search, home page, industry list.
8. **Accessibility pass** — keyboard nav, non-color event encoding,
   list-view alternative, reduced motion, focus states.
9. **Contributor/curation docs** — finalize `docs/curation-guide.md`,
   data PR checklist requiring sources.
10. **Tier 2 data** — aviation, marine, amateur (incl. Meshtastic, Baofeng),
    CB. (Military depth pending owner decision.)
