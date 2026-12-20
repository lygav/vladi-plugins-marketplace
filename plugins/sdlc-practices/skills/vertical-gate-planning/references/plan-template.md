# Implementation plan: {observable outcome}

Use the existing repository plan path or create `docs/plans/{feature}.md`.
Replace the placeholders, repeat the gate section and scorecard row for each
gate, and remove this introduction. Keep the scorecard in this file.

## Live acceptance scorecard — 0/N gates accepted

- **Approval:** Pending — {approved plan revision and decision link when agreed}
- **Current gate:** G1 · **Next action:** {specific action, owner and prerequisite}

| Gate and outcome | State | Checks passed | Evidence (revision, observed result, link) | Blocker or next step |
|---|---|---|---|---|
| G1 — {what a caller can do} | Planned | 0/3 | Not run | {first check or decision needed} |

Replace `N` with the number of gates. Count only accepted gates. Count a
check only when its evidence remains valid for the integrated behavior.
Use Planned, Active, Blocked, Accepted or Reopened. Preserve prior results
when recording a failure or invalidating evidence.

## Scope and decisions

- **Goal:** {actor, starting condition, action, observable result}
- **In scope:** {use cases and supported inputs}
- **Excluded:** {explicit non-goals and deferred work}
- **Baseline:** {current behavior, representative data, regression command}
- **Decisions:** {links to durable decisions, alternatives and rationale}
- **Open questions:** {owner, answer needed by gate, consequence if unresolved}

## Design constraints

- **Architecture:** {design or diagram link; entry point → components → result}
- **Contracts:** {input/output examples, error semantics, compatibility rules}
- **Invariants:** {domain rules, trust boundaries, authorization and data handling;
  name the checks that enforce each}
- **Legacy, if relevant:** {reuse, adapt or discard each candidate; evidence,
  replacement and parity or rollback check}
- **Budgets, if relevant:** {metric, baseline, limit, reason, workload and
  measurement method}
- **Risks:** {failure mode, impact, early signal, mitigation and owner}

## G1 — {smallest useful end-to-end outcome}

- **Entry:** {approval, dependencies and environment}
- **Demonstration:** {setup, representative input, exact command or user steps,
  real path exercised and visible output}
- **Excluded here:** {what remains for later gates}

| Exit check | How to reproduce | Required result | Actual result and evidence |
|---|---|---|---|
| G1.1 — representative success | {command or steps} | {exact output and side effects} | Not run |
| G1.2 — failure or boundary | {input and steps} | {error and unchanged state} | Not run |
| G1.3 — regression | {baseline suite and earlier scenarios} | {expected results; zero new failures} | Not run |

Add checks for applicable invariants and budgets; adjust the row total above.
Require all checks on the integrated change before acceptance.

### Work packages (expand only for the active gate)

| Package | Writer and files | Depends on | Check and handoff |
|---|---|---|---|
| {ID and behavior} | {one writer per file} | {agreed contract or predecessor} | {test, review and integration owner} |

- **If blocked:** {failed check, evidence, unblock action and owner}
- **If reopened:** {reason, affected dependent gates and required reruns}
