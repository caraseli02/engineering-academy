# Issue Learning Paths

This file turns each Academy issue into a step-by-step learning path. The goal is to learn the skill before producing the final artifact.

Use this sequence for every issue:

1. Learn the concept.
2. Study a small example.
3. Draft a rough version.
4. Compare against the template.
5. Improve the artifact.
6. Log evidence and reflection.

## 1. PRD: Trip Inbox -> Canvas -> Itinerary

Repo: `caraseli02/ai-travel-spatial-workspace`

Primary competency: Product Engineering

Supporting competencies: UX Engineering, Technical Writing

First learning step:

- Read [templates/prd.md](templates/prd.md) section by section.
- Do not fill the whole PRD in one sitting.
- Start with Problem, User, Job To Be Done, and User Journey.

Suggested path:

1. Learn what a PRD is.
2. Write a rough problem statement.
3. Write the Job To Be Done.
4. Create a simple user journey table.
5. Define MVP scope.
6. Add risks and open questions.
7. Clean up the PRD.

References:

- [Atlassian: Product Requirements Document](https://www.atlassian.com/agile/product-management/requirements)
- [Christensen Institute: Jobs to Be Done](https://www.christenseninstitute.org/theory/jobs-to-be-done/)
- [Nielsen Norman Group: Journey Mapping 101](https://www.nngroup.com/articles/journey-mapping-101/)

Evidence:

- PRD draft
- Reflection on MVP trade-offs

## 2. System Design: Trip Material Provenance And AI Memory Architecture

Repo: `caraseli02/ai-travel-spatial-workspace`

Primary competency: AI Product Systems

Supporting competencies: Backend Architecture, Technical Writing

First learning step:

- Learn what provenance means in this product: where a suggestion came from, what source supports it, and whether the user confirmed it.

Suggested path:

1. Inspect the current trip material data model.
2. List what the AI should remember, infer, and never assume.
3. Map source -> extracted material -> user confirmation -> itinerary suggestion.
4. Draft a system design doc.
5. Add failure modes and trust UI notes.

Evidence:

- System design doc
- Diagram or data flow table
- Reflection on AI trust trade-offs

## 3. AI Eval: Trip Inbox Classification Quality

Repo: `caraseli02/ai-travel-spatial-workspace`

Primary competency: AI Product Systems

Supporting competency: Testing & Quality

First learning step:

- Learn what an eval is: a repeatable way to check whether AI behavior is good enough for a specific task.

Suggested path:

1. Identify what Trip Inbox classification should decide.
2. Create 10-20 realistic sample inputs.
3. Define expected outputs.
4. Add edge cases and confusing inputs.
5. Decide pass/fail or scoring rules.
6. Document what quality is acceptable for MVP.

Evidence:

- Eval dataset or test cases
- Quality threshold notes
- Reflection on false positives and false negatives

## 4. System Design: Ecas Auth/Session Architecture

Repo: `caraseli02/Ecas`

Primary competency: Backend Architecture

Supporting competency: Security

First learning step:

- Learn the difference between authentication, authorization, and session state.

Suggested path:

1. Inspect current auth/session behavior.
2. Map login, logout, refresh, protected pages, and checkout behavior.
3. Identify where state lives.
4. Document security risks.
5. Draft a system design doc.

Evidence:

- Auth/session architecture doc
- Security risk list
- Reflection on trust boundaries

## 5. Architecture: Refactor Cart State Boundary

Repo: `caraseli02/Ecas`

Primary competency: Frontend System Design

Supporting competency: Testing & Quality

First learning step:

- Learn state ownership: which module owns cart data, mutations, derived values, and persistence.

Suggested path:

1. Inspect all cart reads and writes.
2. List current sources of truth.
3. Define one composable/store boundary.
4. Draft an ADR before refactoring.
5. Add tests around risky behavior.
6. Refactor in small steps.

Evidence:

- ADR
- Refactor PR
- Tests
- Before/after complexity notes

## 6. Portfolio: Product Engineer Positioning

Repo: `caraseli02/my-portfolio`

Primary competency: Portfolio Storytelling

Supporting competency: Technical Writing

First learning step:

- Learn what claim the portfolio should make in the first 30-60 seconds.

Suggested path:

1. List target role: Frontend/Product Engineer with AI UI focus.
2. List strongest evidence.
3. Rewrite headline and summary.
4. Add case-study entry points.
5. Review whether each claim has proof.

Evidence:

- Portfolio copy update
- Before/after screenshot
- Reflection on positioning

## 7. Portfolio Case Study: AI Travel Workspace

Repo: `caraseli02/my-portfolio`

Primary competency: Portfolio Storytelling

Supporting competencies: Product Engineering, AI Product Systems

First learning step:

- Learn case-study structure: problem, role, constraints, decisions, implementation, result, evidence.

Suggested path:

1. Collect PRD, system design, eval, and screenshots.
2. Define the story in one paragraph.
3. Explain product decisions.
4. Explain system design decisions.
5. Add screenshots and links.
6. Make the recruiter takeaway explicit.

Evidence:

- Case study
- Screenshots or demo
- Interview talking points

## 8. System Design: TopProperties Listing UI Architecture

Repo: `caraseli02/Toppropertiesdemo`

Primary competency: Frontend System Design

Supporting competency: UX Engineering

First learning step:

- Learn how listing pages are structured: data, filtering, sorting, loading states, empty states, detail navigation, and responsive layout.

Suggested path:

1. Inspect the current listing UI.
2. Map data flow and state ownership.
3. Document filter/search/sort behavior.
4. Define loading, empty, and error states.
5. Add accessibility and performance notes.
6. Draft the system design doc.

Evidence:

- Listing UI architecture doc
- State table or diagram
- Reflection on frontend trade-offs
