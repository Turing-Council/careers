# Turing Careers: plan overview

Turing Careers helps DTU students find student jobs, internships, thesis collaborations and graduate roles that actually fit them, and keep track of their applications, from the browser or from their own AI assistant.

This file is the entry point to the plan. It fixes the scope, the names and the roadmap; the numbered documents go into detail. When documents disagree, this file, the [ADRs](../decisions/README.md) and the [working defaults](../decisions/working-defaults.md) (cited as `D1`–`D29`) win; fix the other document.

## Why this exists

- Students find jobs across many portals, most in Danish, and can't tell quickly whether a posting needs Danish, how many hours it means, or whether an international student may legally take it.
- Students increasingly search and write with AI assistants, but those assistants have no reliable, DTU-relevant job data.
- Turing Council's partners want to reach DTU students; the sponsorship packages already promise a job board.

The design grows out of a council member's personal job-search platform, which proved the patterns in [research/inherited-patterns.md](../research/inherited-patterns.md). This project generalises them to every DTU student.

## Scope (V1)

Two tiers on one site, plus agent access to both.

1. **Public catalogue (no sign-up).** Postings from sanctioned sources, with facets that matter to DTU students: role type, field, *Danish required?*, hours per week and whether they fit the student work rules (checked against the monthly and seasonal limits, not a weekly rule of thumb), location, deadline and company. Each posting shows facts plus a short summary in our own words and links out to apply. Company pages, a deadline calendar feed and a plain-language "work rules for international students" page.
2. **Personal section (DTU sign-in).** Saved postings and an application tracker with history (also for jobs found elsewhere, entered by hand), saved searches with email alerts and a personal calendar feed, an encrypted structured profile (education, skills, experience) the student owns and can export, and a privacy centre (export, delete, connected agents, activity log).
3. **Agent access (MCP).** One MCP endpoint. Public tools (search, posting details, companies, deadlines) work without login; personal tools (tracker, saved searches, profile, claim check) work after OAuth through the council login. The student's own assistant does the writing: Turing Careers runs no AI on personal data.
4. **Council tools.** An admin area for curating companies, pausing and re-running sources (new sources arrive by PR to the sources config), entering partner postings, watching source health and the enrichment budget, and handling takedowns.

### Out of V1 (see [ideas backlog](08-ideas-backlog.md))

Company self-service portal, anything that shows students to employers, community statistics, CV PDF checks, Danish writing help, web push, native apps. Thesis ideas from supervisors stay on Turing Study's board; Turing Careers links to it.

## Principles

1. **Legal sourcing only.** No scraping of job portals and no getting around blocks. Store facts, a summary in our own words and a link, never the full ad text ([ADR-004](../decisions/004-sanctioned-sources-link-out.md)).
2. **Agent-first, AI-light.** Every capability is an action that the web UI, the MCP server and the worker all share. Turing Council pays for AI once per posting, never per student ([ADR-006](../decisions/006-one-action-registry.md), [ADR-009](../decisions/009-enrichment-job-queue-and-budget.md)).
3. **Students own their data.** Minimal collection, encrypted profile, export and delete in two clicks, no AI on personal data on our side, never ranking students for anyone ([ADR-005](../decisions/005-student-data-and-ai-boundary.md), [ADR-008](../decisions/008-student-side-matching-only.md)).
4. **Boring, small, council-maintainable.** One TypeScript codebase, Postgres, one host. Add a service only when the "not used yet" table below says so.

## Architecture in one picture

```
 Browser ─┐                                  ┌─ Keycloak (id.turingcouncil.com, shared council login)
 AI agent ┼─► Cloudflare ─► apps/web (Next.js 16)
 (MCP)    ┘                 │  public pages · /me · /admin · /mcp · /api
                            ▼
                      packages/core  ◄── apps/worker (scheduler: sources, enrichment, alerts, purge)
              actions · db · sources · enrich · mcp · auth · privacy
                            ▼
                     Postgres 18 (Dokploy) ──► encrypted backups to Cloudflare R2 (EU)
```

- `apps/web`: Next.js 16 (App Router), Tailwind 4, shadcn/ui with brand-kit tokens. Pages and route handlers are thin: they call actions from `packages/core`. Backend-for-frontend: sign-in tokens never reach the browser.
- `apps/worker`: a long-running Node 24 process from the same codebase: source runs, enrichment jobs, alert digests, retention purges.
- `packages/core`: framework-free TypeScript holding all business logic: domain schemas (zod), the action registry, Drizzle schema and migrations, source adapters, the safe HTTP client, the enrichment queue, the MCP server, token checks, privacy helpers and email.
- `packages/tokens`: brand-kit colours and fonts as a Tailwind theme, the same as Turing Study.
- Postgres 18 on the council's Dokploy host, backed up encrypted to R2 in the EU ([ADR-002](../decisions/002-self-hosted-postgres-on-dokploy.md)). Hostnames: `careers.turingcouncil.com`, `careers-test.turingcouncil.com`.

Details: [02-architecture.md](02-architecture.md), [03-data-model.md](03-data-model.md), [04-mcp-and-auth.md](04-mcp-and-auth.md), [05-sources-and-enrichment.md](05-sources-and-enrichment.md).

### Not used yet, and when to add it

| Tool | Add when |
|---|---|
| Redis | Postgres-backed rate limits or sessions get slow |
| Meilisearch / OpenSearch | `pg_trgm` + Postgres full-text search gets slow or too weak |
| pgvector | semantic search over postings is wanted (postings only, never profiles) |
| A queue service (pg-boss, BullMQ) | the Postgres job table plus worker loop is not enough |
| Sentry (EU region) | the first beta users arrive (M2) |
| Cookieless analytics | the council's shared instance (planned by Turing Study) is live; until then, server-side page counts only |
| Kubernetes | never |

## Names (use these everywhere)

| Term | Meaning |
|---|---|
| **Posting** | One opportunity (job, internship, thesis, graduate role) after de-duplication. Public data. |
| **Company** | An employer. Seeded from the council's Companies database (without contact people). |
| **Source** | Where postings come from: an ATS board, a feed, or manual partner entry. Each has an adapter. |
| **Source run** | One fetch of one source, with counts and errors. Drives source health. |
| **Enrichment** | The AI pass that extracts language requirement, hours, role type, fields and our own summary from a posting, once per posting version. |
| **Partner posting** | A posting the council enters for a sponsor or partner. Labelled as such in the UI. |
| **Student** | A signed-in user: any verified DTU account (students and staff). Visitors are anonymous. |
| **Application** | A student's tracked posting with a status and history. Private. |
| **Saved search** | A student's stored filters, with optional alerts and a calendar feed. |
| **Profile** | A student's structured CV data (education, experience, skills), encrypted. Private. |
| **Action** | One business operation in the core registry, used by web, MCP and worker. |
| **Tool** | An action exposed over MCP. |
| **Grant** | A student's authorisation of an AI client (an OAuth connection), visible and revocable. |
| **Admin** | A member of the council careers team (Keycloak group `careers-admin`; behind Cloudflare Access until Keycloak is live). |
| **Operator** | A council member with access to the Dokploy host, the database or the backups. An infrastructure role, not an app role. |

Application statuses: `saved → preparing → applied → interviewing → offer → accepted`, with exits `rejected`, `withdrawn`, `expired`.

Role types: `student_job`, `internship`, `thesis`, `graduate`, `part_time`, `volunteer`.

Requirement ID prefixes in [01-requirements.md](01-requirements.md): `PUB` public catalogue, `SRC` sources, `ENR` enrichment, `APP` tracker, `PRO` profile, `ALR` alerts and feeds, `MCP` agent access, `AUTH` sign-in, `ADM` council tools, `PRV` privacy and security, `OPS` operations, `UX` cross-cutting UX, `NFR` non-functional.

## Documents

| Doc | What's in it |
|---|---|
| [01-requirements.md](01-requirements.md) | Every requirement with ID, priority, milestone and origin |
| [02-architecture.md](02-architecture.md) | Packages, runtime processes, request and data flows, the action registry, error handling, testing |
| [03-data-model.md](03-data-model.md) | Tables, tenancy, encryption, retention, migrations |
| [04-mcp-and-auth.md](04-mcp-and-auth.md) | Keycloak sign-in, OAuth for agents, the MCP tool catalogue, rate limits, agent safety |
| [05-sources-and-enrichment.md](05-sources-and-enrichment.md) | Sourcing policy, adapters, de-duplication, closing rules, enrichment, budget, evals |
| [06-privacy-and-security.md](06-privacy-and-security.md) | GDPR roles, DPIA outline, threat model, retention, incident handling |
| [07-ux.md](07-ux.md) | Information architecture, key journeys, pages, accessibility, brand, copy |
| [08-ideas-backlog.md](08-ideas-backlog.md) | Ideas beyond V1, with the reason each one waits |
| [09-operations.md](09-operations.md) | Environments, deploy, backups and restore, monitoring, runbooks |
| [../research/](../research/README.md) | Condensed research: landscape, legal, MCP, inherited patterns |

## Roadmap

| Milestone | Dates | Exit criteria |
|---|---|---|
| M0 Foundations | 1 Dec 2026 – 10 Jan 2027 | Monorepo scaffold, CI as a required check, Postgres + migrations, local stack with one command, test environment deploys on merge, action registry with one public MCP tool callable from Claude, first ATS adapter with fixtures. Kept small: overlaps December exams. |
| M1 Public catalogue | 11 Jan – 28 Feb 2027 | ≥ 30 companies on sanctioned sources, ≥ 200 live postings, enrichment live with "Danish required" accuracy ≥ 90 % on the eval set, catalogue + posting + company pages, deadline feed, public MCP tools, admin source health and partner postings, privacy notice. Soft launch at TechConnect (3 Mar 2027). |
| M2 Personal beta | 1 Mar – 25 Apr 2027 | DTU sign-in through council Keycloak, tracker, saved searches + email alerts, encrypted profile with import/export, personal MCP tools over OAuth, claim check, privacy centre, DPIA signed off, restore drill green, 50 beta students, no P1 bug for 7 days. |
| M3 Launch | 26 Apr – 31 May 2027 | Accessibility audit (0 serious axe violations on key routes), security review, "use it from your AI assistant" guides, partner posting flow agreed with the sponsorship team, launch before the summer-job season. |

M2 depends on the council Keycloak that Turing Study delivers in its M0. If Keycloak slips, M1 is unaffected: the public catalogue needs no sign-in, and the admin area sits behind Cloudflare Access (one-time PIN) until Keycloak is live.

## Process

See [CONTRIBUTING.md](../../CONTRIBUTING.md) and [AGENTS.md](../../AGENTS.md): one issue = one agent run = one small PR, CI is the gate, every PR is reviewed by someone other than its author. Work is tracked on the org's **Turing Careers** GitHub Project and in milestones. Council-facing notes, research and decisions logs live on the project's Notion page; the repository is the source of truth for anything technical.
