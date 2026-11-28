# ADR-006: One action registry behind web, MCP and worker

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** MCP, APP and ADM requirements

## Context

In the personal platform, one registry of actions served the dashboard, the MCP server and a chat bot through the same `invoke()`. Every change wrote an audit row, and dangerous operations were impossible because no action for them existed. That kept agent behaviour safe whatever the prompt.

## Decision

All business operations live in `packages/core/actions`. Each action declares a name, an AI-facing description, zod input and output schemas, an access level (`public`, `student`, `admin`, `system`), whether it changes data, and its handler. Web route handlers and server actions, MCP tools and the worker all call `invoke(action, input, ctx)`. `ctx` carries the caller (visitor, anonymous agent, student, agent grant, calendar-feed token, admin, system), and `invoke` enforces access, validates input and output, scopes data to the caller and writes an audit row for every change. Actions that send email to third parties, submit applications or delete accounts are never exposed to agents.

## Alternatives Considered

- **Separate REST API and MCP layer:** two places for the same rules, so they drift.
- **MCP tools calling route handlers:** couples MCP to Next.js and doubles authentication.

## Consequences

One place to test rules and permissions. MCP tool descriptions are part of the code review. The registry needs a contract test that every action has a description, schemas and an access level.

## Revisit Trigger

A non-TypeScript service needs the same operations, which would need a network API in front of the registry.
