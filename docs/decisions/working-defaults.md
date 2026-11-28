# Working defaults (D1–D29)

Smaller decisions adopted on 2026-11-29 while the plan was consolidated, so that every document says the same thing. They are not ADRs: each one is a default the careers lead or the council can change. To change one, edit it here, then update every document that cites it (`grep -rn "D<n>" docs`). If a change is costly to reverse, write an ADR instead.

| ID | Default |
|---|---|
| D1 | Inactive accounts: deleted 24 months after last web sign-in or MCP use; warning email 30 days before. |
| D2 | Activity/audit log retention: 12 months. |
| D3 | Server/application logs: 14 days, no personal data. |
| D4 | Fetched ad text (for enrichment only): deleted once enrichment is applied or finally fails, at most 14 days. |
| D5 | Backups: 30-day retention, R2 lifecycle backstop at 35 days; erasure reaches backups "within 35 days"; erasure ledger re-applied after any restore. |
| D6 | Closed postings: kept 12 months; each application keeps its own copy of title, company and link. |
| D7 | Postgres row-level security is in V1 for every table with user_id (from M2 when personal tables arrive), as designed in 02/03 (three DB roles, forced RLS, CI test). 06 must say so (not "not in V1"). |
| D8 | Tracker notes encrypted with the same per-student key as the profile (ADR-005 updated). |
| D9 | Sources: defined in a versioned config file; a new company board on an existing kind = small PR following the 05 checklist; a new source kind/portal = human approval + sanctioned-list update. Admin UI can pause / resume / run now only (no source CRUD in V1). |
| D10 | Admin sign-in before Keycloak: /admin behind Cloudflare Access (one-time PIN) on the council Cloudflare account; switch to Keycloak group careers-admin when live. |
| D11 | Student = any verified DTU account (students and staff). Domains: dtu.dk (student s######@dtu.dk addresses) and student.dtu.dk only if DTU still issues it. |
| D12 | MCP token audience = canonical MCP URL (resource indicator); `careers-mcp` is the Keycloak client representing the resource. Challenge per client: HTTP 401 + WWW-Authenticate (Claude) / in-result challenge (ChatGPT); pinned in ADR-011 spike. |
| D13 | Caller kinds in ctx: visitor, anonymous agent, student, agent grant, calendar-feed token, admin, system. |
| D14 | "Operator" = council member with host/DB/backup access (infra role, not an app role). In Names table. |
| D15 | NFR prefix for non-functional requirements (01 uses NFR-xx). |
| D16 | Tracker accepts manual applications for jobs found elsewhere (title, company, link, deadline; nothing fetched). M2. |
| D17 | Partner postings: entered by the council (admin) from a built-in `partner` source; "Partner" label everywhere; optional labelled strip of ≤ 3 on the home page; never boosted in search, sort, alerts or MCP; no partner self-submission in V1. |
| D18 | Agents cannot edit the profile in V1; a prompt produces an import file the student reviews and imports on the web. |
| D19 | Enrichment budget default: hard cap DKK 300/month, alerts at 50/80/100 % (treasurer confirms). |
| D20 | Closing rule: deadline passed by 3 days, or 404/410, or explicit expired marker; failing source never closes; 30 % closure circuit breaker. |
| D21 | robots.txt unreachable (5xx/network) => treat as disallow (RFC 9309). |
| D22 | Alerts: daily digest by default, at most one combined email per day, none when nothing new. |
| D23 | Web session: 14 days idle, 30 days absolute; re-auth within 15 min for sensitive actions (export, delete, revoke). |
| D24 | Takedown intake: "Report a problem" link on posting pages (no account) + site contact address + GitHub private form; all land in /admin/postings; act within 24 h. |
| D25 | Analytics: council-shared cookieless instance if live, else server-side counts only (row added to "not used yet"). |
| D26 | Work-rules fit computed against monthly/seasonal limits (90 h/month Sep–May, full time Jun–Aug for state-approved programmes; 112.5 h/month for professional master's; verify with SIRI); values fits / summer_only / exceeds / null. Never the 20 h/week rule. |
| D27 | Unknown values are null (displayed "Not stated"); language requirement enum required / preferred / not_required / null. |
| D28 | Restore drill runs on council infrastructure, never on GitHub-hosted runners. |
| D29 | Inherited code: the author may contribute small well-tested modules (safe fetch, deadline parser, URL normaliser, claim check) under MIT via normal PRs with synthetic fixtures; everything else is re-implemented from the patterns. |
