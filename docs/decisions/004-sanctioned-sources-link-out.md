# ADR-004: Sanctioned sources only; facts, own-words summary, link out

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** SRC and ENR requirements

## Context

Copying a job portal's data is the main legal risk for an aggregator. EU case law treats indexing a job-ad database as possible infringement of the database right even with links back (CV-Online v Melons, C-762/19), and short extracts of text can be protected by copyright (Infopaq, C-5/08). Danish portals enforce this; some block cloud servers on purpose. The personal platform worked around such a block with a home IP, which a council service must not do. Details: [research/legal.md](../research/legal.md).

## Decision

Postings come only from:

1. **Employer ATS job boards** that publish open APIs or feeds (for example Greenhouse, Lever, Teamtailor, HR-Manager) for companies we list.
2. **Employers' own career pages** that publish `JobPosting` structured data, including career sites their ATS vendor hosts for them, fetched politely and respecting `robots.txt`.
3. **Partner postings** entered by the council for partners (partner self-submission is a later feature).
4. **Portals or institutions only with written permission** (for example DTU Career Centre, The Hub, Jobnet via STAR).

We store facts (title, company, location, dates, role type, hours, language requirement, link), a summary written by our enrichment in our own words, and the source URL. We do not republish full ad text and do not show quotes longer than one short sentence. Every posting links out to apply. Takedown requests are honoured within 24 hours.

## Alternatives Considered

- **Scrape the big portals (Jobindex, StuderendeOnline, LinkedIn, JobTeaser):** most coverage, but legally risky, against their terms, and fragile.
- **Only partner postings:** safest, but too few postings to be useful to students.

## Consequences

A new source kind or portal needs human approval and an update to the sanctioned list in [05-sources-and-enrichment.md](../plan/05-sources-and-enrichment.md); adding another company's board on an existing kind is a small PR to the sources config that follows the checklist there. Coverage depends on the company list and partnerships. That turns into council work (outreach), tracked outside the code. Adapters stay small and testable with fixtures. The full ad text may be fetched for enrichment but is stored only as long as enrichment needs it.

## Revisit Trigger

A portal grants written permission, or a lawyer's review allows more.
