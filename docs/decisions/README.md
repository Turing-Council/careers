# Architecture Decision Records (ADRs)

Short, immutable records of significant technical choices for Turing Careers. Copy [`000-template.md`](000-template.md) for each new decision and reserve the number when the spike issue opens. Council-wide decisions made in Turing Study (Keycloak, hosting) apply here too unless an ADR below says otherwise.

| ID | Title | Status | Date |
|---|---|---|---|
| [000](000-template.md) | ADR Template | Template | 2026-11-28 |
| [001](001-career-core-in-study-style-monorepo.md) | Career-platform core in a Study-style monorepo | Accepted | 2026-11-28 |
| [002](002-self-hosted-postgres-on-dokploy.md) | Self-hosted Postgres 18 on Dokploy with encrypted R2 backups | Accepted | 2026-11-28 |
| [003](003-council-keycloak-dtu-only-at-launch.md) | Council Keycloak for sign-in; DTU accounts only at launch | Accepted | 2026-11-28 |
| [004](004-sanctioned-sources-link-out.md) | Sanctioned sources only; facts, own-words summary, link out | Accepted | 2026-11-28 |
| [005](005-student-data-and-ai-boundary.md) | Encrypted student profile; no server-side AI on personal data | Accepted | 2026-11-28 |
| [006](006-one-action-registry.md) | One action registry behind web, MCP and worker | Accepted | 2026-11-28 |
| [007](007-one-mcp-endpoint-mixed-auth.md) | One MCP endpoint; public tools anonymous, personal tools after OAuth | Accepted | 2026-11-28 |
| [008](008-student-side-matching-only.md) | Student-side matching only; never rank students for employers | Accepted | 2026-11-28 |
| [009](009-enrichment-job-queue-and-budget.md) | Posting enrichment through a Postgres job queue with a hard budget | Accepted | 2026-11-28 |
Smaller defaults (retention periods, alert cadence, closing rules, …) are listed as D1–D29 in [`working-defaults.md`](working-defaults.md); documents cite them as `D<n>`.

| 010 | Backup tool: WAL-G vs pgBackRest (reserved, M0 spike) | Proposed | |
| 011 | MCP protocol versions and SDK pin (reserved, M0 spike) | Proposed | |
| 012 | Transactional email provider for alerts (reserved, M2) | Proposed | |
