# ADR-005: Encrypted student profile; no server-side AI on personal data

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** PRO, PRV and MCP requirements

## Context

The personal platform's best features (tailoring, fit scoring) ran an AI model over the owner's CV. Doing that for every student would mean a DPIA for AI evaluation of people, a processor in an EU region (Anthropic's own API has no EU processing option), and an AI bill that grows with every student. Students who use Claude or ChatGPT already have a capable assistant.

## Decision

- Turing Careers stores a **structured profile** per student (education, experience, skills, languages, with stable item IDs) **encrypted at the application level**: one data key per student, wrapped by a key-encryption key held outside the database. Free-text tracker notes are encrypted with the same key.
- Turing Careers runs **no AI model on personal data** (profiles, tracker notes, saved searches). Enrichment runs only on postings.
- The student's **own AI assistant** reads the profile and postings through MCP, after the student grants it access, and does the matching and writing.
- The platform offers **deterministic** help that needs no AI: skill-overlap filters, deadline reminders and the **claim check**, which verifies that every claim in a tailored text cites an item in the student's own profile.

## Alternatives Considered

- **No profile at all:** the least data, but no claim check and no profile-based filters.
- **Server-side AI on CVs:** works for students without an assistant, but needs a DPIA, an EU-region model and a growing budget.

## Consequences

Students without an AI assistant get filters and tracking, not generated text. A data breach of the database alone does not expose profiles. Key rotation and loss procedures are part of operations. Sending a profile to an AI client is the student's choice under their grant, and the privacy notice explains it.

## Revisit Trigger

The council wants generated text for students without assistants and has budget, an EU-region model and a completed DPIA.
