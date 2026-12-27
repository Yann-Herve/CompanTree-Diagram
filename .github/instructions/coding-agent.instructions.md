---
applyTo: "**"
excludeAgent: "code-review"
---

# Coding-agent execution rules

These rules apply to the Copilot coding agent implementing an issue. They are excluded from Copilot code review.

- Treat the linked issue as the contract: goal, acceptance criteria, in/out scope, constraints, verification.
- Before coding, re-read `.github/copilot-instructions.md` and the issue. If they conflict, the issue's explicit constraints win for that PR; note the conflict in the PR description.
- Plan the smallest diff first. Prefer existing patterns, components, and utilities in the repo over new abstractions.
- Do not change the daily answer selection, reset timezone, track dataset values, or persisted-state schema unless the issue explicitly requires it.
- If blocked by ambiguity, a missing decision, or a failing pre-existing check you cannot fix within scope, comment on the issue/PR with: what you tried, the exact blocker, and the decision or help needed. Do not silently work around it.
- When responding to a Muse re-instruction comment, address every numbered finding. In your reply, list each finding as Fixed (with commit/file reference) or Not fixed (with reason). Do not resolve review threads you have not addressed.
- Run verification before marking the PR ready. Report commands and results honestly, including failures.
- For UI-affecting changes, follow the visual verification rules in `.github/copilot-instructions.md`: render your branch, attach before/after desktop and mobile screenshots for each affected state, or explicitly state "Not visually verified" with the manual steps the reviewer must run. Code reading and a green build do not count as looking at the site.
- Keep commits focused and messages descriptive. No force-push over reviewer-visible history unless the repository owner asks.
