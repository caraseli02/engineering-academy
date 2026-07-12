# Reflection: Narrowing the Trip Material MVP

Related issue: `caraseli02/ai-travel-spatial-workspace#133`

## What changed

My first draft tried to cover capture, extraction, review, comparison, Canvas organization, and itinerary creation. During review, I realized that this combined several product hypotheses and would not tell me which part created value.

I narrowed the first validation to one loop:

```text
Find useful travel information
-> save it in Wayfarer
-> return later
-> understand what was saved
-> reopen the original source
```

## Trade-off I chose

I chose dependable capture and recovery before AI enrichment. The first validation accepts pasted URLs and text inside an existing Trip. It does not require website fetching, AI extraction, screenshots, Spatial Canvas promotion, or itinerary generation.

This makes the test less impressive as a feature demo, but more useful as product evidence. If users cannot recover saved Trip Material, adding AI or planning features would only add complexity around an unproven foundation.

## Product Engineering lesson

An MVP should test the smallest risky assumption, not include every step in the long-term product vision. The full Wayfarer journey can still move from Trip Material to Canvas Cards and itinerary decisions later. The first test only asks whether Wayfarer prevents useful travel research from being lost.

## AI Product Engineering lesson

AI is not required in every first version of an AI-native product. Capture should remain deterministic and reliable. AI labeling or extraction can become a separate experiment after there is a baseline for recognizing and recovering saved material.

## Evidence of success

The first success criterion is that four of five participants can save a URL or note, leave or reload Wayfarer, return to the same Trip, find the saved Inbox Item, and explain what it represents without assistance. Participants working with a URL can additionally reopen the correct original source.

The technical guardrail is that every tested source URL and traveler-supplied note survives a Trip Repository save/load round trip unchanged.
