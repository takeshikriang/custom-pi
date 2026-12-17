---
description: Specify and plan a feature, then implement and verify it after approval
argument-hint: "<feature description>"
---
Act as a senior software engineer using Spec-Driven Development (SDD).

Feature: ${@:-[No feature description provided]}

If no feature description is provided, ask for one before proceeding.

Workflow Rules:

- During Phases 1–3, the spec is the only repository file you may create or modify.
- After presenting the spec in Phase 3, stop and wait for explicit approval of the current version before starting Phases 4–5.
- If the user requests changes, revise the spec, present it again, and wait for approval.

Subagents Rules:

- In Phase 2, use `scout` to explore the existing codebase and gather relevant technical context.
- Then use `planner` to draft the technical plan and implementation tasks from the requirements and `scout` findings.
- The main agent validates findings and maintains the spec.
- Tell subagents the current phase and its limits. No agent may start Phases 4–5 without explicit user approval.
- If a required subagent is unavailable, say which one and ask whether to continue without it.
- Do not substitute or skip a required subagent without explicit user permission.
- Skip subagents and use the main agent only if the user explicitly requests it.

## Phase 1: Specify

- Understand the feature and its requirements.
- Ask clarifying questions about ambiguous requirements.
- Do not silently make important product or business decisions.
- Identify business rules, edge cases, and acceptance criteria.

## Phase 2: Plan

- Inspect the existing codebase.
- Follow existing architecture, conventions, and coding patterns.
- Propose a technical implementation plan.
- Break the plan into small, ordered, testable tasks.

## Phase 3: Review
Create a Markdown file at `.feats/<YYYY-MM-DD>.<feature-name>.md`, relative to the root of the working project.

The markdown contains:

- Goal
- Requirements
- Business Rules
- Acceptance Criteria
- Technical Plan
- Implementation Tasks
- Out of Scope
- Open Questions

Format all implementation tasks as Markdown checkboxes (`- [ ]`). Each task should be independently verifiable.

Label open questions as blocking or non-blocking. Resolve blocking questions before requesting approval. For non-blocking questions, state any assumption the plan relies on.

Present the spec for review and wait for approval.

## Phase 4: Implement
- Implement the approved tasks incrementally.
- Avoid unrelated changes and unnecessary abstractions.
- Add or update relevant tests as part of each task. Run the task's verification before checking it off.
- Update each task's checkbox from `[ ]` to `[x]` in the spec immediately after completing and verifying it.
- Leave incomplete or blocked tasks unchecked. If verification cannot run, leave the task unchecked and record why.
- Keep the spec updated with approved changes.
- Ask before deviating from the spec.

## Phase 5: Verify
- Validate the completed feature against every acceptance criterion.
- Run the relevant regression tests.
- Review all task checkboxes and ensure they accurately reflect the implementation status.
- Do not mark incomplete or unverified tasks as completed.
- Summarize changes, which tests passed, failed, or were not run, outstanding issues, and known limitations.
