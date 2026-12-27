# Agent Handoff Protocol — Muse (reviewer) ↔ Copilot (executor)

GitHub is the shared queue. Issues are the task contract, PRs are the work product, PR comments are the re-instruction channel, and labels are the state machine. Nothing important lives only in chat.

## State machine (labels)

| Label | Meaning | Set by |
|---|---|---|
| `agent-task` | Issue written in agent-task format | Muse |
| `copilot-ready` | Unambiguous, executable, no open product decisions | Muse / the repository owner |
| `copilot-working` | Copilot has been assigned / started | the repository owner |
| `needs-review` | PR open, CI finished, awaiting Muse review | Copilot / the repository owner |
| `changes-requested` | Muse posted blocking findings | Muse |
| `approved-by-reviewer` | Muse verified criteria + CI; ready for the repository owner to merge | Muse |
| `blocked` | Needs a decision or external fix; blocker stated in a comment | Anyone |

## Muse review format (one consolidated PR comment per pass)

```markdown
## Muse review — pass N

**Verdict:** Changes requested | Approved pending the repository owner merge
**CI:** Green | Failing: <check names> | Not run
**Scope check:** Matches issue #… | Scope creep: <details>

### Acceptance criteria
| Criterion | Status | Evidence |
|---|---|---|
| … | ✅ / ❌ / ⚠️ unverified | file/test/manual check |

### Blocking findings
1. `path/to/file:line` — Problem. Why it matters. Required fix.

### Non-blocking suggestions
- …

### Re-instruction for Copilot
<!-- Only if changes requested. Numbered, self-contained, executable without chat context. -->
1. …
2. …
When done, reply listing each numbered item as Fixed (commit/file) or Not fixed (reason), and re-run: <commands>.
```

Rules for Muse reviews:

- Verify, do not trust: read the diff, check CI status, and confirm each acceptance criterion against code/tests/screenshots. Mark anything you could not verify as ⚠️ unverified, never as passed.
- Every blocking finding needs a file/line reference, the concrete failure mode, and the required fix. No vague "improve this."
- Separate blocking from non-blocking. Copilot must fix blocking items; suggestions are the repository owner's call.
- On re-review, check the new commits against the previous findings first, then scan for regressions in touched areas. Do not re-litigate settled points.
- Never approve your own suggested code without the same verification standard.

## Copilot re-instruction rules

- Re-instructions are numbered and self-contained: a fresh agent with only the issue + PR should be able to execute them.
- Each item states the desired behaviour, not just the defect. Example: "Duplicate guesses must show 'Already guessed' and must not consume an attempt or deblur the image further," not "fix duplicates."
- Always end with the verification commands/scenarios to re-run and the reply format expected.

## Cadence

- Muse checks for `needs-review` PRs when the repository owner asks, or on an agreed scheduled check. Polling is not real-time; a PR may wait between checks.
- One issue in flight per area of the codebase where possible, to avoid merge conflicts between agent PRs.
- the repository owner merges. If Muse and Copilot disagree after two passes, the repository owner decides and the decision is recorded on the issue.
