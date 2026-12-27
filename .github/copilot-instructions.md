# Copilot instructions — CompanTree Diagram

## Project
Visual company-history tree website. MVP: radio manufacturers
(see `docs/radio-industry-scope.md`). Full plan: `docs/project-plan.md`.
Data model: `docs/data-model.md`. Curation rules: `docs/curation-guide.md`.

## Stack (planned)
React + Vite + TypeScript + D3. Data: YAML under `data/industries/<slug>/`,
validated in CI, compiled to static JSON. Static deploy (Cloudflare Pages).

## Rules
- One issue = one PR. Stay inside the issue's scope in/out.
- Data changes: every event needs >=1 source; `verified` needs a primary or
  authoritative source (SEC filing, company release, regulator). Record date
  precision honestly (day|month|year|circa); never invent a day.
- Entity IDs are stable slugs, never reused. Renames are events, not new
  entities, unless legally a new entity.
- Do not copy Wikipedia prose (CC BY-SA); facts with sources are fine.
  Logos are trademarks: text wordmarks / nominative use only unless cleared.
- Carriers/spectrum holders are NOT entities in the radio tree; spectrum
  events are timeline context markers. Telecom is a future separate tree.

## Verification
Run build, lint, typecheck, and data validation before requesting review.
State exactly what passed/failed; if a tool is missing from dependencies,
say so instead of claiming it ran.

## Visual verification (UI-affecting changes)
Code reading and a passing build are not visual verification, and the live
site shows the deployed build, not your branch. Render the branch
(`npm run dev` or build + preview), use headless browser/screenshot tooling
if available, and attach before/after screenshots at desktop and mobile
(~360px) for each affected state. Check clipping/below-fold content, label
consistency, non-color-only event encoding, and readability. If screenshot
tooling is unavailable, write "Not visually verified — no browser/screenshot
tooling available", list the exact manual steps/states for the reviewer, and
do not tick visual criteria as verified.
