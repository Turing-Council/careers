# ADR-001: Career-platform core in a Study-style monorepo

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** M0 scaffold

## Context

Two precedents exist. A council member's personal job platform (one Next.js 16 app plus a worker process, Drizzle, zod, the MCP SDK) already has the patterns this project needs: one action registry behind UI and MCP, an AI job queue, source adapters, a safe HTTP client. Turing Study uses a pnpm monorepo with Next.js in front and an AdonisJS API ([study ADR-002](https://github.com/Turing-Council/study/blob/main/docs/decisions/002-two-services-one-monorepo.md)). The council wants shared tooling across projects; this team is small.

## Decision

A pnpm monorepo in Turing Study's layout, with the personal platform's stack inside it:

- `apps/web`: Next.js 16 (App Router), Tailwind 4, shadcn/ui. Pages, route handlers and the `/mcp` endpoint. Thin: no business logic.
- `apps/worker`: Node 24 process for scheduled and queued work.
- `packages/core`: framework-free TypeScript with all business logic (zod schemas, action registry, Drizzle schema and migrations, sources, enrichment, MCP server, auth checks, privacy).
- `packages/tokens`: brand-kit tokens, as in Turing Study.

Shared with Turing Study: Node 24 LTS, pnpm, one lockfile, `just` as the task runner, Postgres 18, Keycloak, Dokploy, GHCR images, Conventional Commits.

## Alternatives Considered

- **Exactly Turing Study's stack (Next.js + AdonisJS):** most consistent across the council, but every proven pattern would be rewritten in Adonis, and there would be two frameworks to learn.
- **One Next.js app without a monorepo:** fastest to start, but the worker and MCP server would depend on Next internals and be hard to share with Turing Study later.

## Consequences

The inherited patterns port directly. `packages/core` must never import from `next` or `apps/*`; CI enforces this with a lint rule. Council developers learn one framework fewer than in Turing Study, but there is no AdonisJS knowledge sharing between the two projects.

## Revisit Trigger

Turing Study and Turing Careers decide to share an API service, or `apps/web` route handlers start to hold business logic that cannot move into `packages/core`.
