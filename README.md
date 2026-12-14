![Roledost](assets/banner.svg)

# Roledost — AI-Assisted Job Matching Platform 🎯

**Live product:** [roledost.app](https://roledost.app) · A WiseNtry product · Currently in beta

![Roledost live site](https://image.thum.io/get/width/1280/crop/800/https://roledost.app)

> **Scope note:** this repository is a **product case study**, not the source code. Roledost is a live product with a private codebase; this repo documents the problem, what I built, the product decisions, and a high-level architecture overview ([`architecture.md`](architecture.md)). No private code, credentials, or user data are included.

## About Roledost

**Tailored applications to real jobs — 10–30 a day, from your CV.**

Roledost matches your resume to real listings. On a paid plan, AI and a specialist send tailored applications within your daily cap. You only answer questions we cannot know from your profile. We do not invent experience, and we do not promise a job.

### How it works

1. **Upload your resume** — PDF or DOCX. We read what is in the file and ask you to confirm it before anything else opens.
2. **We match real jobs** — listings come from public boards and company career pages in the country you choose. Matches under 60% stay hidden.
3. **AI and a specialist apply** — a paid plan sends 10, 20, or 30 tailored applications a day, depending on the plan. The cap is enforced.
4. **You answer only the unknown** — if a form asks for something not on your confirmed profile, we stop and ask you. We do not guess.
5. **Interviews get scheduled** — when a company invites you, the interview is tracked in your account.

### Features

- **Resume-first profile** — onboarding starts with your CV, presented as a concise two-page CV you correct before anything is sent
- **A score on every match** — match percentage, why it fits, and which skills are missing
- **Visa and language check** — sponsorship, language requirements and local job wording compared with your profile
- **Ghost-job filter** — listings scored for age, reposts, missing salary/contact and stale sources; high scores hidden
- **Approval mode** — require a yes/no before each application, or let automatic sending run within the cap
- **Interview prep** — prep pack and scored practice interview tied to a real booked interview
- **Your data, exportable** — export or delete your account data from Settings

### Plans

Starter €99/mo (10 applications/day) · Pro €149/mo (20/day) · Premium €249/mo (30/day), plus a €9 one-off profile check credited to the first month. Cancel any time from billing.

## The problem

Job hunting is broken in a specific way: candidates spray the same generic CV at hundreds of listings, most of which were never a real fit, while genuinely suitable roles get buried. Manual tailoring for every application doesn't scale, and job boards optimise for application volume, not match quality.

## Product decisions worth noting

- **Quality over volume:** the daily cap and the 60% floor are deliberate constraints. The product optimises for interviews per application, not applications sent.
- **Questions, not inventions:** unknown screening questions come back to the candidate. Nothing on an application is invented — trust is the product.
- **Explainable scores:** a match score only helps if the candidate trusts it, so matching is grounded in the CV content and the listing's stated requirements (skills, language, visa) rather than a black-box rank.
- **Built for the Berlin/EU market first:** language-level and work-authorisation checks are first-class filters, because for international students and graduates they decide eligibility before skills do.
- **No success-rate claims:** Roledost promises applications within the cap to roles that match — not an interview, a visa, or an offer.

## Tech stack

- **Frontend / app:** Next.js, TypeScript, React
- **Backend / data:** Node.js APIs, PostgreSQL (Supabase)
- **AI:** LLM-assisted CV parsing, match scoring and application tailoring, with human specialist review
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
