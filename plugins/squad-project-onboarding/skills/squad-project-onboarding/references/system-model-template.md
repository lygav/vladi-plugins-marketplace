# System Model Template

The shape of `.squad/system-model.md`, the shared cross-team mental model built during Phase 4 (cross-team integration).

## Purpose

The system model is the team's agreed-upon view of how the project hangs together. It is consumed primarily by agents (the orchestrator dispatching the right specialist, specialists checking cross-domain claims) and secondarily by the developer (orientation, re-orientation after time away).

## Structure

```markdown
# {SystemName} — system model

## What it does
Three sentences max. Customer's perspective. Plain English.

## Components
One row per major component / service / layer, with owning specialist.

| Component | What it does | Owning specialist | Entry point |
|---|---|---|---|
| {name} | {one line} | {specialist} | `{file}` |

## Canonical end-to-end flow

One Mermaid `flowchart TD` showing the most representative end-to-end flow. Mermaid rules:
- No HTML tags inside labels.
- Double-quote labels containing `:`, `(`, `/`, `\n`.
- Emoji outside the Mermaid block only.
- Edge labels in `-->|"text"|` form.

Legend table maps each node to its `{file}:{line}` so the diagram is navigable.

## Contracts between domains
Where domain X hands off to domain Y, what the contract is, where it is enforced.

| Boundary | Contract | Enforced at | Notes |
|---|---|---|---|
| {Domain A} → {Domain B} | {what flows} | `{file}:{line}` | {notes / known gaps} |

## Names that recur across domains
The vocabulary specialists share. Acronyms expanded.

- **{Term}** — definition. Used in: {domains}.

## Cross-cutting concerns (high-level)
Pointer to the deeper file.

- **{concern}** — see `.squad/cross-cutting-concerns.md` § {section}.

## Things this model is uncertain about
Contradictions between specialists' wisdom, or claims no specialist has yet verified.

- {item}
- {item}

## Update protocol
This file is updated during every Phase 4 of every iteration. Updates should:
- Refresh the canonical flow if specialists' wisdom has changed.
- Add new components if newly cast specialists cover new ground.
- Remove anything no specialist still believes.

Stale system models are worse than no system model. If a section has not been confirmed in two iterations, mark it `[stale — verify]` until a specialist re-confirms.
```

## Anti-patterns

- **Drift into a tutorial.** The system model is for the team's recall, not for the developer's first read. Push tutorial detail into the developer-facing summary (an optional byproduct), not here.
- **Diagram-only.** A Mermaid diagram without the legend / contracts / vocabulary sections is shape without substance.
- **Multiple canonical flows.** Pick one. Side-flows go in specialists' wisdom, not here.
- **No uncertainty section.** Every honest system model has open questions. A system model without them is overconfident.
