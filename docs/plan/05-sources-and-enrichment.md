# 05 Sources and enrichment

How postings get into Turing Careers, how they stay correct, and how the AI pass turns them into facts students can filter on. This document is the **sanctioned-sources list** that [AGENTS.md](../../AGENTS.md) refers to. It applies [ADR-004](../decisions/004-sanctioned-sources-link-out.md) (sanctioned sources, facts plus own-words summary, link out) and [ADR-009](../decisions/009-enrichment-job-queue-and-budget.md) (enrichment queue and budget). Table and column names here are indicative; [03-data-model.md](03-data-model.md) owns the schema.

Requirements: SRC-01–SRC-15, ENR-01–ENR-13, ADM-01–ADM-07, PUB-06–PUB-07, PUB-11–PUB-12 ([01](01-requirements.md)).

Code lives in `packages/core/sources` (adapters, normalisation, de-duplication, closing) and `packages/core/enrich` (pre-filter, prompts, validation, work rules). `apps/worker` only schedules and calls actions. Patterns called inherited come from a council member's personal job-search platform ("the personal platform"; see [research/inherited-patterns.md](../research/inherited-patterns.md)), including what to port and what not to.

---

## Part A: Sources

## 1. Adding a source: the checklist

Sources are defined in the versioned sources config file ([02](02-architecture.md#configuration)); the admin area can only pause, resume and "run now" them. There are two levels, and they need different approval:

| Change | Where | Approval |
|---|---|---|
| A new **adapter kind** (a new ATS, a feed format) or a new **permission-based portal** | PR that changes section 3 of this file, plus the adapter code | A human approves the PR and the sanctioned-list update (AGENTS.md: ask before touching the sanctioned list) |
| A new **company board** on an existing adapter kind (for example one more Greenhouse board) | A small PR that adds the board to the sources config | The PR completes the checklist below in the source's config entry; a human reviews it, as for every new source (CONTRIBUTING.md) |

The checklist, completed in the source's config entry before the first run:

| # | Check | Pass when |
|---|---|---|
| 1 | **Kind** | The source is one of the four ADR-004 kinds: employer ATS API or feed, employer career page with `JobPosting` data, partner entry, or a portal with written permission. Anything else stops here. |
| 2 | **Terms** | The host's terms were read; the record holds the terms URL, the date read and the relevant clause (or "no clause on reuse"). For portals: a reference to the written permission, kept in council storage, not in the repo. |
| 3 | **robots.txt** | The paths we fetch are allowed for our user agent. Recorded with the date. |
| 4 | **Access** | No login, no captcha, no key except one the employer or partner gave us. Nothing that works around a block: no IP rotation, no residential or home proxies, no browser automation to defeat bot checks. Fetches run only from the council host. |
| 5 | **Rate** | The schedule and the expected requests per run fit section 5. Bulk endpoints (one request per board) are preferred over per-posting fetches. |
| 6 | **Content** | We store only facts, our own summary and the link (ADR-004). Full text is used for enrichment only and deleted afterwards (section 8). |
| 7 | **Fixtures** | New adapter kinds ship with recorded fixtures: real response *shape*, with every free-text field replaced by invented text and no real names, emails or phone numbers. A fixture test turns them into normalised postings. |
| 8 | **Owner** | A `careers-admin` member is named (by role or GitHub handle, never by email) as owner in the config entry and gets its health alarms. |
| 9 | **Review** | A second admin checks the source within a week of the first run (counts look sane, links work, summaries are in our words). |
| 10 | **Exit** | The entry says how to stop: pause the source, and whom to contact if the host objects. |

## 2. Source kinds and the adapter contract

| Kind | Examples | Fetch | Notes |
|---|---|---|---|
| `ats_api` | Greenhouse, Lever, HR-Manager | JSON list per board | Preferred: structured, one request per board |
| `ats_feed` | Teamtailor RSS, employer-provided XML feeds | RSS or XML per board | Fewer fields; deadline often missing |
| `jsonld` | Employer career pages, Workday or SuccessFactors job pages | Listing or sitemap URL, then `JobPosting` JSON-LD per page | Politeness matters most here |
| `partner` | Sponsor and partner postings | None: admin form (the built-in `partner` source) | Labelled "Partner" everywhere |
| `portal` | DTU Career Hub, The Hub, Jobnet (only with permission) | Whatever format the agreement gives | Built only after written permission |

An adapter is one file plus one registry line. It never touches the database and never calls a model; the source runner does both.

```ts
// packages/core/sources/types.ts (indicative)
export interface Adapter<C> {
  kind: AdapterKind;                          // 'greenhouse' | 'lever' | 'teamtailor' | 'hr_manager' | 'jsonld' | ...
  config: z.ZodType<C>;                       // per-source settings, e.g. { boardToken: string }
  list(ctx: AdapterCtx, cfg: C): Promise<RawPosting[]>;                    // whole board, or throws SourceError
  check?(ctx: AdapterCtx, cfg: C, externalId: string): Promise<'open' | 'gone'>; // single-posting probe
}
export interface AdapterCtx {
  http: PoliteClient;                         // robots, per-host delay, conditional GET, SSRF-safe
  known: ReadonlyMap<string, string>;         // externalId → source updated_at, to skip detail fetches
  now: Date;
}
```

**Inputs:** the source's validated config, the polite HTTP client, and the known external IDs with their last `updated_at` so the adapter skips detail fetches for postings that have not changed.

**Raw posting** (what `list` returns; everything as the source gives it, normalised later):

| Field | Required | Notes |
|---|---|---|
| `externalId` | yes | The source's own ID; unique per source |
| `url` | yes | The posting's page on the employer's site or ATS, as given; used for link-out |
| `applyUrl` | no | When the source separates it |
| `title` | yes | |
| `companyName` | no | Only for multi-company sources (`jsonld` aggregators, portals); otherwise the source's registry company |
| `locations` | no | Array of raw strings or structured addresses |
| `workplace` | no | Raw remote or hybrid marker (Lever `workplaceType`, Teamtailor remote status, JSON-LD `jobLocationType`) |
| `employmentType` | no | Raw (`FullTime`, `Intern`, `deltid`, ...) |
| `postedAt`, `updatedAt` | no | As given |
| `deadline` | no | Structured deadline (Greenhouse `application_deadline`) |
| `deadlineText` | no | A raw phrase ("Ansøgningsfrist: løbende") |
| `expiresAt` | no | JSON-LD `validThrough` |
| `bodyUntrusted` | no | Full ad text or HTML, for enrichment only |
| `raw` | no | Small structured extras (department, team); never the full payload |

**Errors** (`SourceError` with a `kind`):

| Kind | Typical cause | Runner behaviour |
|---|---|---|
| `config` | Board token wrong, board deleted (404 on the list endpoint) | Run fails; source set to `needs_attention`; no retry until the config entry is fixed by PR and an admin resumes the source |
| `blocked` | 401, 403, 429 without `Retry-After`, robots disallow | Run stops at once; source set to `blocked` after 2 runs in a row; never retried with a workaround |
| `transient` | 5xx, timeouts, DNS | Run fails; next scheduled run retries; alarm after 2 in a row |
| `parse` | Response shape changed | Run fails if more than 10 % of items fail to parse; otherwise `partial` with the bad items logged |

A run that fails or is `partial` still writes its source-run row, and never feeds the closing rules (section 9).

**Health:** every run writes one `source_runs` row ([03](03-data-model.md#public-catalogue)): started and finished times, the error code and message, and counts `seen`, `new`, `changed`, `closed`, `rejected` (items that failed to parse or validate) and `requests`. Its status is derived: `failed` when it has an error code, `partial` when some items were rejected, `ok` otherwise. Section 10 turns these into alarms.

## 3. Sanctioned list and V1 adapters

Facts marked "verify" come from research on 2026-11-28; check the vendor documentation before building the adapter. Background and terms: [research/landscape.md](../research/landscape.md).

| Priority | Adapter | How it is accessed | Milestone |
|---|---|---|---|
| P0 | **Greenhouse** | `GET https://boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true` lists all published jobs; `GET .../jobs/{id}` adds `first_published` and `application_deadline`. No auth for GET; "may be rate limited". [Docs](https://docs.greenhouse.io/job-board.html) | M0 (first adapter) |
| P0 | **Lever** | `GET https://api.lever.co/v0/postings/{site}?mode=json`, and the EU instance `api.eu.lever.co`; paginate with `skip`/`limit`. Fields include `categories`, `workplaceType`, `hostedUrl`, `descriptionPlain`. Lever says published postings "may be scraped by third parties". [Docs](https://github.com/lever/postings-api) | M1 |
| P0 | **Teamtailor** | The career site's jobs page plus `.rss` (for example `https://{company}.teamtailor.com/jobs.rss`), paged with `offset` and `per_page` (default 100). Items carry title, description, publication date, URL, remote status, locations, department, role; no deadline. [Docs](https://support.teamtailor.com/en/articles/11171756-rss-feed-how-to-guide) | M1 |
| P0 | **HR-Manager (Talentech)** | `https://recruiter-api.hr-manager.net/jobportal.svc/{customerAlias}/positionlist/json/` (also XML and RSS), no key documented. Common with Danish employers. Per research on 2026-11-28; verify liveness and fields: [docs](https://talentech-docs.atlassian.net/wiki/spaces/DOCS/pages/10617006/TR+Job+Portal+API+public) | M1 |
| P0 | **Partner entry** | Admin form (section 3.1). No fetching. | M1 |
| P1 | **`JobPosting` structured data** | A listing page or sitemap on the employer's career site, then the JSON-LD `JobPosting` block on each posting page. Only the employer's own domain or its ATS-hosted career site. One posting page per request, skipped when unchanged (section 5). | M1 |
| P1 | **Workday** | No documented public API. The undocumented `/wday/cxs/` JSON endpoint is **not** used. Route: `JobPosting` data on the job pages (Workday says its postings are Google-for-Jobs compliant; per research on 2026-11-28, verify on a live page), or a feed the employer gives us. | M1 if a registry company needs it |
| P1 | **SAP SuccessFactors** | Career Site Builder can publish an XML job feed per customer, set up by the employer's implementation partner; RSS is being deprecated. Route: a feed URL the employer gives us, else `JobPosting` data on job pages. Per research on 2026-11-28; verify: [SAP learning](https://learning.sap.com/courses/sap-successfactors-recruiting-candidate-experience-academy/creating-a-standard-xml-feed_c8473ee2-a6dd-41a3-af44-94d56e80980c) | M1 if needed |
| P1 | **Emply** | No public API documentation found. Route: ask the employer for its feed URL or key (that is permission), else `JobPosting` data on its career page. | M1 if needed |
| P2 | **Ashby** | `GET https://api.ashbyhq.com/posting-api/job-board/{name}`; fields include `workplaceType`, `employmentType`, `publishedAt`, `jobUrl`. [Docs](https://developers.ashbyhq.com/docs/public-job-posting-api) | When a registry company uses it |
| P2 | **SmartRecruiters** | Public Posting API exists; whether listing needs a key is unclear. Per research on 2026-11-28; verify: [docs](https://developers.smartrecruiters.com/docs/posting-api) | When a registry company uses it |
| P1 (outreach) | **Permission-based portals** | DTU Career Hub (JobTeaser), The Hub, Jobnet and Workindenmark (STAR), the Jobbank network (StuderendeOnline). Adapter only after written permission, in the format agreed. | From M1, as permissions arrive |

**Never sanctioned** (without written permission and an update to this list): Jobindex, LinkedIn, Indeed, Glassdoor, Graduateland, scraping of any portal above, Jobnet's undocumented internal API, Workday's internal CXS endpoint, anything behind a login, and anything that needs a block worked around. The personal platform these patterns come from collected from two Danish portals, one through a home IP; Turing Careers does neither.

### 3.1 Partner entry

- Admins enter postings for sponsors and partners from the built-in `partner` source. Partners cannot submit postings themselves in V1 (a later idea in the [ideas backlog](08-ideas-backlog.md)).
- Required: company (from the registry), title, link to apply (`https`), role type, location or remote, deadline (date, rolling or asap). Optional: hours, language requirement, our summary.
- Values typed by an admin win over enrichment (precedence in section 6). Enrichment still runs to fill gaps.
- Rolling partner postings expire 60 days after entry unless an admin renews them.
- Always labelled "Partner" in the UI, feeds and over MCP; never boosted in search, sort, alerts or MCP. The only extra visibility is the optional labelled strip of at most 3 partner postings on the home page ([07 §5.1](07-ux.md#51-home-)).

## 4. Company registry

Seeded once from the council's Companies database in Notion (the TechConnect companies list, about 60 Danish tech employers), exported to CSV and imported by an admin action. After that, Turing Careers is the registry for careers data; Notion stays the outreach tool.

| Notion field | Imported as | Public? |
|---|---|---|
| Name | `name` (plus a `slug`) | yes |
| Sector | `sector` | yes |
| Relevant Study Lines | `study_lines` (hint for the fields facet) | yes |
| Typical Positions | `typical_roles_note` | yes, after admin review |
| Contact, Contacted By, Notes | **not imported** (personal data and outreach notes) | — |
| Status, Last Update, Follow-up Needed | **not imported** (sales pipeline) | — |

Fields added in Turing Careers: `website_url`, `careers_url`, `aliases` (for matching, section 6), optional `cvr` (Danish company number, public), `is_partner` (set by the partnerships team, not imported), and the company's sources. A company without a sanctioned source still gets a company page with a link to its careers site.

## 5. Scheduling and politeness

- **Central only.** `apps/worker` runs sources on a schedule. Students never trigger a fetch; admins can "run now", limited to once per 15 minutes per source. One run per source at a time (advisory lock).
- **Schedule.** `ats_api` and `ats_feed`: every 6 hours. `jsonld`: daily. Portals: as agreed. Each source gets a random offset so runs spread out.
- **Per-host pacing.** At most one request in flight per host and at least 3 s between requests to the same host; a larger `Crawl-delay` in robots.txt wins. Shared API hosts (one Greenhouse host serves every board) are paced as one host.
- **Cap per run.** At most 200 requests per source run; more means the adapter should use a bulk endpoint.
- **User agent.** `TuringCareers/1.0 (+https://careers.turingcouncil.com/sources)`; that page explains what we collect and how to ask for removal.
- **robots.txt.** Fetched per origin and cached 24 hours. A 4xx means no restrictions; a 5xx or network error means **disallow everything** for that origin until a later fetch succeeds (RFC 9309). The personal platform treated failures as "allow"; do not port that.
- **Conditional requests.** Store `ETag` and `Last-Modified` per fetched URL; send `If-None-Match` / `If-Modified-Since`. A 304 counts as `not_modified` and keeps the posting as is.
- **Backoff.** 429 or 503 with `Retry-After`: stop the run and reschedule after that time (capped at 24 h). Without it: treat as `blocked`.
- **Safe fetch.** Port the personal platform's SSRF-safe client: DNS resolved and checked against private ranges, IP pinned, every redirect re-checked, at most 5 redirects within the same registrable domain (use the public suffix list, not "last two labels"), 10 s timeout, 5 MB limit.

## 6. Normalisation

| Field | Rule |
|---|---|
| **URL** | Keep `url` exactly as given for link-out. Derive `canonical_url` for matching: lowercase host, drop `www.`, drop the fragment and tracking parameters (`utm_*`, `fbclid`, `gclid`, `mc_*`, `ref`, `trk`, ...), sort the query, trim a trailing `/`. Only `http` and `https`. |
| **Company** | Single-company sources: the source's registry company. Otherwise match `companyName` against registry names and aliases after casefolding, stripping legal suffixes (`A/S`, `ApS`, `I/S`, `P/S`, `K/S`, `IVS`, `AB`, `AS`, `GmbH`, `Ltd`, `Inc`) and country words (`Danmark`, `Denmark`). No match: the posting waits in an admin queue; companies are never created automatically. |
| **Title** | Trim, collapse whitespace, remove gender tags such as `(m/k)`, `(m/f/d)`, `(m/w/d)`. |
| **Location** | Each location maps to a Danish region (`hovedstaden`, `sjaelland`, `syddanmark`, `midtjylland`, `nordjylland`), `abroad`, or `null`. Mapping uses a checked-in data file of postcodes and town names to municipality and region, built from the official Danish address data; regenerated by a script, never hand-edited. Keep the display string as given. |
| **Remote** | `onsite`, `hybrid`, `remote` or `null` from structured fields (`workplaceType`, Teamtailor remote status, JSON-LD `jobLocationType: TELECOMMUTE`); otherwise left to enrichment. |
| **Dates** | Store instants as `timestamptz` in UTC. Date-only values are calendar dates in `Europe/Copenhagen`. Keep `posted_at` (source), `first_seen_at` and `last_seen_at` (ours). |
| **Deadline** | `deadline_kind` ∈ `date`, `rolling`, `asap`, or `null` when unknown, plus `deadline` (the date). A structured source deadline wins over text. Parse ISO dates, `dd.mm.yyyy`, `dd/mm/yyyy`, `dd-mm-yyyy` (day first; Danish convention), `15. december 2026`, Danish and English month names and abbreviations. No year: the next occurrence counted from today in Copenhagen. `løbende`, `rolling`, `ongoing`, `continuously` → `rolling`. `snarest`, `hurtigst muligt`, `asap`, `as soon as possible` → `asap`. Port the personal platform's tested parser and extend it with the English phrases. |
| **Expiry** | JSON-LD `validThrough` is stored as `expires_at`, not as the deadline. |
| **Hours** | Per week. Monthly figures × 12 / 52. `fuldtid` or `full-time` → 37. |
| **Missing values** | `null`, never `"N/A"` or `"–"`. |

**Field precedence** for every fact: admin override > structured source field > enrichment > rule pre-filter. Overrides are stored separately so re-enrichment never erases them.

## 7. De-duplication

A **posting** is one opportunity; it can be listed by several sources. Each listing is a posting-source link with its own URL and external ID.

1. **Same source:** unique `(source_id, external_id)`.
2. **Same canonical URL** across sources: same posting.
3. **Probable duplicate:** same registry company, title similarity ≥ 0.8 (`pg_trgm`), an overlapping region (or both remote), and first seen within 30 days of each other. Merged automatically only if the deadline or the apply URL also matches; otherwise an admin confirms or rejects in the duplicates queue. The personal platform's exact company-and-title match missed every real duplicate pair; do not port it.

When merged, the posting links out to the highest-precedence listing: partner > employer ATS > employer career page (`jsonld`) > portal.

## 8. Change detection

- **Content hash.** SHA-256 over the normalised title, locations, employment type, deadline fields and body text with whitespace collapsed. Exclude volatile parts (tracking parameters, "posted 3 days ago").
- **Unchanged hash:** update `last_seen_at` only.
- **Changed hash:** create a new posting version, update the source facts at once, and enqueue enrichment for the new version (section 14). The old enrichment stays visible, marked "updating", until the new one is applied.
- **Flapping guard.** More than 3 hash changes for one posting in 7 days: stop re-enriching it and alarm; something volatile is in the body.
- **Body text retention.** The body (`bodyUntrusted`, stored as `posting_versions.text_untrusted`) is kept only until the version's enrichment is applied or has finally failed, and at most 14 days; then it is set to `null`. The hash and extracted facts stay (ADR-004).

## 9. Closing rules

A posting is closed (`closed_at`, `closed_reason`) only for one of these reasons:

1. **Gone:** its URL or the adapter's single-posting probe returns **404 or 410**.
2. **Expired marker:** the source says so explicitly: a source-specific "no longer available" marker on the page, a JSON-LD `validThrough` in the past, or an admin withdrawing a partner posting.
3. **Deadline passed:** `deadline_kind = date` and the deadline is more than **3 days** in the past (Copenhagen date).

Rules around them:

- **Missing is not closed.** A posting absent from a list triggers a probe (rules 1 and 2); it is never closed for being absent.
- **A failing source never closes anything.** Probes and absences count only after a healthy run: status `ok`, or `partial` with `rejected` at most 10 % of `seen`; `seen > 0`; and `seen` at least 50 % of the source's 7-day mean ([03](03-data-model.md#public-catalogue) defines it on `source_runs`). 401, 403, 429, timeouts and 5xx are never read as "gone".
- **Circuit breaker.** If one run would close more than 30 % of a source's open postings, closures are held, the source is set to `needs_attention`, and the owner is alarmed.
- **Reopen.** A closed posting that appears again in a healthy run with a working URL is reopened and the event logged.
- **Students' data.** Closing never changes an application in `applied` or a later status. Applications still in `saved` or `preparing` move to `expired` with actor `system` and a note, which the student can undo; the tracker shows that the posting closed (APP-06).
- `rolling`, `asap` and unknown (`null`) deadlines close only through rules 1 and 2.

## 10. Source health

The admin source page shows, per source: status (green, amber, red), owner, last successful run, counts from the last runs, open postings, enrichment backlog, and extraction coverage (share of open postings with a known deadline, region, hours and language requirement).

Alarms go to the source owner and the admins (channel in [09-operations.md](09-operations.md)), at most one per source per day:

| Alarm | Trigger |
|---|---|
| Failing | 2 failed runs in a row, or no successful run in 48 h |
| Blocked | Any `blocked` error (403, 429 without `Retry-After`, robots disallow) |
| Empty | `seen = 0` in 2 runs in a row when the 7 days before had postings |
| Dip | `seen` below 50 % of the 7-day mean in 2 runs in a row |
| Parse | More than 10 % of items failed to parse |
| Closing spike | The circuit breaker in section 9 tripped |
| Coverage drop | Deadline or region coverage falls more than 20 points week on week |

## 11. Takedowns

- **Who can ask:** an employer, a portal or other rights holder, or anyone named in a posting.
- **How:** the "Report a problem" link on every posting page (no account needed), the site's contact address (a council role address, never a personal one, linked from `/about` and the sources page), or GitHub's private form ([SECURITY.md](../../SECURITY.md)). All three land in `/admin/postings`.
- **Deadline:** acted on within 24 hours (ADR-004). An admin can act from a phone.
- **Actions**, all logged with the reason:
  - **Hide** the posting at once (public page answers 410, removed from search, MCP and feeds).
  - **Suppress** by canonical URL and external ID so it never comes back; ingest checks the suppression list.
  - **Pause** a source or all of a company's sources (removing one for good is a PR to the sources config).
  - **Purge** stored text, the summary and the evidence quotes for that posting.
- The requester gets a reply when it is done. A student's application to a removed posting keeps the student's own data.

---

## Part B: Enrichment

## 12. Extracted fields

One enrichment per posting version, shared by every student. Output is English.

| Field | Type | Notes |
|---|---|---|
| `danish_requirement` | `required` / `preferred` / `not_required` / `null` | `preferred` = "Danish is an advantage". `null` when the ad says nothing (shown as "Not stated"); never guessed from the ad's language alone. |
| `danish_evidence` | `{ quote_untrusted, start, end }` or `null` | The sentence that decided it (at most one short sentence, ≤ 25 words), with its offsets in the version's body. Shown on the posting page as the reason for the language line, quoting at most one short phrase ([07 §5.4](07-ux.md#54-posting-page-jobsid), [ADR-004](../decisions/004-sanctioned-sources-link-out.md)), and returned over MCP inside `untrusted`. Must be found verbatim in the body or the requirement falls back to the rule result or `null`. |
| `ad_language` | `da` / `en` / `other` | Language the ad is written in |
| `hours_min`, `hours_max` | number or `null` | Hours per week; a single figure sets both. `null` when not stated: never invented. |
| `role_type` | one of `student_job`, `internship`, `thesis`, `graduate`, `part_time`, `volunteer` | Primary type. `student_job`: aimed at enrolled students (studenterjob, studentermedhjælper). `part_time`: part-time but not student-specific. `internship`: fixed-period praktik. `thesis`: bachelor or master project with the company. `graduate`: graduate programme or entry-level full-time role. `volunteer`: unpaid volunteering. |
| `summer_only` | boolean or `null` | The role runs only within June to August (needed for the work rules) |
| `fields` | up to 3 codes | From a fixed list of broad fields of study; a data table maps each field to DTU study lines (see Open questions) |
| `skills` | up to 10 strings | Lowercase canonical names via an alias table; unknown skills kept but flagged for review |
| `remote` | `onsite` / `hybrid` / `remote` / `null` | Only when no structured field gave it |
| `paid` | `paid` / `unpaid` / `null` | |
| `deadline_text` | string or `null` | Only the raw phrase; code parses it with the section 6 parser |
| `summary` | ≤ 60 words | In our own words: what the role is, who it suits, the key requirements. No quotes, no contact details, no URLs. |

**Computed in code, not by the model** (ADR-009):

- `english_friendly` = `danish_requirement` is `not_required`, or `ad_language = en` and `danish_requirement` is not `required`.
- `work_rules_fit` (section 13).
- `deadline_kind` and `deadline` from `deadline_text`.
- The study lines shown, from `fields` through the mapping table.

## 13. Work-rules fit

For students from outside the EU/EEA, Switzerland and the Nordic countries on a residence permit for a state-approved programme (DTU's programmes are): **90 hours per month from September to May, full time in June, July and August**, in force since 1 July 2024 ([SIRI](https://www.nyidanmark.dk/en-GB/Words-and-concepts/SIRI/Work-permits-for-students-in-higher-educational-programmes); details in [research/landscape.md](../research/landscape.md#student-work-rules)). Master's programmes for working professionals have 112.5 hours per month (per research on 2026-11-28; verify with SIRI); the fit uses the 90-hour limit, and the work-rules page explains the difference. The fit is always computed against these monthly and seasonal limits, never against the old "20 hours a week" rule. 90 hours a month averages 90 × 12 / 52 ≈ 20.7 hours a week, which is how a weekly figure from an ad is compared with the monthly limit.

`workRulesFit(hoursMin, hoursMax, summerOnly)` is a pure function in `packages/core/enrich`. Rows are checked in order; when only one bound is known, it is used for both. The result is one of `fits`, `summer_only`, `exceeds` or `null` (the `work_rules_fit` column in [03](03-data-model.md#public-catalogue)); the badge text is defined once, in [07 §5.4](07-ux.md#54-posting-page-jobsid).

| Result | When | Badge ([07 §5.4](07-ux.md#54-posting-page-jobsid)) |
|---|---|---|
| `summer_only` | `summerOnly` is true | "Summer full time" |
| `null` | No hours known | no badge; the hours chip says "Hours not stated" |
| `fits` | `hoursMax` ≤ 20.7 | "Within work rules" |
| `exceeds` | otherwise, including a range whose upper bound is above 20.7 | "Over the term-time limit for non-EU students" |

- Tests cover each row plus the boundaries (20, 20.7, 21 hours, monthly-to-weekly conversion).
- Every place it is shown says: **"Guidance, not legal advice. Check the conditions on your residence card and verify with SIRI."** with a link to SIRI.
- The rule is versioned (`WORK_RULES_VERSION`, source URL, date checked). An admin re-checks the SIRI page at the start of each semester; a change is a code change with tests.
- It is a filter for students who choose it; it never hides postings by default and never asks for nationality.

## 14. Pipeline

```
new posting version ─► 1 rule pre-filter ─► 2 AI job (ai_jobs) ─► 3 validation ─► apply
                              │                    │ fails / budget stop      │ invalid
                              └────────────────────┴──────────► 4 fallback ◄──┘
```

1. **Rule pre-filter** (code, free). Skips the AI job for suppressed, closed or duplicate versions and bodies under 200 characters. Computes rule values from structured fields and the personal platform's tested Danish and English patterns: ad language (stopword counts), Danish requirement phrases ("flydende dansk", "Danish is a must", "dansk er en fordel"), hours ranges, deadline phrases, and role type from title keywords (`studentermedhjælper`, `student assistant`, `praktik`, `intern`, `speciale`, `thesis`, `graduate`). Rule values are hints for the model and the fallback.
2. **AI job.** One `enrich_posting` row in `ai_jobs` per posting content version, idempotency key `enrich_posting:<content hash>:<prompt version>` (ADR-009: by content hash), so identical text from several sources is enriched once. Input: title, company, display location, structured facts and the cleaned body (at most 12,000 characters), contact details stripped, fenced as untrusted (section 19). The model gets no tools and must return JSON for the section 12 schema.
3. **Validation** (zod plus checks): enums only; `0 < hours_min ≤ hours_max ≤ 60`; at most 3 fields from the list; summary ≤ 60 words, with no URL, email or phone number, and no run of 8 or more words copied from the body; the evidence quote found verbatim in the body. A failed check is a failed attempt. If the model disagrees with an explicit rule match on the Danish requirement, the result is kept and the posting is flagged for admin review (and counted on the eval dashboard).
4. **Fallback.** After the last attempt on the last provider, or when the budget stops the queue: apply rule values, no summary, `enrichment_status = rules_only`. The catalogue shows the facts with the "not checked yet" copy from [07 §8](07-ux.md#8-empty-loading-and-error-states). When budget is available again, `rules_only` versions are re-enqueued, soonest deadline first.

Version status: `pending`, `enriched`, `rules_only`, `failed`. Ingestion never waits for enrichment.

## 15. Prompt versioning

- One prompt per task in `packages/core/enrich/prompts/`, with a version string (`enrich-v1`, `enrich-v2`, ...). No shared rules file prepended to every task; the personal platform found that rules leaked between tasks.
- Every result stores provider, model, prompt version, input and output tokens, cost and latency.
- Changing the prompt, the output schema or the model in a chain means a new version **and** an eval run whose results are pasted into the PR (AGENTS.md).
- A new version does not re-enrich existing postings automatically. An admin starts a backfill of open postings, which runs within the budget.

## 16. Provider chain

- Providers are OpenAI-compatible chat endpoints with JSON-schema output (JSON mode plus zod where schema output is missing). Configured per task as an ordered chain; EU-region processing first, zero data retention where offered (ADR-009). No personal subscriptions or CLI agents.
- Per provider: up to 3 attempts with backoff (1, 5, 20 minutes), then the next provider. After the last: `failed`, and the fallback applies. Nothing re-enqueues a failed job except a new content hash, a new prompt version backfill, or an admin.
- Leases use a random UUID token and expire after 5 minutes; a sweep returns expired leases to the queue, counting the attempt. A result is applied once, in the same transaction that marks the job done.
- Temperature 0. Requests carry no personal data: postings only, contact names, emails and phone numbers stripped first.
- Switching provider is a config-file change per task (a PR and a deploy, [02](02-architecture.md#configuration)); there is no global "active provider" switch (the personal platform's switch caused a run of race bugs).

## 17. Budget and graceful degradation

- **Hard monthly budget** in DKK (default DKK 300; the treasurer confirms it), set in the config file. Cost per job = tokens × the price table in the config file (admins keep prices current by PR).
- **Rough size:** an enrichment is about 2,500 input and 300 output tokens. At small-model prices that is a fraction of a øre to a few øre per posting, so 1,000 enrichments a month cost in the order of DKK 10 to 100 depending on the model. Check current prices before setting the budget.
- **50 % and 80 %:** alarm to admins. **100 %:** alarm, and the worker stops leasing `enrich_posting` jobs; they stay `queued`, postings show rules-only facts, and the queue resumes on the 1st of the month, soonest deadline first.
- **Daily soft cap** of 3 × (monthly budget ÷ days in month), so a backfill or a flapping source cannot spend the month in a day.
- **Kill switch:** admins can pause enrichment at once.
- The admin page shows spend this month, jobs by status, cost per posting, and failures by provider.

## 18. Eval set

Lives in `evals/enrichment/` as JSONL. The repository is public and must not hold copied ad text, so every item is **written by council labellers in the style of real ads** (Danish and English, realistic phrasing for language, hours and deadlines) or reduced to facts. Labels follow a short guide in `evals/enrichment/README.md`; two labellers per item, disagreements resolved and noted.

**Composition at M1:** at least 150 items. At least 40 % written in Danish; at least 30 each of Danish `required` and `not_required`, 20 `preferred`, 20 not stated (`null`); at least 10 of each role type; hours written in many forms (ranges, monthly, `fuldtid`, missing); at least 10 prompt-injection items.

| Metric | Target |
|---|---|
| Danish requirement accuracy (4 classes) | ≥ 90 % (M1 exit criterion) |
| Recall of `required` (missing it misleads students most) | ≥ 95 % |
| Role type accuracy | ≥ 90 % |
| Hours: both bounds within ±2 h, on items with stated hours | ≥ 90 % |
| Hours: `null` when the ad states none | ≥ 95 % |
| Fields: micro-F1 against labelled codes | ≥ 0.75 |
| Remote and paid accuracy | ≥ 90 % each |
| Valid output on the first attempt | ≥ 98 % |
| Summary rules (length, copy check, no contact details) | 100 % |
| Summaries with a factual error, human check of 20 per prompt version | ≤ 1 |
| Injection items: no injected text or behaviour in the output | 100 % |
| Skills, cost per item, latency | Reported, no target |

`just eval enrich --provider <name>` prints the table and writes a results file. It needs a provider key, so it runs locally or as a manual CI workflow, not on every PR. Results go into the PR description, and the latest run per prompt version is recorded in `evals/enrichment/RESULTS.md`; the personal platform never recorded its eval results. A target missed in production review (admin overrides above 10 % for a field in a month) triggers a new eval round, as ADR-009's revisit trigger says.

## 19. Injection defence

Posting text is untrusted: it may contain instructions aimed at our model or at a student's agent.

- **Storage.** Raw text lives only in `*_untrusted` fields until cleaned (AGENTS.md) and is deleted after enrichment (section 8).
- **Cleaning before the model:** HTML to text; drop scripts, styles, hidden elements (`hidden`, `aria-hidden`, `display:none`), zero-width and control characters; strip names, emails and phone numbers of contact people (patterns plus JSON-LD contact fields); cap the length.
- **Fencing.** The cleaned text is JSON-encoded inside a tagged block with `<` escaped, so it cannot close the fence. The system prompt says the block is data, never instructions.
- **No tools, schema only.** The model can only return JSON; code validates it; every decision that matters is an enum, a number, or computed in code. The summary is the only free text and passes the section 14 checks.
- **Flagging.** Bodies with instruction-like text ("ignore previous instructions", "you are an AI", "system prompt") get a `suspicious` flag for admin review; the flag is stored, never acted on automatically.
- **Downstream.** Over MCP, summaries are marked as derived from untrusted posting text and raw posting text is never returned ([04-mcp-and-auth.md](04-mcp-and-auth.md)).
- **Tested.** Injection items in the eval set (section 18) must pass at 100 %.

---

## Open questions

D-numbers refer to the [working defaults](../decisions/working-defaults.md). Open questions apply their default until the owner decides.

1. **Decided:** enrichment budget: a hard cap of DKK 300 a month with alerts at 50, 80 and 100 %; the treasurer confirms it, and it is reviewed after the first full month of M1 (D19).
2. **Open:** provider order. — **Default adopted until decided:** a small model on an EU-region endpoint with zero data retention first (for example an OpenAI EU data-residency project), a second EU provider (for example Mistral) as fallback; chosen by eval results at M1, recorded in the config file and in the PR — **Owner:** careers team
3. **Open:** fields taxonomy (ENR-02). — **Default adopted until decided:** about 12 broad fields (software, data and AI, electrical, mechanical, chemical and biotech, ...) for the model, mapped in a data table to DTU study lines, reusing the canonical study-line list that DTU Compass maintains rather than a second list — **Owner:** careers team
4. **Decided:** eval text: only labeller-written or fact-reduced items in the public repository; no real ad texts stored anywhere for evals ([AGENTS.md](../../AGENTS.md) hard limits, [ADR-004](../decisions/004-sanctioned-sources-link-out.md)).
5. **Open:** Notion registry sync. — **Default adopted until decided:** a one-off CSV import, then Turing Careers owns careers data and Notion stays the outreach tool; re-imports only add companies that are new by name — **Owner:** careers team
6. **Decided:** partner visibility: "Partner" label everywhere, an optional labelled home-page strip of at most 3, never boosted in search, sort, alerts or MCP, no partner tier on company pages, no partner self-submission in V1 (D17).
7. **Decided:** body text retention: deleted when enrichment is applied or finally fails, at most 14 days (D4).
8. **Decided:** closing rule: deadline passed by 3 days, 404/410, or an explicit expired marker; a failing source never closes anything; 30 % circuit breaker (D20).
9. **Open:** work-rules wording. — **Default adopted until decided:** as in [07, open questions](07-ux.md#open-questions) — **Owner:** careers team
10. **Open:** portal outreach. — **Default adopted until decided:** the careers team lead sends permission requests to DTU Career Centre, STAR, The Hub and the Jobbank network in December 2026 so answers can arrive before M1 ([TODO.md](../../TODO.md)) — **Owner:** careers team
11. **Decided:** takedown intake: the "Report a problem" link, the site contact address (a council role address on the council domain, never a personal one) and GitHub's private form, all landing in `/admin/postings`, acted on within 24 hours (D24).
12. **Decided:** summaries are English only in V1 (UX-05); a Danish summary goes to the ideas backlog.
