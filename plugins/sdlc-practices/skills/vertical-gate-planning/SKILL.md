---
name: vertical-gate-planning
description: >-
  This skill should be used when the user asks to "plan work across milestones",
  "write an implementation plan", "go from design to implementation",
  "turn the design into a roadmap", "split this into vertical slices",
  "replace horizontal phases with gates", "define measurable exit criteria",
  "update the acceptance scorecard", or "resume the gated plan". It also
  applies to "plan work", "persist the plan in the repo", "resume the implementation plan",
  or "continue where we left off" only when the context is a gated plan.
  It plans runnable end-to-end increments and tracks acceptance across sessions.
version: 0.6.0
---

# Vertical gate planning

Plan delivery around observable behavior. Make **Gate 1 runnable end to end**,
then add one independently verifiable capability per gate. Treat a gate as
an acceptance decision, not a task list, branch, architectural layer or
code review.

## 1. Establish one durable plan

Find the existing plan, use cases, reviewed design, tests and decision records.
Inspect the current behavior before proposing changes. Update the canonical
repository plan in place; if none exists, follow repository conventions or
start with the [plan template](references/plan-template.md).

Keep the live scorecard at the top of the plan. Link the plan from the
repository's decision log and link back to the rationale for important choices.
Use session notes, task trackers and chat only for temporary coordination.
Never make them the only source of approval, acceptance evidence or next steps.

Record the goal, scope, exclusions, baseline and unresolved decisions.
Trace the path through the architecture and name contracts, error behavior,
domain and security invariants. Pair each material risk with an early check,
mitigation and owner. For existing systems, justify what to reuse, adapt or
discard against observed behavior. For constrained resources, justify budgets
from a measured baseline or external limit and specify how to test them.

## 2. Slice by outcome, not by layer

Choose the smallest representative input that exercises a real entry point,
the required logic and integrations, and an observable result. Include setup,
wiring, error handling and verification in that gate. Keep later capabilities
out. Never schedule schema → backend → UI → tests as successive gates.
Use the [before-and-after examples](references/horizontal-vs-vertical-examples.md)
to repair a plan that defers integration.

For each gate, specify prerequisites, a demonstration and numbered pass/fail
checks. Give exact steps, expected outputs or thresholds, side effects and
evidence to capture. Include a representative real scenario, a boundary or
failure case, applicable invariants and regression checks covering the baseline
and earlier gates. Use safe, representative fixtures and the actual delivery
path. Do not accept mock-only results, a clean build or “code complete” as
proof of a working increment.

## 3. Obtain approval before implementation

Present the plan path, proposed gates, trade-offs, open questions and initial
**0/N gates accepted** scorecard. Stop for explicit approval before coding
or dispatching implementation. Record approval against the agreed plan.
Return material changes to scope, contracts, gate order or exit criteria for
approval; never relax a failing check to claim progress.

## 4. Execute only the active gate

Start with the earliest unaccepted gate. Use [sdlc-practices](../sdlc-practices/SKILL.md)
to break it into work packages, review changes and integrate them. Parallelize
only independent packages with agreed contracts and disjoint write scopes.
Assign exactly one writer per file, including shared wiring, tests and the
plan. Sequence dependencies and overlapping edits. Do not start a later gate
to keep workers busy.

Run the agreed demonstration and regression checks against the integrated
result. Record the revision, reproducible steps, actual results and durable
evidence. Update check counts, gate state, accepted total and the next action
after each verification or handoff. Advance only when **every** exit check
passes with evidence. Never skip a gate or count missing or skipped tests.

## 5. Handle interruptions and regressions

- **Blocked:** Record the failed or unavailable check, evidence, owner and
  concrete unblock step. Keep the gate open. Retry the checks after resolution.
- **Regression:** Reopen the earliest affected gate, invalidate dependent
  acceptances, recalculate the score and pause later work. Preserve prior
  evidence, add a regression check and revalidate in order.
- **Resume:** Read the repository plan and linked decisions. Compare the
  working revision with the evidence. Before rerunning checks, invalidate
  stale evidence, reopen affected gates, revoke dependent acceptances and
  immediately recalculate the score. Never retain an unverified N/N.
  Confirm approval and rerun affected checks in gate order. If verification
  is unavailable, mark the gate **Blocked**. Name the first open gate and
  continue from its recorded next step.
