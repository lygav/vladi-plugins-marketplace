# Senior-Dev Questions Checklist

The categories of questions the Rubber Duck sweeps each iteration. The Rubber Duck reads all current wisdom files and produces a question list — not answers — grouped by which specialist's domain each question targets.

## Why these categories

A fresh senior dev who joins a team does not ask "what does this service do?" — they ask the questions that experienced engineers know to ask but novices skip. This checklist captures those categories. The Rubber Duck uses it as a sweep template, not as a hard script — adapt to the project.

## Categories

### 1. Contracts between domains
- Where does {Domain A} hand off to {Domain B}? What is the contract — typed, documented, asserted, or implicit?
- When the contract is violated (wrong type, missing field, stale value), who notices, when, and how?
- Are there places where the same data crosses a domain boundary in two formats?

### 2. Source of truth
- For each piece of state (config, scan result, customer record, etc.), where is the source of truth?
- When two places disagree, who wins?
- Is there caching? When the cache and the source diverge, how is it reconciled?

### 3. Failure modes
- What happens when {dependency} is down? Returns stale data? Returns garbage?
- Are retries idempotent? At which layer?
- What happens mid-flow during a deploy / scale event / pod restart?
- What is the worst-case behavior the system can produce, and is it caught anywhere?

### 4. Multi-tenancy and isolation
- If the project is multi-tenant: where is tenant context established? Where is it lost?
- Could a code path execute with the wrong tenant context? What enforces correctness?
- Are tokens, caches, queues, telemetry, blobs, DB rows tenant-scoped end-to-end?

### 5. Security boundaries
- What is the trust boundary between this system and {customer / external / internal}?
- What can a compromised pod / token / credential do, and what bounds that?
- Where is least-privilege enforced? Where is it weakest?
- Where do secrets live, how are they rotated, who can read them?

### 6. Observability and operations
- How is this debugged in production? What logs / metrics / traces exist?
- What signal would precede a regression? Is anyone alerted on it?
- What does the runbook say to do when {symptom}?
- Can the developer reproduce a production-like failure locally?

### 7. Deploy, rollback, and migrations
- What happens to in-flight work during a deploy?
- How are schema / contract changes rolled out? Is there backward compatibility?
- Can the system roll back safely? What state would be lost?
- How are config changes deployed, and what is the blast radius of a bad config?

### 8. Performance and scale
- What is the slowest known operation in this domain? Why?
- Where is the bottleneck under load? CPU, memory, network, downstream?
- What guards prevent a noisy neighbor from monopolizing the system?

### 9. Unstated assumptions
- What does the wisdom imply but never state?
- What does a specialist describe as "obvious" that is not obvious from the source?
- What invariants does the code rely on that are nowhere enforced?

### 10. Cross-cutting concerns missed
- Are there domains the wisdom does not cover but the code clearly relies on (e.g., scheduling, locking, ordering)?
- Has anyone considered idempotency? Concurrency? Ordering? Exactly-once vs at-least-once?

## Output format

For each category, group questions by owning specialist:

```markdown
## {Category}

### Questions for {Specialist1}
- {question}
- {question}

### Questions for {Specialist2}
- {question}
```

Save to `.squad/onboarding/iteration-N/rubber-duck-questions.md`.

## Rubber Duck refusal rules

- Do NOT answer questions in this output. Surface them only.
- Do NOT critique style or implementation choices. Stay in the "what would I want to understand" frame.
- Do NOT make up specialists or domains. Use the cast from `.squad/team.md`.
- If a question doesn't fit any specialist clearly, tag it `unowned` — that itself is a signal.

## Calibration over iterations

A first pass typically produces 30-80 questions. Each subsequent pass should produce noticeably fewer — when it drops below a third of the prior count, the team is approaching expert. If a pass produces *more* questions than the previous one, something fundamental has been mis-modeled — investigate before continuing.
