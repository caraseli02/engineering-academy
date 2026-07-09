# Engineering Academy

Engineering Academy is my repository-level system for engineering growth. It connects learning directly to real repositories, real GitHub issues, and real evidence of work.

The goal is to replace random courses and disconnected TODOs with a structured roadmap that I can persist, track, measure, and improve over time.

## Current Direction

Frontend/Product Engineer with AI UI and AI Product Engineering focus.

This means the system prioritizes:

- Building useful product loops, not just isolated UI screens.
- Designing maintainable frontend systems.
- Understanding AI product behavior, quality, latency, cost, trust, and provenance.
- Producing portfolio evidence that recruiters and hiring managers can understand.

## How The System Works

1. Each learning goal becomes a GitHub issue or a repository task.
2. Each issue maps to one or more competencies.
3. Each issue produces evidence: PRDs, ADRs, system design docs, implementation, tests, reflections, screenshots, or case studies.
4. Evidence updates the competency tracker.
5. Monthly reviews convert completed work into roadmap adjustments and portfolio material.

The system favors artifact-based learning. A course only counts when it helps produce a real deliverable.

## External Curriculum Resources

External resources are used as inputs, not as the source of truth.

Current primary AI resource:

- [AI Engineering from Scratch](https://aiengineeringfromscratch.com/index.html#contents)

Use it when a lesson directly supports an Academy issue, especially for AI Product Systems work such as evals, RAG, tool calling, memory, agents, provenance, and production AI behavior.

Do not convert the Academy into a course checklist. The Academy stays issue-driven:

```txt
Real GitHub issue -> competency -> selected lesson -> artifact -> evidence -> reflection
```

## Weekly Workflow

1. Pick one issue from `ISSUE_INDEX.md`.
2. Open `ISSUE_LEARNING_PATHS.md` and follow the first learning step.
3. Confirm the target competency and expected deliverable.
4. Read only the prerequisites needed for the issue.
5. Draft the artifact using a guided template.
6. Commit the work in the relevant repository.
7. Write a short reflection.
8. Update `ISSUE_INDEX.md`, `EVIDENCE_LOG.md`, and `COMPETENCY_TRACKER.md`.

## Monthly Workflow

1. Review completed issues and evidence.
2. Update competency scores only when evidence supports the change.
3. Select the next focus area.
4. Update the roadmap if priorities changed.
5. Move strong evidence into `PORTFOLIO_MAP.md`.
6. Create or update a monthly review in `reviews/`.

## How Issues Connect To Competencies

Every issue should answer:

- Which competency is this improving?
- What artifact will prove progress?
- Which repository does the work belong to?
- Which external resource, if any, supports the work?
- What trade-off or product judgment should I be able to defend afterward?

Example:

`caraseli02/ai-travel-spatial-workspace#133` maps to Product Engineering because it asks for a clear MVP product loop. It can also support Portfolio Storytelling if the result becomes a case-study section.

## How Progress Is Measured

Progress is measured with a 0-5 scale:

- `0`: no understanding
- `1`: can follow tutorials
- `2`: can implement with help
- `3`: can design simple solutions
- `4`: can defend trade-offs
- `5`: can mentor or review others

Scores are not based on confidence. They are based on evidence.

## How Evidence Is Collected

Evidence is tracked in `EVIDENCE_LOG.md` and should include:

- Date
- Artifact or change
- Repository
- Related issue
- Competency
- Notes on what it proves

Strong evidence should later be mapped to portfolio case studies in `PORTFOLIO_MAP.md`.
