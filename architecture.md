# Roledost — Architecture Overview

> High-level overview for portfolio purposes. This describes the system's shape, not implementation details, and contains no private code, credentials, or infrastructure secrets.

## System shape

```
┌────────────────┐      ┌──────────────────────┐      ┌─────────────────┐
│  Candidate     │      │  Next.js app         │      │  PostgreSQL     │
│  (browser)     │─────▶│  (UI + API routes)   │─────▶│  (Supabase)     │
└────────────────┘      └──────────┬───────────┘      └─────────────────┘
                                   │
                    ┌──────────────┼──────────────────┐
                    ▼              ▼                  ▼
             ┌────────────┐ ┌─────────────┐  ┌────────────────┐
             │ CV parsing │ │ Match       │  │ Job listings   │
             │ (LLM)      │ │ scoring     │  │ ingestion +    │
             └────────────┘ │ (LLM +      │  │ ghost-job      │
                            │  rules)     │  │ filtering      │
                            └─────────────┘  └────────────────┘
```

## Core flows

1. **Onboarding:** candidate uploads a CV → parsed into structured profile data (skills, experience, languages, work authorisation).
2. **Matching:** listings are scored against the profile; visa/language eligibility is checked with rules, skill fit with LLM-assisted scoring. Matches below 60% are hidden.
3. **Application:** for a chosen role, a tailored application is drafted from the CV + listing; submissions are capped at 10–30/day per candidate.
4. **Freshness:** listings are checked for staleness signals so ghost jobs are filtered before they reach candidates.

## Key design choices

- **Rules + LLM hybrid:** hard eligibility (visa, language level, location) is deterministic rules; fuzzy skill-fit judgement is LLM-assisted. This keeps scores explainable and avoids an LLM overruling a hard requirement.
- **Thresholds as product policy:** the 60% match floor and daily application cap live as explicit product parameters, so they can be tuned without code changes to the matching core.
- **Single-stack deployment:** Next.js on Vercel with Supabase/PostgreSQL keeps the operational surface small for a solo builder, while leaving a clean path to split services later.

## Data model (conceptual)

- `candidates` — profile, parsed CV, preferences, eligibility attributes
- `listings` — role, company, requirements, language/visa attributes, freshness signals
- `matches` — candidate × listing score, threshold outcome, explanation factors
- `applications` — tailored draft, status, daily-cap accounting
