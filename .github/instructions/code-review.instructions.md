---
applyTo: "**"
excludeAgent: "coding-agent"
---

# Code-review rules

These rules apply to Copilot code review only. They are excluded from the Copilot coding agent. Muse is the primary reviewer/checker in this repo's handoff loop; Copilot review, if enabled, is a second pass.

Review for, in priority order:

1. **Correctness:** game state transitions, guess counting, win/loss handling, daily date selection and timezone, archive vs today isolation.
2. **Data accuracy:** any track dataset change without a cited source is a blocking finding. Check year, cup, game, and platform semantics.
3. **Acceptance criteria:** flag any criterion in the linked issue that the diff does not satisfy or the PR description does not evidence.
4. **Scope creep:** unrelated refactors, dependency changes, or visual redesigns not requested by the issue.
5. **Accessibility:** color-only feedback, non-semantic clickable elements, missing labels, keyboard traps in autocomplete, focus management after guess submission.
6. **Persistence safety:** unversioned saved-state changes, crash risk on old/corrupted saved data, state leaking between puzzle dates.
7. **Tests/CI:** missing tests for logic changes, claimed verification that does not match CI results.

Do not nitpick style that the repo's formatter/linter already governs. Every finding should name the file, the problem, and a concrete suggested fix. Distinguish blocking findings from suggestions.
