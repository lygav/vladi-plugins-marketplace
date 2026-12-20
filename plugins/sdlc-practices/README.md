# sdlc-practices (v0.6.0)

Plan delivery in runnable increments and coordinate agent work inside each approved gate.

## What This Plugin Provides

| Skill | When to use it |
|---|---|
| [vertical-gate-planning](skills/vertical-gate-planning/SKILL.md) | Turn a design into an end-to-end roadmap, agree on measurable exits and resume from a live acceptance scorecard. |
| [sdlc-practices](skills/sdlc-practices/SKILL.md) | Split the active gate into work packages, isolate branches, dispatch agents, test, review and merge. |

Start with the [plan template](skills/vertical-gate-planning/references/plan-template.md)
or compare [horizontal phases with vertical gates](skills/vertical-gate-planning/references/horizontal-vs-vertical-examples.md).

## Installation

```bash
# From marketplace
copilot plugin install sdlc-practices@vladi-plugins-marketplace

# Or local development
copilot --plugin-dir /path/to/sdlc-practices
```

## Example prompts

1. “Turn the design into a roadmap with a runnable first gate and measurable exit criteria.”
2. “Break down the active gate into independent work packages with one writer per file.”
3. “Resume the gated plan, check the evidence and identify the next step.”

Approve the plan before implementation. A reviewed merge does not close a gate:
run the integrated scenario and regression checks, then record the evidence
in the repository plan before advancing.

## Origin

These practices emerged from real multi-agent development sessions coordinating parallel AI agents on production codebases. Every rule exists because violating it caused real problems.
