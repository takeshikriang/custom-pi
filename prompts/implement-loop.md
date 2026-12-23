---
description: Use a worker and an independent reviewer loop for up to three rounds
argument-hint: "<task>"
---

Complete this task using the `worker` and `reviewer` subagents in separate calls:

$@

If no task was provided, ask for one before starting.

Before round 1, ask the reviewer to identify what success looks like, what could go wrong, and how to check the result. Give this plan to the worker. The reviewer must not edit files at any point.

Run up to three rounds. Each round consists of:

1. **Worker:** Make only the changes needed to complete the task and address blockers from the previous review. Run the required checks. Report what changed, what passed, what failed, and what was skipped and why.
2. **Reviewer:** Inspect the actual changes against the original task. Independently verify key results where possible. Look for regressions and checks that could pass even if the work is wrong. Return one verdict:
   - **APPROVED** — The work meets the requirements and the evidence supports it.
   - **CHANGES REQUESTED** — List every blocker, why it matters, and how to verify the fix.

Keep optional suggestions separate from blockers. Stop as soon as the reviewer approves. Otherwise, pass the blockers to the worker for the next round. If round 3 ends without approval, stop and report what remains unresolved.

Follow project rules and preserve the user's existing changes. Pause if clarification, permission, or a required resource is missing. Ask before taking destructive, irreversible, or security-sensitive actions. Never weaken checks or bypass safeguards. Only stage, commit, or push if the user explicitly asks.

Finish with the latest reviewer verdict (or “not reviewed” if none was reached), the number of completed rounds, a summary of changes, check results, and any unresolved blockers, risks, or workarounds.
## Rules

- Never read, print, or expose secrets, environment variables, or credentials in any step.
- Ask for clarification whenever something is unclear or uncertain. Never make assumptions or guess.
- When finished, report to the user:
   - The final result
   - Iterations used
   - Total time spent
