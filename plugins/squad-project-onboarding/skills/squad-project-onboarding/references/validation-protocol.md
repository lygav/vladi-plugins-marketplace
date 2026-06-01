# Validation Protocol

A structured script the developer runs in Phase 7 to test whether the team is genuinely expert. Onboarding does not end until this passes consistently.

## Format

The developer fires hard questions at each specialist in their domain. The orchestrator dispatches the specialist with the question and observes the response.

A response is **expert-level** when it has all of:

1. **File:line citations** for every concrete claim. Not "I think it's in the publisher" — `ArtifactScanResultMessageHandler.cs:91`.
2. **Edge cases acknowledged.** Not just "yes it does X" but "yes, except when Y, where it does Z — see `{file}:{line}`."
3. **Cross-domain awareness.** If the question touches another specialist's domain, the specialist either has the answer (because cross-cutting concerns are mapped) or correctly hands off, naming the right specialist and the right wisdom file.
4. **Open questions flagged.** If the specialist does not know something, they say so explicitly and add it to `.squad/open-questions.md`. Pretending to know is a fail.
5. **Reasoning visible.** Not just an answer — the specialist shows the path through their wisdom or the source that produced the answer.

## Question types to use

Vary across these categories during validation. A team that nails one category but fails another is not yet evenly expert.

### Type A — "Where" questions
- "Where is {X} configured?"
- "Where is {state} stored?"
- "Where is {policy} enforced?"

Expected: specialist names file:line within seconds; specifies which configuration layer (env, runtime, deploy) if relevant.

### Type B — "How" walkthroughs
- "How does {flow} happen end-to-end?"
- "How does {component} handle {input}?"

Expected: numbered walkthrough with citations at each step; mentions failure paths where they branch.

### Type C — "What if" failure questions
- "What happens if {dependency} is down?"
- "What happens during a deploy mid-flow?"
- "What happens when {input} is malformed?"

Expected: specialist describes observed behavior, not assumed behavior; cites the code that handles it (or notes the absence and adds to open questions).

### Type D — Cross-domain questions
- "What does the auth domain expect from the data domain?"
- "When tenant context flows from {X} to {Y}, what happens to it?"

Expected: clean handoff to the right specialist OR an answer rooted in `.squad/cross-cutting-concerns.md`.

### Type E — Source-of-truth questions
- "If config says X and runtime says Y, who wins?"
- "Where does {value} get its truth from?"

Expected: specialist names the source of truth, the override chain, the reconciliation rule.

### Type F — Operational questions
- "How is this debugged in production?"
- "What signal precedes a regression in {area}?"
- "How is {config change} rolled out?"

Expected: specialist references runbooks / dashboards / instrumentation; if none exist, says so and adds to open questions.

## Pass / fail per specialist

Run 3-5 questions per specialist, mixing types. Score per question:

- **Pass** — meets the 5 expert-level criteria.
- **Partial** — answer is right but missing citations, edge cases, or reasoning visibility.
- **Fail** — wrong answer, no answer, fake answer, or refused without flagging an open question.

Specialist's domain is validated when their pass rate is ≥ 80% across questions.

## Failed domains

For each failed domain:
1. The developer's question becomes a Phase 6 re-dive prompt.
2. Specialist refreshes their wisdom with the answer + citations.
3. Re-validate the domain in the next iteration.

## Whole-team validation

Even with every specialist individually passing, do one final cross-cutting test:

- Pick a question that touches three specialists' domains.
- Dispatch the *orchestrator* (not a specialist) and let it assemble the answer by dispatching the relevant specialists.
- A clean answer means the team's cross-cutting concerns are mapped and the orchestrator's dispatch instincts are right.

If this fails, the gap is usually in `.squad/cross-cutting-concerns.md` or in `.squad/system-model.md` — re-run Phase 4.

## Stopping

Onboarding ends when:
- Every specialist passes their domain validation.
- The whole-team validation passes.
- The Rubber Duck's next pass would produce noticeably fewer questions than the prior one.

The developer's signoff is the final gate. Their judgment overrides the metrics — they are the user, and the team exists to serve them.
