# TODO

Live tracking is on the **Turing Careers** GitHub Project and in issues. This file lists the non-code blockers that only the council can clear.

## Before M1 (public catalogue)

- [ ] Council approves the sourcing policy in [ADR-004](docs/decisions/004-sanctioned-sources-link-out.md) (no portal scraping, link out)
- [ ] Pick the first 30 companies from the council's Companies database and confirm which publish an ATS board
- [ ] `careers` and `careers-test` hostnames on `turingcouncil.com` in a council-owned Cloudflare account (2+ admins)
- [ ] Monthly AI enrichment budget agreed by the treasurer
- [ ] Privacy notice for the public site (no accounts yet: analytics and logs only)

## Before M2 (personal beta)

- [ ] Council Keycloak live at `id.turingcouncil.com` (delivered by Turing Study M0)
- [ ] GDPR data controller confirmed (the council as association, chairperson as contact) and records of processing updated
- [ ] DPIA for the personal section signed off
- [ ] Backup encryption key and profile key-encryption key stored outside the host (council password manager, 2+ holders)
- [ ] Transactional email sender with SPF, DKIM and DMARC on `turingcouncil.com`

## Outreach (any time)

- [ ] DTU Career Centre: access to student-job, thesis and student-assistant postings (their job bank has no public feed)
- [ ] DTU as sponsor for WAYF or DTU Entra ID sign-in (shared with Turing Study)
- [ ] The Hub and STAR (Jobnet): ask about feeds or API access
- [ ] Sponsorship team: how partner postings appear (labelled "Partner") and what partners may receive (aggregate numbers only, see [ADR-008](docs/decisions/008-student-side-matching-only.md))
- [ ] Owner of the "CPH Student Jobs Tracker" idea: merge into this project
