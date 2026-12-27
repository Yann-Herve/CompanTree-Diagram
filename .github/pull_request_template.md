## Linked issue

<!-- e.g. Closes #123, or Part of #123 if acceptance criteria remain open -->

## What changed

<!-- Plain-language summary. List any files touched outside the issue's likely target files and why. -->

## Acceptance criteria evidence

<!-- Copy each criterion from the issue and state how it was verified. Do not just tick boxes. -->

- [ ] Criterion: … — Evidence: …

## Verification run

<!-- Exact commands and results. If a check could not be run, say so and why. -->

- [ ] Tests:
- [ ] Build / typecheck / lint:
- [ ] Manual scenarios:

## Visual verification

<!-- Required for UI-affecting changes. Attach before/after screenshots of your branch
     (not the live site) at desktop and mobile (~360px) widths for each affected state,
     and list viewport sizes + scenarios. If you could not render/screenshot the app,
     write "Not visually verified — no browser/screenshot tooling available" and list the
     exact manual steps/states the reviewer must check. Do not tick visual criteria you
     did not actually look at. For non-UI changes, write "No UI change." -->

- [ ] Screenshots attached (before/after, desktop + mobile), or "Not visually verified" stated with reviewer steps
- Viewports / scenarios checked:

## Risks and follow-ups

<!-- Known limitations, data sources used, migrations/storage changes, anything intentionally left out. -->

## Reviewer checklist (Muse)

- [ ] Diff matches issue scope; no unrelated refactors
- [ ] Every acceptance criterion has evidence
- [ ] CI is green, or failures are explained and unrelated
- [ ] Game-state, timezone, and dataset behaviour checked where relevant
- [ ] Accessibility and mobile layout checked where relevant
