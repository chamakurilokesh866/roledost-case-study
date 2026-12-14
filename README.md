# Roledost — AI-Assisted Job Matching Platform 🎯

**Live product:** [roledost.app](https://roledost.app)

> **Scope note:** this repository is a **product case study**, not the source code. Roledost is a live product with a private codebase; this repo documents the problem, what I built, the product decisions, and a high-level architecture overview ([`architecture.md`](architecture.md)). No private code, credentials, or user data are included.

## The problem

Job hunting is broken in a specific way: candidates spray the same generic CV at hundreds of listings, most of which were never a real fit, while genuinely suitable roles get buried. Manual tailoring for every application doesn't scale, and job boards optimise for application volume, not match quality.

## What I built

Roledost is a resume-first job-matching platform:

1. **CV-first matching** — the candidate's CV is the starting point; real job listings are scored against it and shown with a **match score**, so fit is visible before applying.
2. **Weak matches are hidden** — listings below a 60% match threshold are filtered out instead of padding the feed, keeping the list short and relevant.
3. **Tailored applications, capped** — applications are tailored to the role, with a **10–30 per day cap** to keep quality high and avoid spam-style applying.
4. **Practical filters** — visa and language requirements are checked as part of matching (critical for international candidates in Germany), and likely **ghost jobs** (stale/fake listings) are filtered.

## Product decisions worth noting

- **Quality over volume:** the daily cap and the 60% floor are deliberate constraints. The product optimises for interviews per application, not applications sent.
- **Explainable scores:** a match score only helps if the candidate trusts it, so matching is grounded in the CV content and the listing's stated requirements (skills, language, visa) rather than a black-box rank.
- **Built for the Berlin/EU market first:** language-level and work-authorisation checks are first-class filters, because for international students and graduates they decide eligibility before skills do.

## Tech stack

- **Frontend / app:** Next.js, TypeScript, React
- **Backend / data:** Node.js APIs, PostgreSQL (Supabase)
- **AI:** LLM-assisted CV parsing, match scoring and application tailoring
- **Hosting / CI:** Vercel, GitHub

*(High-level overview only — see [`architecture.md`](architecture.md).)*

## My role

Solo builder: product definition, design, full-stack development, AI matching logic, deployment and iteration. Built while studying M.Sc. Data Science in Berlin and job-hunting myself — the product comes from a problem I personally have.

## What this demonstrates

- Shipping a live, end-to-end AI product (not a tutorial project)
- Product thinking: constraints, thresholds and trust in AI output
- Full-stack TypeScript + LLM integration + data modelling

---

**Author:** Lokesh Chamakuri — M.Sc. Data Science student, Berlin · [GitHub](https://github.com/chamakurilokesh866) · [LinkedIn](https://www.linkedin.com/in/lokeshchamakuri/)
