# Backend Architecture

## Goal

Understand backend responsibilities well enough to design clear API, data, auth, and service boundaries.

## Core Skills

- API contracts
- Auth/session architecture
- Data modeling
- Service boundaries
- Background jobs
- Caching
- Rate limits
- Observability
- Error handling

## Evidence To Collect

- API contract docs
- Auth/session design docs
- Data model notes
- ADRs
- Failure-mode analysis
- Rollout plans

## Current Focus

Document Ecas auth/session architecture and connect frontend behavior to backend constraints.

## Practice Issues

| Issue | Repo | Status | Evidence |
|---|---|---|---|
| System Design: Auth/session architecture for Nuxt ecommerce | `caraseli02/Ecas` | Backlog | TODO |
| System Design: Trip Material provenance and AI memory architecture | `caraseli02/ai-travel-spatial-workspace` | Backlog | TODO |

## Review Questions

- What belongs in the client, API, database, or background worker?
- What is the contract between layers?
- What failures need explicit handling?
- What operational assumptions am I making?
