# Turing Careers

Student jobs, internships, thesis collaborations and graduate roles for DTU students, run by [Turing Council](https://github.com/Turing-Council). Browse without signing up, track your applications privately, or use it all from your own AI assistant over MCP.

> **Status:** M0 Foundations (Dec 2026). No application code yet: the plan, decisions and setup are in place so development can start. See [TODO.md](TODO.md) for the non-code blockers.

## What it does

1. **Public catalogue, no sign-up:** postings from employers' own job boards and council partners, with the filters DTU students need: *Danish required?*, hours per week and whether they fit the student work rules, role type, field, deadline. We link out to apply; we never copy the full ad.
2. **Personal section, DTU sign-in:** saved postings, an application tracker, saved searches with email alerts and calendar feeds, and an encrypted profile you own and can export or delete.
3. **Agent-first:** one MCP endpoint. Public tools work without login; personal tools work after you connect your assistant. Your assistant does the writing; Turing Careers runs no AI on your personal data.

## Stack

pnpm monorepo: `apps/web` (Next.js 16) + `apps/worker` (Node 24) + `packages/core` (actions, Drizzle, sources, enrichment, MCP) + `packages/tokens` (brand kit). Postgres 18 on the council's Dokploy host with encrypted backups to Cloudflare R2 (EU), and the council Keycloak for sign-in. See the [plan](docs/plan/README.md) and the [ADRs](docs/decisions/README.md).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Using a coding agent? It follows [AGENTS.md](AGENTS.md). Work is tracked on the org's **Turing Careers** GitHub Project and in [milestones](https://github.com/Turing-Council/careers/milestones).

## Licence

[MIT](LICENSE) © Turing Council
