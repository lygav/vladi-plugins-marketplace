# sdlc-practices (v0.6.1)

Manage code contributions — standalone changes or work inside an approved gate — with branch/worktree isolation, required review and CI/merge checks, and safe parallel implementation. Also plan runnable delivery increments with the bundled vertical-gate-planning skill.

## What This Plugin Provides

| Skill | When to use it |
|---|---|
| [sdlc-practices](skills/sdlc-practices/SKILL.md) | Manage standalone or gated contributions: scope work packages, isolate branches/worktrees, dispatch independent agents, test, review and satisfy required CI checks, approvals and branch rules before merging. |
| [vertical-gate-planning](skills/vertical-gate-planning/SKILL.md) | Additionally, turn a design into an end-to-end roadmap, agree on measurable exits and resume from a live acceptance scorecard. |

For gated roadmaps, start with the [plan template](skills/vertical-gate-planning/references/plan-template.md)
or compare [horizontal phases with vertical gates](skills/vertical-gate-planning/references/horizontal-vs-vertical-examples.md).

Follow the [skill's applicability and routing guidance](skills/sdlc-practices/SKILL.md#applicability-and-routing): small standalone fixes do not need a full design process or roadmap; significant design work retains its design prerequisites. Unrelated factual code questions need neither skill by default.

## Installation

```bash
# From marketplace
copilot plugin install sdlc-practices@vladi-plugins-marketplace

# Or local development
copilot --plugin-dir /path/to/sdlc-practices
```

## Example prompts

1. “Manage this standalone bug-fix contribution from scoped implementation through review and merge.”
2. “Isolate these contributions in separate branches and worktrees.”
3. “Check required reviews, CI checks, approvals and branch rules before merging.”
4. “Split this contribution into independent parallel work packages with one writer per file.”
5. “Turn the design into a roadmap with a runnable first gate and measurable exit criteria.” — use vertical-gate-planning.
6. “Break down the active gate into independent work packages, then resume acceptance tracking.” — use sdlc-practices for implementation and vertical-gate-planning for acceptance.

When following a gated plan, approve it before implementation and stay inside the active gate. A reviewed merge does not close a delivery gate:
run the integrated scenario and regression checks, then record the evidence
in the repository plan before advancing.

## Origin

These practices emerged from real multi-agent development sessions coordinating parallel AI agents on production codebases. Every rule exists because violating it caused real problems.
