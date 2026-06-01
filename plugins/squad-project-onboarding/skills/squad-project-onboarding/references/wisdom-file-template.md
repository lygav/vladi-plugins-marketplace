# Wisdom File Template

The structure and quality bar for expert wisdom files. Each specialist produces these as they study their domain.

## File location

`.squad/agents/{name}/wisdom/NN-{topic}.md`

Where `NN` is a zero-padded sequence number and `{topic}` is a short kebab-case identifier of the area covered.

## Quality bar

A wisdom file is good when:
1. The specialist can be re-dispatched weeks later, re-read this file, and answer expert-level questions on the topic without re-reading the source.
2. Every concrete claim is backed by a file:line citation.
3. Failure modes and edge cases are documented, not just the happy path.
4. Open questions are listed explicitly so the next iteration can address them.
5. Cross-references to other specialists' wisdom are present where the topic touches multiple domains.

## Recommended structure

```markdown
# {Topic title}

## TL;DR
Two or three sentences. What this file covers. What the most important takeaway is.

## Surface area
What classes / files / interfaces are in scope.
- `{file path}` — what it does, key lines.
- `{file path}` — what it does, key lines.

## How it works (happy path)
Numbered walkthrough with file:line citations at each step.
1. {step} — `{file}:{line}`.
2. {step} — `{file}:{line}`.
3. ...

## Configuration and tunables
What knobs exist, where they live, what they default to.
- `{config key}` — `{file}:{line}`. Default: {value}. Purpose: {one line}.

## Contracts
What this domain promises to callers, what it requires from callers / dependencies.
- **Input contract:** {description}.
- **Output contract:** {description}.
- **Failure contract:** what callers see when this domain fails.

## Failure modes and edge cases
Real failure modes observed or implied by the code.
- {mode} — when it happens, what user sees, where the handling lives.
- {mode} — ...

## Cross-references
Where this topic touches other specialists' domains.
- See `.squad/agents/{other-name}/wisdom/NN-{topic}.md` for {what they cover}.
- Cross-cutting concern: see `.squad/cross-cutting-concerns.md` § {section}.

## Open questions
Questions this specialist could not answer from the source available. Will be rolled up into `.squad/open-questions.md` during the consolidation phase.
- {question}
- {question}
```

## Anti-patterns

- **Summary-depth instead of recall-depth.** A summary tells the developer what is true; a wisdom file lets the specialist *defend* what is true with citations. Write the latter.
- **No file:line citations.** Citation-free wisdom rots silently as the codebase evolves and cannot be verified by anyone.
- **Happy-path only.** The developer asks about failure modes too. If your wisdom can't address those, you're not yet expert.
- **Re-stating obvious things.** If the README already covers it well, link to the README and move on. Wisdom is for what is *not* obvious.
- **Cross-references that don't exist.** Only link to wisdom files that actually exist. If you wish a cross-reference existed, add it to open questions instead.
- **Open questions section omitted.** Every honest expert has open questions. A wisdom file with no open questions is a wisdom file that has not yet been seriously interrogated.
