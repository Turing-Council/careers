# Legal research

**Not legal advice. As of 2026-11-28.**

The legal points behind the sourcing policy ([ADR-004](../decisions/004-sanctioned-sources-link-out.md)), the data boundary ([ADR-005](../decisions/005-student-data-and-ai-boundary.md)), student-side matching ([ADR-008](../decisions/008-student-side-matching-only.md)) and [06-privacy-and-security.md](../plan/06-privacy-and-security.md). Settled law (court holdings, GDPR articles) is stated plainly. Facts found by web research and not yet confirmed by a second source are marked "per research on 2026-11-28; verify". Check those before they drive code or user-facing copy.

## Summary

| Question | Short answer | What the plan does |
|---|---|---|
| Can we copy job ads from portals? | Risky. A portal's database right covers indexing and storing its ads, even with links back. Ad text can be copyright. Terms can forbid scraping | Sanctioned sources only; facts, our own summary and a link ([ADR-004](../decisions/004-sanctioned-sources-link-out.md)) |
| Who is responsible for student data? | The association itself is controller; there is no small-association exemption | The council is controller; records, DPIA, DPAs ([06](../plan/06-privacy-and-security.md#gdpr-roles)) |
| Do we need a DPIA? | Very likely if we hold profiles and let agents read them; certain if AI evaluated people | DPIA signed before M2 |
| Can postings go to a US AI provider? | Postings are public and stripped of contacts, so the transfer question is small; the US framework faces a pending challenge | Prefer EU-region endpoints for enrichment ([ADR-009](../decisions/009-enrichment-job-queue-and-budget.md)) |
| Does the AI Act apply? | AI that ranks or filters candidates, or targets job ads, is high-risk. AI that classifies postings is not | Never rank students; no AI targeting ([ADR-008](../decisions/008-student-side-matching-only.md)) |
| How many hours may international students work? | Students in state-approved programmes (DTU included): 90 hours a month from September to May, full time in June to August | "Fits student work rules" facet with a disclaimer, never individual advice |

## Job ads: database right, copyright and terms

### Database right

- **CV-Online Latvia v Melons (C-762/19, 3 June 2021).** A job-ad search engine that indexes a freely accessible job-ad site, keeps copies and lets users search them performs "extraction" and "re-utilisation" under the Database Directive. The site's maker can stop it if it harms the maker's substantial investment in obtaining, verifying or presenting the data. Linking back to the source was not a safe harbour.
  - https://curia.europa.eu/juris/liste.jsf?num=C-762/19
  - Summaries: https://www.lewissilkin.com/insights/2021/06/10/database-battle-between-job-ad-websites-eu-court-of-justice-decision-102h08y, https://cliffordchance.com/expertise/services/intellectual-property/global-ip-updates/2021/q4/cv-online-latvia-v-melons.html
- The outcome depends on the facts (proof of investment and harm), but a large portal's investment is exactly what the right protects. An employer's own ATS feed or careers page is different: the employer publishes it to be found and applied to.

### Copyright in ad text

- **Infopaq (C-5/08, 16 July 2009)**, a Danish reference: an extract of 11 words can be protected if it expresses the author's own intellectual creation. Employer marketing copy often clears that bar, so republishing full ad text, or long quotes, is risky. https://curia.europa.eu/juris/liste.jsf?num=C-5/08
- Hence [ADR-004](../decisions/004-sanctioned-sources-link-out.md): facts, a summary in our own words, quotes of at most one short sentence, a link out.

### Contract and terms of use

- **Ryanair v PR Aviation (C-30/14, 15 January 2015):** where no database right or copyright applies, a site can still forbid scraping by contract in its terms. https://curia.europa.eu/juris/liste.jsf?num=C-30/14
- The Hub's terms allow viewing and printing for personal, non-commercial use only and forbid copying or exploiting the contents without written consent (per research on 2026-11-28; verify: https://thehub.io/terms).
- LinkedIn's user agreement bans scraping; LinkedIn won a permanent injunction against a scraping company in 2025 and sued another in October 2025 (per research on 2026-11-28; verify: https://news.linkedin.com/2025/LinkedInWinsLegalBattleToProtectMemberData).

### Danish enforcement

- **Jobindex v Google.** Jobindex sued over Google for Jobs and lost at the Maritime and Commercial High Court (Sø- og Handelsretten) on 27 August 2024, partly because Google showed data that publishers expose themselves through structured markup and acted as a search engine rather than a competing database. The appeal was withdrawn after a settlement in February 2025, so there is no appellate ruling (per research on 2026-11-28; verify: https://www.danskerhverv.dk/presse-og-nyheder/nyheder/2024/oktober/so--og-handelsretten-har-talt-google-frifundet-for-millionkrav-i-principiel-retssag-om-brug-af-jobopslag-gennem-google-for-jobs/, https://www.staffingindustry.com/news/global-daily-news/jobindex-and-danske-medier-appeal-google-job-ads-verdict).
- Jobindex's `robots.txt` disallows its API and paginated search for all bots (per research on 2026-11-28; verify: https://www.jobindex.dk/robots.txt).
- At least one Danish student-job portal blocks requests from cloud servers on purpose. Getting around such a block is a deliberate act a council service must not take, whatever a single person might do for personal use.
- No Danish ruling on AI-written summaries of job ads was found.

### Text and data mining

- Article 4 of the DSM Directive (2019/790) allows reproductions for text and data mining of lawfully accessible works unless the rights holder has reserved this in a machine-readable way. Fetching an ad to extract facts and write a summary relies on it; a reservation in `robots.txt` or the site's metadata must be respected. https://eur-lex.europa.eu/eli/dir/2019/790/oj

### Risk ladder

1. **Safest:** employer ATS APIs and feeds (Greenhouse, Lever, Teamtailor, HR-Manager and similar), employer-submitted and partner postings, and portals or institutions that give written permission. Lever states that published postings are public and may be read by third parties (per research on 2026-11-28; verify: https://github.com/lever/postings-api).
2. **Acceptable with care:** schema.org `JobPosting` markup on an employer's own careers page, fetched politely and respecting `robots.txt`. Keep facts and a short summary.
3. **Risky:** republishing full ad text, or systematically copying a substantial part of a portal (Jobindex, The Hub, LinkedIn, StuderendeOnline, JobTeaser).

## GDPR

### Controller

- The association itself is controller, not its board members, and there is no exemption for small associations. The board should name who handles personal data. Datatilsynet's guidance for voluntary associations: https://www.datatilsynet.dk/Media/A/7/Ofte%20stillede%20sp%C3%B8rgsm%C3%A5l%20-%20Frivillige%20foreningers%20behandling%20af%20personoplysninger.pdf
- If Turing Council is an activity under DTU Compute rather than its own association, DTU is plausibly the controller and its DPO and IT policies apply. This is an open question.

### Lawful basis and special data

- **Contract** (Art. 6(1)(b)) covers the account features a student asks for: tracker, saved searches, alerts, profile.
- **Legitimate interest** (Art. 6(1)(f)) covers security logs, rate limiting, cookieless analytics and the employer contact details that appear in ad text.
- **Consent** (Art. 6(1)(a)) would be needed for optional AI on personal data, which [ADR-005](../decisions/005-student-data-and-ai-boundary.md) rules out.
- **Special categories and CPR.** CVs often hold Art. 9 data (health, religion, union membership, photos) and Danish CPR numbers. Private bodies need a specific basis to process CPR numbers (Danish Data Protection Act § 11(2)), so profile fields reject CPR patterns. https://www.retsinformation.dk/eli/lta/2018/502

### Processors and records

- Art. 28 agreements are needed with hosting, Cloudflare, the email provider, AI providers and error tracking.
- An Art. 30 record is required: the under-250-employees exemption does not apply because the processing is not occasional.

### DPIA

- Datatilsynet's Art. 35(4) list requires a DPIA for processing that uses new technology together with at least one more criterion from the WP248 guidelines (item 4); large-scale profiling is another item (per research on 2026-11-28; verify: https://cdn.datatilsynet.dk/datatilsynet/Media/4/1/Datatilsynets%20liste%20over%20behandlinger%20der%20altid%20er%20underlagt%20kravet%20om%20en%20konsekvensanalyse%20(2).pdf).
- AI evaluating CVs would clearly trigger it. Turing Careers runs no AI on personal data, but lets agents read profiles at the scale of a whole university, so we do the DPIA anyway.
- Templates: Datatilsynet's DPIA template for AI (published 22 May 2024) and its guidance on AI and GDPR (https://www.datatilsynet.dk/Media/638985421478983569/Kunstig%20intelligens%20i%20kontekst%20af%20databeskyttelsesforordningen.pdf), and KL's risk catalogue for AI solutions for the enrichment part (https://rammearkitektur.kl.dk/media/1beb0gg4/vaerktoej-risikokatalog-til-dpia-risikokatalog-over-risici-vedroerende-databeskyttelse-i-ai-loesninger.docx); per research on 2026-11-28; verify.

### Transfers and EU-region AI

- **EU-US Data Privacy Framework.** The General Court upheld it in *Latombe* (T-553/23, 3 September 2025). The appeal, C-703/25 P, is pending at the Court of Justice, so a "Schrems III" ruling remains possible (per research on 2026-11-28; verify: https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework). Keep standard contractual clauses as the fallback in every DPA with a US-based processor.
- **AI providers** (per research on 2026-11-28; verify):
  - Anthropic's first-party API offers inference only in `global` or `us`, with no EU option: https://platform.claude.com/docs/en/manage-claude/data-residency. Claude is available with EU processing through AWS Bedrock or Google Vertex AI: https://claude.com/regional-compliance
  - OpenAI offers EU data residency for new API projects, with in-region processing and zero data retention: https://openai.com/index/introducing-data-residency-in-europe/
  - EU-native options: Mistral, or a self-hosted open model.
- Enrichment sends public postings with contact details stripped, so the transfer risk is small. EU-region endpoints are still preferred, because stripping can miss a name.
- A student's own assistant is not a transfer by us: the student sends their data under their own account.

### Rights, retention and breaches

- Access and portability (Art. 15, 20) as machine-readable JSON, and erasure (Art. 17), as self-service. Answer manual requests within one month (Art. 12(3)).
- Erasure must reach backups within a stated window.
- A concrete retention policy is expected; accounts of graduates are the main risk of over-retention.
- Report breaches to Datatilsynet within 72 hours of becoming aware (Art. 33), and tell data subjects when the risk to them is high (Art. 34). How to report in Denmark: https://www.edpb.europa.eu/sme-data-protection-guide/practical-resources-for-smes/denmark/anmeld-brud-pa-persondatasikkerheden_nb
- Art. 22 (automated decisions) is not triggered by recommendations a student sees and acts on; it would be by ranking students for employers.

## EU AI Act

- **High-risk employment category.** Annex III point 4(a) covers AI "intended to be used for the recruitment or selection of natural persons", in particular to place targeted job advertisements, to analyse and filter applications and to evaluate candidates. A candidate-side tool that classifies postings is arguably outside it; an employer-facing ranking, or AI choosing which ads each student sees, is inside it. Regulation (EU) 2024/1689: https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- **Dates:**

| Date | What applies |
|---|---|
| 1 Aug 2024 | Entry into force |
| 2 Feb 2025 | Prohibited practices; AI literacy (Art. 4) |
| 2 Aug 2025 | General-purpose AI model obligations |
| 2 Aug 2026 | Transparency obligations (Art. 50) and most other provisions |
| 2 Dec 2027 | Annex III high-risk obligations, moved from 2 Aug 2026 by the Digital Omnibus on AI, in force since 27 Jul 2026 (per research on 2026-11-28; verify: https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today-102nedo) |

- **Our position:** Turing Careers deploys a general-purpose model to extract facts from postings; it evaluates no one and runs no chatbot. Art. 50 duties for chat interfaces fall on the student's own assistant. We still label AI-written summaries.

## Danish student work rules

Per research on 2026-11-28; verify against SIRI's pages, updated 9 September 2026 (https://www.nyidanmark.dk/en-GB/Words-and-concepts/SIRI/Work-permits-for-students-in-higher-educational-programmes, https://nyidanmark.dk/en-GB/News-Front-Page/2024/07/Students-right-to-work, https://nyidanmark.dk/en-GB/You-want-to-apply/Study/Higher-education):

- Since 1 July 2024, non-EU students in **state-approved** programmes (DTU's included) may work **90 hours a month from September to May** and **full time in June, July and August**.
- The common "20 hours a week" rule is out of date, but residence cards issued before 1 July 2024 still show it.
- Students in programmes that are **not state-approved** who applied on or after 2 May 2025 get **no** right to work. Turkish citizens under the EU-Turkey agreement are an exception.
- EU/EEA, Nordic and Swiss citizens are not covered by these limits.
- Working beyond one's permit can cost a student their residence permit.

**Product consequences:** convert hours per month in an ad to hours per week for the facet ([05 §6](../plan/05-sources-and-enrichment.md#6-normalisation)) and compare them with the monthly limit, never with the old weekly rule; show "within work rules" or "summer full time"; never tell an individual what they may do; always say "check your residence card" and link to SIRI. DTU's international office should review the copy before M1.

## Cookies

The ePrivacy rule (Directive 2002/58/EC, Art. 5(3)), implemented in Denmark by the cookie order, requires consent for storing or reading information on a user's device unless it is strictly necessary for a service the user asked for. A session cookie for sign-in is strictly necessary; tracking cookies are not. Cookieless analytics avoids the device-storage question but still processes personal data (hashed IP and user agent), so it belongs in the privacy notice. https://eur-lex.europa.eu/eli/dir/2002/58/oj

## Open questions

1. **Open:** is Turing Council its own association with a CVR number, or an activity under DTU Compute? This decides the controller. — **Default adopted until decided:** as in [06, open questions](../plan/06-privacy-and-security.md#open-questions): the council is controller; confirm with the board before M2 — **Owner:** council
2. **Open:** lawyer review of the sourcing policy. — **Default adopted until decided:** ask DTU's legal office or a student legal-aid service to read [ADR-004](../decisions/004-sanctioned-sources-link-out.md) and this note before the M1 soft launch; no paid opinion unless a portal objects — **Owner:** council
3. **Open:** does a mandatory internship that is part of the degree count toward the 90-hour limit? — **Default adopted until decided:** don't compute it; show the general rule and point students to SIRI and DTU's international office — **Owner:** careers team
4. **Open:** who reviews the work-rules copy? — **Default adopted until decided:** as in [07, open questions](../plan/07-ux.md#open-questions): DTU's international office reviews the page and facet wording, in parallel with the M1 launch — **Owner:** careers team
