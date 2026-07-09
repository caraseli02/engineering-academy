# PRD Draft: Trip Inbox -> Canvas -> Itinerary

Related issue: `caraseli02/ai-travel-spatial-workspace#133`

## Problem

As a budget traveler, I often compare many hotels, flights, places, and activities before deciding what is worth keeping.

Today this research ends up scattered across browser tabs, saved links, screenshots, notes, and messages. I often lose good options, forget why I saved something, or repeat the same research later.

I need a way to quickly save travel research, extract the useful details, compare options, and turn confirmed materials into an itinerary without losing the original sources.

## User

Budget-conscious travelers planning a trip across multiple tabs, websites, notes, screenshots, and messages.

## Job To Be Done

When I find a hotel, flight, place, restaurant, or activity that might be useful for a trip, I want to save it into one workspace and have the system extract the important details, so I can compare options later and build an itinerary without repeating the same research.

## Goals

- Make it easy to save trip research from links, notes, screenshots, and reservations.
- Preserve the original source so the user can return to it later.
- Extract useful travel details such as title, location, dates, price, category, and notes.
- Help the user review, organize, and compare saved options.
- Use AI to suggest organization and itinerary ideas while keeping the user in control.

## Non-Goals

- Booking flights, hotels, or activities inside the app.
- Full collaborative trip planning.
- Fully autonomous itinerary generation without user review.
- Supporting every possible travel website in the first version.
- Advanced budget optimization.
- Real-time price tracking.

## User Journey

| Phase                    | User action                                                                     | User question                                  | System behavior                                                      | Opportunity                                                     |
| ------------------------ | ------------------------------------------------------------------------------- | ---------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------- |
| 1. Find option           | User finds a hotel, flight, place, or activity in a browser tab or another app. | Is this option worth saving for later?         | No system behavior yet.                                              | Make saving fast from any source.                               |
| 2. Save input            | User sends the link, note, or screenshot into Trip Inbox.                       | Did the app capture the useful details?        | System stores the source and extracts key travel information.        | Show what was extracted and keep the original source.           |
| 3. Review saved material | User checks the extracted title, price, location, dates, and notes.             | Is this correct and useful?                    | System marks the item as candidate trip material.                    | Let the user accept, edit, or reject quickly.                   |
| 4. Compare options       | User reviews multiple saved materials for the same trip.                        | Which option is better for my budget and plan? | System groups related hotels, flights, places, and activities.       | Help the user compare by price, location, date, and relevance.  |
| 5. Build trip context    | User moves useful materials into the trip workspace/canvas.                     | How do these saved things fit together?        | System organizes materials around the trip plan.                     | Make relationships visible: stay, transport, activities, notes. |
| 6. Create itinerary      | User asks for an itinerary or manually assembles one from saved materials.      | What plan makes sense from what I saved?       | System suggests itinerary items based on confirmed materials.        | Show why each suggestion was included.                          |
| 7. Revisit later         | User returns later to continue planning.                                        | What did I already find and decide?            | System keeps saved materials, decisions, and source links available. | Avoid repeated search work and help compare new options.        |

## MVP Scope

- User can add a travel-related link, note, or screenshot to Trip Inbox.
- System saves the original source so the user can return to it later.
- System extracts basic travel information such as title, location, price, date, category, and notes when available.
- User can review extracted information and accept, edit, or reject it.
- Accepted items become Trip Materials.
- User can view saved Trip Materials in one workspace/canvas.
- User can compare saved options by basic fields like price, location, date, and category.
- User can create a simple itinerary draft using accepted Trip Materials.
- Itinerary items keep a link back to the original saved material.

## Success Metrics

- At least 90% of saved links, notes, screenshots, and reservations are stored with their original source.
- At least 80% of supported saved items extract a useful title, category, and source reference.
- User can review, edit, accept, or reject extracted Trip Materials before they are used in the itinerary.
- User can return later and understand what was saved, what was accepted, and where each item came from.
- AI suggestions include enough source context for the user to understand why each suggestion was made.

## Risks

- AI may extract incorrect prices, dates, locations, or categories.
- AI may remove, overwrite, or hide information the user wanted to keep.
- Users may trust itinerary suggestions too much if provenance is unclear.
- The product could become too broad if it tries to support booking, collaboration, price tracking, and full itinerary automation in the MVP.
- Some travel websites may block scraping or provide inconsistent metadata.
- The mobile flow may become too complex if review actions require too many taps.

## Open Questions

- What is the minimum set of review actions needed on mobile?
- Which input types should be supported first: links, notes, screenshots, reservations, or pasted text?
- What fields are required for a valid Trip Material?
- Should the user confirm every extracted item before it can be used in an itinerary?
- Where should provenance be shown: Inbox, Canvas, Itinerary, or all three?
- What should happen when extraction confidence is low?
- What websites or travel sources should be tested first?

## Implementation Notes

- Define a `TripMaterial` concept with source/provenance metadata.
- Track extraction and review states: `candidate`, `accepted`, `edited`, `rejected`.
- Preserve the original source link or uploaded input for every saved item.
- Keep itinerary generation constrained to accepted Trip Materials in the MVP.
- Add confidence or warning UI for low-confidence extraction.
- Add eval/test cases for common input types: hotel link, flight reservation, activity page, freeform note, and screenshot.
- This PRD should feed the follow-up system design issue for Trip Material provenance and AI memory architecture.
