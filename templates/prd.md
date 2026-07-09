# Guided PRD Template

Use this as a worksheet. Make a rough pass first. A rough answer is useful; a blank section is not.

Good references:

- [Atlassian: Product Requirements Document](https://www.atlassian.com/agile/product-management/requirements)
- [Atlassian PRD template](https://www.atlassian.com/software/confluence/templates/product-requirements)
- [Christensen Institute: Jobs to Be Done](https://www.christenseninstitute.org/theory/jobs-to-be-done/)
- [Nielsen Norman Group: Journey Mapping 101](https://www.nngroup.com/articles/journey-mapping-101/)

## Problem

What to write:

- The user pain or product gap.
- Why it matters now.
- What happens if nothing changes.

Starter questions:

- What is confusing, slow, risky, or manual today?
- Who feels the pain?
- What decision or action is blocked?

Example:

Users collect travel ideas from many places, but those inputs do not automatically become useful planning context. The result is manual sorting, repeated decisions, and weak confidence in the final itinerary.

Draft:

TODO

## User

What to write:

- The main user for this feature.
- Their situation, not just their demographic.
- Their skill level or constraints if relevant.

Starter questions:

- Who is trying to make progress?
- Are they planning alone, with a partner, or for a group?
- Are they casually exploring or ready to decide?

Example:

A traveler planning a trip who has collected recommendations, links, messages, screenshots, and notes, and wants to turn them into a usable itinerary.

Draft:

TODO

## Job To Be Done

What to write:

- The user's desired progress.
- The situation that triggers the need.
- The outcome they want.

Use this format:

```txt
When I [situation],
I want to [motivation/action],
so I can [desired outcome].
```

Reference:

- [Christensen Institute: Jobs to Be Done](https://www.christenseninstitute.org/theory/jobs-to-be-done/)

Example:

When my travel planning inputs are scattered across messages, links, screenshots, and notes, I want the app to organize them into useful trip context and itinerary options, so I can move from inspiration to a confident plan faster.

Draft:

TODO

## Goals

What to write:

- 3-5 outcomes this PRD should achieve.
- User-facing outcomes first.
- Technical or business goals only if they support the user outcome.

Starter questions:

- What should be easier after this ships?
- What should the user be able to decide or complete?
- What evidence would show this is working?

Example:

- Help users collect trip inputs into one inbox.
- Convert accepted inputs into structured trip materials.
- Let users use those materials to create or refine itinerary options.
- Preserve enough provenance that users can understand where suggestions came from.

Draft:

- TODO

## Non-Goals

What to write:

- Scope boundaries.
- Good ideas that are intentionally deferred.
- Anything that would make the MVP too large.

Starter questions:

- What are we not solving in the first version?
- What would distract from the core loop?
- What can remain manual for now?

Example:

- Full collaborative group planning.
- Booking flights or hotels.
- Fully autonomous itinerary generation without user review.

Draft:

- TODO

## User Journey

What to write:

- The user's path from starting situation to desired outcome.
- Use phases, actions, thoughts/questions, system behavior, and opportunities.
- Keep it practical. A simple table is enough.

References:

- [Nielsen Norman Group: Journey Mapping 101](https://www.nngroup.com/articles/journey-mapping-101/)
- [Nielsen Norman Group: How Practitioners Create Journey Maps](https://www.nngroup.com/articles/journey-mapping-how/)

Simple structure:

| Phase | User action | User question | System behavior | Opportunity |
|---|---|---|---|---|
| 1. Capture | TODO | TODO | TODO | TODO |
| 2. Review | TODO | TODO | TODO | TODO |
| 3. Organize | TODO | TODO | TODO | TODO |
| 4. Plan | TODO | TODO | TODO | TODO |
| 5. Decide | TODO | TODO | TODO | TODO |

Example for Trip Inbox -> Canvas -> Itinerary:

| Phase | User action | User question | System behavior | Opportunity |
|---|---|---|---|---|
| 1. Capture | Adds links, notes, screenshots, or messages to Trip Inbox. | Did the app understand what I saved? | Extracts candidate places, dates, prices, preferences, and notes. | Show clear extracted items with source/provenance. |
| 2. Review | Accepts, edits, or rejects extracted trip materials. | What is useful enough to keep? | Separates confirmed materials from uncertain ones. | Make review fast and reversible. |
| 3. Organize | Moves confirmed materials onto the Canvas. | How do these ideas relate to each other? | Groups materials by place, theme, day, budget, or decision area. | Help users compare options visually. |
| 4. Plan | Requests itinerary options from selected materials. | What plan makes sense from this context? | Suggests itinerary blocks using confirmed materials. | Show why each suggestion exists. |
| 5. Decide | Edits and saves an itinerary. | Can I trust this plan? | Keeps links back to source materials and unresolved gaps. | Make confidence and missing info visible. |

Draft:

TODO

## MVP Scope

What to write:

- The smallest version that proves the product loop.
- Include only must-have behavior.
- Connect every item to the user journey.

Starter questions:

- What is required to complete the loop once?
- Which manual steps are acceptable for the first version?
- What can be mocked, deferred, or simplified?

Example:

- User can add trip inputs to an inbox.
- System extracts candidate trip materials.
- User can accept, edit, or reject materials.
- Accepted materials can be used on a planning canvas.
- User can generate or assemble a basic itinerary from selected materials.

Draft:

TODO

## Success Metrics

What to write:

- Signals that the feature helps users.
- Prefer behavior and quality metrics over vanity metrics.
- Include one or two qualitative signals if needed.

Starter questions:

- What should users do more easily?
- What should take less time?
- What quality threshold matters?

Example:

- Percentage of inbox items reviewed and accepted.
- Time from first saved input to first itinerary draft.
- Percentage of itinerary items linked to confirmed materials.
- User-reported confidence in generated itinerary suggestions.

Draft:

- TODO

## Risks

What to write:

- Product, UX, technical, AI quality, trust, and scope risks.
- Include what could make the feature fail even if it technically works.

Starter questions:

- What might users misunderstand?
- What could the AI get wrong?
- What could create distrust?
- What part could become too complex?

Example:

- AI may extract incorrect places, dates, prices, or preferences.
- Users may not understand why a material appears on the canvas.
- Itinerary suggestions may feel generic if provenance is weak.
- The MVP may expand into full travel planning too early.

Draft:

- TODO

## Open Questions

What to write:

- Unknowns that affect product or technical decisions.
- Questions that need research, design, or implementation discovery.

Starter questions:

- What do we need to inspect in the current repo?
- What decision cannot be made yet?
- What assumption needs validation?

Example:

- What input types does Trip Inbox support first?
- What counts as a confirmed Trip Material?
- Should itinerary generation require only confirmed materials?
- Where should provenance be displayed?

Draft:

- TODO

## Implementation Notes

What to write:

- Early technical implications.
- Architecture, state, API, data, AI, testing, or rollout notes.
- Keep this lighter than a full system design doc.

Starter questions:

- What data objects are implied?
- What frontend states are needed?
- What AI behavior needs evals?
- What should be tested first?

Example:

- Define a Trip Material object with source/provenance metadata.
- Track review states: candidate, accepted, edited, rejected.
- Add eval cases for extraction/classification quality.
- Keep itinerary generation constrained to selected or accepted materials.

Draft:

TODO
