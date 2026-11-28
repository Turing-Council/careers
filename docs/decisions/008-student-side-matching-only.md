# ADR-008: Student-side matching only; never rank students for employers

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** PRV requirements

## Context

Ranking or filtering candidates for employers with AI counts as high-risk under the EU AI Act (employment, Annex III) and touches GDPR Article 22 on automated decisions. Turing Careers exists to help students, and partners pay the council, so the incentive to sell access to students must be ruled out in advance.

## Decision

Turing Careers ranks and filters postings for students. It never ranks, scores, filters or exposes students to employers or partners, never shares individual student data with them, and reports to partners only aggregate numbers with a minimum group size (for example "45 students saved your posting", shown only when the count is at least 10).

## Alternatives Considered

- **A CV book or candidate search for partners:** a sponsorship perk today, but it makes the platform high-risk AI and a talent marketplace. If the council wants it, it is a separate, opt-in product with its own DPIA.

## Consequences

The data model has no employer-facing access to students. Partner reports are aggregate only. The privacy notice can promise this plainly.

## Revisit Trigger

Only a council decision to build an opt-in candidate product, with legal review.
