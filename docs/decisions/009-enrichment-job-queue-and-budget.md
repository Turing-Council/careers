# ADR-009: Posting enrichment through a Postgres job queue with a hard budget

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** ENR requirements

## Context

The filters students need most (Danish required, hours, role type, field) are rarely structured in the source. The personal platform's scrapers left "Danish required" empty on every posting, so its best filter returned nothing. An AI pass per posting fixes this once for everyone. The personal platform ran AI calls through a jobs table with per-task provider fallback, leases and backoff, which worked, but also showed failure modes: unbounded re-queue loops, and a worker running stale code.

## Decision

- Enrichment is a task in an `ai_jobs` table in Postgres, processed by `apps/worker`, one job per posting content version (by content hash) and prompt version, never per student.
- Providers are OpenAI-compatible endpoints configured per task as an ordered fallback chain, preferring EU-region processing. Postings are public data, but contact names and emails are stripped before sending.
- The model gets no tools. Posting text is fenced as untrusted input. Output is validated against a zod schema. Derived decisions (for example "fits the student work rules") are computed in code from extracted fields, not by the model.
- Each result records provider, model, prompt version and cost. A monthly hard budget stops new jobs when reached; postings then show unenriched facts.
- Retries are bounded (maximum attempts, exponential backoff); no path re-queues forever. Prompts change only with an eval run against a labelled set in `evals/`.

## Alternatives Considered

- **Rules and regex only:** free and predictable, but poor on Danish and English free text. Kept as a pre-filter and fallback.
- **A home worker using a personal AI subscription:** what the personal platform did; not acceptable for a council service (terms, availability, single person).

## Consequences

AI cost scales with postings, not students, and has a ceiling. Accuracy is measured, not assumed. A provider outage delays enrichment but never blocks the catalogue.

## Revisit Trigger

The monthly budget is regularly hit, or eval accuracy drops below the targets in [05-sources-and-enrichment.md](../plan/05-sources-and-enrichment.md).
