# ADR-002: Self-hosted Postgres 18 on Dokploy with encrypted R2 backups

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** OPS requirements, PRV requirements

## Context

The platform becomes multi-student, so the personal platform's single SQLite file no longer fits. Options were a managed EU Postgres (Neon, Aiven, Supabase in Frankfurt) or Postgres run by the council on its Dokploy host, as Turing Study plans. No Dokploy-managed database and no backups exist on the council host today.

## Decision

Postgres 18 as a service in the Turing Careers Dokploy stack, not exposed outside the Docker network. Continuous WAL archiving plus nightly base backups, encrypted client-side, to a Cloudflare R2 bucket with EU jurisdiction (tool chosen in the M0 spike; WAL-G or pgBackRest). A restore drill runs monthly and before every major upgrade. The schema stays plain Postgres (no vendor extensions beyond `pg_trgm` and `pgcrypto`), so moving to a managed provider later is a dump and a connection string.

## Alternatives Considered

- **Managed EU Postgres:** backups and point-in-time restore included, survives loss of the host; but adds a processor and a cost line, and moves student data off council-run infrastructure.
- **SQLite + Litestream (personal platform):** simplest, but a single writer and file-level tenancy don't suit many students and two processes.

## Consequences

The council owns backups and restore drills; [09-operations.md](../plan/09-operations.md) holds the runbook. The database shares a host with other services, so resource limits and disk alerts are required. Storing the backup encryption key outside the host (council password manager) is a launch blocker.

## Revisit Trigger

A failed restore drill, the host running out of headroom, or the council moving to a managed Postgres for Turing Study → reconsider managed EU Postgres.
