---
name: squad-project-onboarding
description: >-
  Onboard a Squad agentic AI team to become subject-matter experts on the
  current project, so the developer gains a team of experienced teammates who
  can teach, guide, and answer expert-level questions on demand. Use this
  skill at the start of any project where the developer wants their Squad
  team to deeply understand the codebase, not just provide a surface tour.
  Trigger phrases include "onboard the squad", "onboard my team", "I want my
  team to know this project", "build a team of experts", "get the squad up
  to speed", "agentic team onboarding", "make my agents experts", "squad
  project onboarding", but also softer cues like "I just landed on this repo
  and want to build a real team around it", "the team should learn this
  codebase", or "I want my agents to think like senior engineers on this
  project". The skill orchestrates multi-pass iterative learning with
  domain-aligned casting, parallel deep-dives, rubber-duck challenge passes
  by a fresh-senior-dev persona, cross-team integration, and developer-driven
  validation. The developer-facing artifacts (summaries, diagrams) are
  byproducts; the expert team itself is the deliverable. Do NOT use for a
  developer who already has a concrete ship-task or audit-task in hand,
  those have their own modes.
---

# Squad Project Onboarding

This skill orchestrates onboarding for an agentic team so each member becomes a **subject-matter expert** on the current project — the kind of teammate a developer can dispatch a hard question to and get a senior-level answer.

## The framing that drives everything

A common failure mode is to treat onboarding as the *developer's* learning event — produce a 1-pager, draw a diagram, explain the system. That optimizes for one hour of human reading.

The higher-leverage move is to treat onboarding as the *team's* learning event. Each agent builds persistent, addressable wisdom in their specialty. The developer benefits as a downstream consequence: when they ask "what does message X contain?", a specialist who has already studied that message answers like a senior teammate would. The wisdom files are not artifacts for the developer to read — they are **the expert's memory**.

This skill is designed around that framing. Outputs are owned by agents. Developer-facing summaries are optional byproducts.

## Success metric

Onboarding succeeds when the developer can dispatch a hard question in any project domain and receive an answer with the depth, file-level citations, and contextual judgment of a senior teammate. If the developer asks "how does authentication flow during a token refresh under load?" and the auth specialist responds with "let me check" rather than a grounded answer with file:line references, the team is not yet onboarded.

## When this skill applies

Apply when:
- The developer wants their AI team to become genuinely expert on a specific codebase.
- The team has no prior wisdom on this project, or the existing wisdom is shallow.
- The developer plans to use this team for multiple sessions over weeks or months — investment in the team's expertise will pay back many times.

Do not apply when:
- The developer already has a single concrete feature to ship — use ship-mode workflows.
- The developer already has a single specific concern to audit — cast a specialist and dispatch directly.
- The project is tiny / throwaway / a one-off script — team expertise has no payoff horizon.

## Team configuration — cast by domain, not by template

The single most important choice: **derive specialists from the project's actual structure**, not from a fixed template.

Read the repo's surface signals (top-level dirs, services, manifests, deployment configs) and identify the natural domains. In a microservices system, that might be one specialist per service. In a monolith, it might be per layer (data, API, frontend, infra). In a library, it might be per major module. The point is that specialists map to surfaces the developer will ask about.

What this skill contributes to the team:

| Role | Job |
|---|---|
| **3-6 domain specialists** | Cast to match the project's actual structure (see Phase 1). One specialist per natural domain. Their wisdom files are the long-lived deliverable. |
| **Rubber Duck** *(simulated fresh senior dev)* | Activated during iteration passes. Reads the team's wisdom and asks the questions a thoughtful new senior dev would ask in their first weeks. Not adversarial — its job is to surface unstated assumptions and gaps. |

The team's standard supporting roles (memory keeper, work-queue monitor, etc.) keep doing what they normally do — this skill doesn't redefine them.

Domain specialists are project-dependent. Suggest 3-6; resist the urge to cast more than 8 — coordination overhead grows superlinearly past that.

Names and personas are optional flavor. Specialty assignments are mandatory. See `references/team-cast-template.md` for the casting procedure.

## The iteration loop

Onboarding is **multi-pass**, not single-shot. Each pass refines the team's expertise based on what the previous pass surfaced.

```
Phase 1: Cast by domain                          (once)
Phase 2: Domain deep-dive (parallel)             (per iteration)
Phase 3: Rubber-duck challenge pass              (per iteration)
Phase 4: Cross-team integration                  (per iteration)
Phase 5: Open-questions consolidation            (per iteration)
Phase 6: Targeted re-dive                        (per iteration, scoped)
Phase 7: Expertise validation by developer       (gate to graduation)
        ↳ gaps loop back to Phase 6 or Phase 3
```

The loop continues until validation passes consistently. Most projects stabilize in 2-3 iterations.

## Phase 1 — Cast by domain (one-shot)

1. Read repo surface signals: top-level dirs, services, manifests, deployment configs, README, any `docs/` or ADRs.
2. Identify the 3-6 natural domains the developer will ask about.
3. Propose specialists matched to those domains and add the Rubber Duck persona for iteration challenge passes.
4. For each specialist, seed their charter with: domain scope, key entry-point files, the developer's project context (tech stack, goals, preferences if known).
5. Get developer sign-off on the cast before proceeding. Re-cast if a domain is missing or overweighted.

See `references/team-cast-template.md` for procedure and `references/specialist-charter-template.md` for charter format.

## Phase 2 — Domain deep-dive (parallel, per iteration)

Dispatch all specialists in parallel. Each one studies their domain to *recall depth*, not summary depth.

Each specialist's wisdom file should:
- Live at `.squad/agents/{name}/wisdom/NN-{topic}.md`.
- Cite file paths and line numbers for every concrete claim.
- Include configuration, contracts, edge cases, failure modes — not just happy path.
- Note open questions explicitly at the bottom.
- Be indexed in `.squad/agents/{name}/wisdom.md` with a one-line description per file.

The goal is that the specialist, when re-dispatched weeks later, can re-read their own wisdom and produce expert answers without re-studying the source.

See `references/wisdom-file-template.md` for the wisdom file structure.

## Phase 3 — Rubber-duck challenge pass (per iteration)

Dispatch the Rubber Duck. Its charter:

> You are simulating a thoughtful new senior dev who just joined this team. Read every specialist's wisdom files. Then, for each domain, write the questions you would have asked in your first weeks — the questions that would have helped you understand not just what the system does, but how to operate it, debug it, extend it, and what could go wrong.
>
> Focus on:
> - **Contracts between specialists' domains** — where does the auth boundary touch the data domain?
> - **Failure modes** — what happens when X fails during Y?
> - **Source-of-truth questions** — when X and Y disagree, who wins?
> - **Operational concerns** — how is this debugged in production? Deployed? Rolled back?
> - **Unstated assumptions** — what does the wisdom file imply but never state?
> - **Cross-cutting concerns** — multi-tenancy, observability, security, perf, idempotency.
>
> Do not answer the questions. Do not critique style. Surface them as questions, grouped by which specialist's domain they target.
>
> Save the output to `.squad/onboarding/iteration-N/rubber-duck-questions.md`.

The Rubber Duck is not adversarial — its value is in asking the questions the specialists wouldn't think to answer because they have already internalized the answers without articulating them.

See `references/senior-dev-questions-checklist.md` for the canonical question categories the Rubber Duck should sweep.

## Phase 4 — Cross-team integration (per iteration)

Dispatch one integration agent (or rotate this duty among specialists). Charter:

> Read every specialist's current wisdom. Produce or update:
>
> 1. **`.squad/system-model.md`** — the shared mental model: components, key flows end-to-end, the names that recur across domains, the contracts between domains. Use Mermaid for one canonical flow diagram.
> 2. **`.squad/cross-cutting-concerns.md`** — concerns that span specialists' domains (auth, tenant isolation, telemetry, error handling, deploy/rollback). For each: which domains touch it, where it is enforced, where the gaps are.
> 3. **`.squad/conventions.md`** — patterns the codebase consistently uses (logging style, error handling style, naming, test structure, DI patterns).
>
> Note contradictions between specialists' wisdom files — those are signals that one or both need re-dive.

## Phase 5 — Open-questions consolidation (per iteration)

Roll up:
- Open questions from each specialist's wisdom file.
- Questions raised by the Rubber Duck.
- Contradictions surfaced in integration.

Into a single `.squad/open-questions.md`, grouped by owning specialist. Triage each: `answer-now` (next iteration), `park` (not worth pursuing), `ask-developer` (requires human input).

## Phase 6 — Targeted re-dive (per iteration, scoped)

For each `answer-now` question, dispatch the owning specialist with the specific question. They update their wisdom file with the answer + file:line citations. New questions surfaced during re-dive feed back into Phase 5.

After re-dives complete, decide whether to:
- Run another full iteration (back to Phase 3 if many open questions remain).
- Skip directly to Phase 7 validation (if the team feels stable).

## Phase 7 — Expertise validation by developer

The developer fires hard questions at specialists in their domains. The team is expert when:
- Specialists answer with file:line citations rather than "let me check".
- Answers include edge cases and failure modes, not just happy path.
- Cross-domain questions get coherent answers consistent with the system model.
- The Rubber Duck's next pass produces noticeably fewer new questions than the prior pass.

If validation fails in a specific area, loop back to Phase 6 with the developer's question as the re-dive prompt.

See `references/validation-protocol.md` for a structured validation script the developer can run.

## Iteration mechanics and stop conditions

**Per-iteration cadence:** A full iteration (Phases 2-6) runs in one session, with phases dispatched serially but specialists working in parallel within Phase 2 and Phase 6.

**Stop the loop when any of these is true:**
- Validation passes cleanly in 2 consecutive iterations.
- New Rubber Duck questions per iteration drop below a third of the prior count.
- All `answer-now` questions are resolved and remaining ones are `park` or `ask-developer`.
- The developer says "good enough" — their judgment is the final authority.

**Don't over-iterate.** The goal is a working expert team, not a complete one. Wisdom continues to grow through normal use after onboarding ends.

## Hard rules

1. **Strict delegation.** The orchestrator never does domain research directly. Even one-line lookups go to a specialist unless the answer fits in three sentences from existing wisdom.
2. **Cite file paths and line numbers** in every concrete claim. Unverifiable wisdom rots silently.
3. **Cast by domain, not by template.** Pre-cast personas are noise; the project's structure is signal.
4. **Wisdom is for agents, not for developers.** Write it for the future-dispatched specialist to recall, not for the developer to read.
5. **Rubber Duck does not answer questions; it raises them.** Conflating the two collapses the value.
6. **Sign off on the cast before deep-dives.** Re-casting later is expensive; the developer's structural intuition is worth gathering first.
7. **Documentation first, source second.** When `docs/`, READMEs, ADRs exist, specialists read them before any implementation file. Highest density per minute.

## Anti-patterns to refuse

If the team or the developer drifts toward any of these, name the drift and steer back.

- Pre-casting six themed personas before reading the repo.
- Producing a developer-facing 1-pager as the primary deliverable.
- Writing wisdom files without file:line citations.
- Skipping the Rubber Duck pass because "the team feels confident".
- The orchestrator answering domain questions directly with multi-paragraph synthesis.
- Treating the first iteration's output as final without a challenge pass.
- Casting more than 8 specialists — coordination overhead dominates.
- Letting iterations run indefinitely without a developer validation gate.

## Transition signals — when expertise onboarding ends

| Signal | Action |
|---|---|
| Validation passes consistently, developer is satisfied | Declare onboarding complete; team enters drill-on-demand mode. |
| Developer names a concrete feature/bug to ship | Add Engineer + Reviewer (ship-mode), keep specialists for consult. |
| Developer names a specific risk to audit | Specialist for that concern leads; ship-mode tools stand down. |
| New significant subsystem is added to the project | Re-run targeted onboarding for that subsystem only. |

Specialists and Rubber Duck stay on the team after graduation.

## Definition of "team is expert"

All of the following are true:

1. Each domain specialist has a wisdom index with ≥ 3 substantive wisdom files in their area.
2. `.squad/system-model.md` exists, the developer agrees it is accurate, and they can re-tell its outline without looking.
3. `.squad/cross-cutting-concerns.md` names the multi-domain concerns and which specialists own each.
4. `.squad/open-questions.md` exists; remaining items are explicitly `park` or `ask-developer`, not `answer-now`.
5. Developer can dispatch a hard question in any specialty and receive an answer with file:line citations and consideration of edge cases.
6. The most recent Rubber Duck pass produced fewer than half the questions of the iteration before it.

If any is false, the team is not done. Do not declare victory early.

## Reference files

Load these only when the corresponding phase needs them:

- `references/team-cast-template.md` — Procedure and prompts for casting specialists by domain.
- `references/specialist-charter-template.md` — Charter format for seeding each specialist.
- `references/wisdom-file-template.md` — Structure and quality bar for expert wisdom files.
- `references/senior-dev-questions-checklist.md` — Question categories the Rubber Duck sweeps each pass.
- `references/system-model-template.md` — Shape of the shared cross-team system model.
- `references/validation-protocol.md` — Structured script for the developer's validation pass.

## Closing principle

The output of onboarding is not a document. It is a **team of experts**. Optimize every phase, every artifact, every iteration for the question: *can this team be dispatched on a hard question tomorrow and answer like a senior teammate who has lived in this codebase?* If yes, the work was right. If no, iterate.
