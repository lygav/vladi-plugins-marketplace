# squad-project-onboarding

Onboard a Squad agentic AI team to become **subject-matter experts** on the current project.

## What This Plugin Provides

A single skill that activates when starting work on a new or unfamiliar repository with a Squad team. The skill orchestrates a multi-pass iterative onboarding flow so each team member becomes a project SME — the kind of teammate a developer can dispatch a hard question to and get a senior-level answer.

The developer-facing artifacts (summaries, diagrams) are byproducts. The **expert team itself is the deliverable**.

## How It Works

The skill runs a 7-phase loop:

1. **Cast by domain** — Read the repo's actual structure (services, layers, surfaces) and propose 3-6 specialists matched to it. No fixed templates.
2. **Domain deep-dive (parallel)** — Each specialist builds wisdom files indexed by topic with file:line citations. Recall depth, not summary depth.
3. **Rubber Duck challenge pass** — A fresh-senior-dev persona reads all wisdom and asks the questions a thoughtful new joiner would ask. Surfaces unstated assumptions and gaps.
4. **Cross-team integration** — Build the shared system model, cross-cutting concerns map, and conventions file.
5. **Open-questions consolidation** — Roll up unanswered items into one triaged registry.
6. **Targeted re-dive** — Each `answer-now` question gets dispatched to its owning specialist; loops back to step 3 if needed.
7. **Expertise validation** — Developer fires hard questions at specialists; gaps trigger further iteration.

Stop conditions, anti-patterns, and a definition of "team is expert" are baked into the skill.

## Installation

```bash
# From marketplace
copilot plugin install vladi-plugins-marketplace/squad-project-onboarding

# Or local development
copilot --plugin-dir /path/to/squad-project-onboarding
```

## When It Triggers

The skill activates when the developer expresses any of:

- "Onboard the squad" / "onboard my team" / "get the squad up to speed"
- "I want my team to know this project" / "build a team of experts"
- "Make my agents experts" / "agentic team onboarding"
- "I just landed on this repo and want to build a real team around it"
- "The team should learn this codebase"
- "I want my agents to think like senior engineers on this project"

The skill explicitly **does not** trigger when the developer already has a concrete ship-task or audit-task in hand — those have their own modes.

## What's in the Box

```
squad-project-onboarding/
├── .claude-plugin/
│   └── plugin.json
├── README.md                                  ← you are here
└── skills/
    └── squad-project-onboarding/
        ├── SKILL.md                           ← the skill body (phases, rules, anti-patterns)
        └── references/
            ├── team-cast-template.md          ← Phase 1 procedure
            ├── specialist-charter-template.md ← seed each specialist with project context
            ├── wisdom-file-template.md        ← recall-depth standard for expert wisdom
            ├── senior-dev-questions-checklist.md ← Rubber Duck's sweep categories
            ├── system-model-template.md       ← shared cross-team model
            └── validation-protocol.md         ← developer's expertise gate
```

## Design Notes

- **Decoupled from Squad internals.** The skill references "the orchestrator" and "the team's standard supporting roles" rather than naming Squad's specific permanent roles. If the framework's defaults change, the skill keeps working.
- **Cast by domain, not by template.** Specialists are derived from the repo's actual structure (one per service, one per layer, one per module — whatever fits). Pre-cast generic personas are an anti-pattern.
- **Wisdom files are written for agents, not developers.** Recall depth so a future-dispatched specialist can produce expert answers without re-reading source. Developer-facing summaries are optional byproducts.
- **Iteration is mandatory.** A single pass produces a confident-sounding but shallow team. Rubber Duck challenge passes between iterations are the engine of real expertise.

## Author

Vladi Lyga
