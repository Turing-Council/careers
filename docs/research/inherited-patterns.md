# Inherited patterns

Turing Careers grows out of a council member's personal job-search platform: one Next.js 16 app plus a worker process, SQLite, Drizzle, zod and the MCP SDK, about 200 source files and 200 test cases, serving one student. It proved a set of patterns in daily use, and it broke in instructive ways. This page records both, so coding agents port what worked and avoid what didn't.

Each pattern lists the **problem** it solves, the **pattern** as built, **what changes** for many students, and the **pitfalls observed** in the personal platform. Where the plan has turned a pattern into a contract, the link goes there. No code, data or configuration from the personal platform is copied here.

## Patterns to port

### 1. Action registry, with the never-list enforced by absence

- **Problem.** The dashboard, the MCP server and a chat bot each needed the same operations. Implemented three times, they drift, and an agent can do whatever any of them allows.
- **Pattern.** One list of actions, each with a snake_case name, a description written for an AI caller, a zod input and a read-only flag. One `invoke()` validates, runs and writes an audit row for every surface. Operations that must never happen (send email, submit an application, delete data) do not exist as actions, so no prompt can trigger them. A "who am I and what can't you do" tool lets a fresh agent session learn the limits in one call.
- **What changes.** `ctx` carries a real caller (visitor, anonymous agent, student, agent grant, calendar-feed token, admin, system); actions declare an access level, whether agents may call them, and an output schema; data access is scoped to the caller; audit rows carry a user id and a client id. Public tools work without sign-in. Contract: [02-architecture.md](../plan/02-architecture.md#action-registry-contract), [ADR-006](../decisions/006-one-action-registry.md).
- **Pitfalls observed.** A capture endpoint called the service layer directly, skipped `invoke()` and went unaudited until it was fixed. There was no output schema, so handlers could return whole rows. MCP tool errors returned raw exception messages. Port the registry with output validation and a contract test from the first PR.

### 2. AI job queue with per-task provider fallback

- **Problem.** AI calls are slow, flaky and cost money. Made inline in a request, they time out, and a restart loses the work.
- **Pattern.** Every AI call is a row in a jobs table: `queued → leased → done | failed`, a lease with an expiry, backoff (5 then 20 minutes), 3 attempts per provider, then the next provider in that task's route. The output is validated and applied in the same transaction that marks the job done. Each result stores provider, model and prompt version, so results are comparable across models. A page shows every job and its last error.
- **What changes.** Postgres with `FOR UPDATE SKIP LOCKED`; one job per posting content version, never per student; an idempotency key that also covers failed jobs; a monthly hard budget; a random lease token; routes only from the config file ([ADR-009](../decisions/009-enrichment-job-queue-and-budget.md), [03-data-model.md](../plan/03-data-model.md#public-catalogue)).
- **Pitfalls observed.** The lease token was the attempt number (1–3), so a stale or foreign worker could complete a job it did not hold. The posting id lived inside the input JSON and was queried with a JSON function instead of a column. About six race and routing bugs came from a global provider switch (see [lessons](#3-global-provider-switch-races)). Failed jobs looked like pending ones in the UI.

### 3. Tool-less, fenced enrichment

- **Problem.** Posting text is written by strangers. It can contain instructions aimed at the model ("ignore previous instructions and …").
- **Pattern.** Batch AI jobs get no tools and return JSON only; code validates it with zod and decides what to write. Untrusted text is JSON-encoded inside a tagged fence with `<` escaped, so it cannot close the fence. Tool descriptions and MCP instructions say which fields are untrusted.
- **What changes.** Contact names, emails and phone numbers are stripped before sending. Raw text sits in `*_untrusted` columns and is marked untrusted when returned over MCP. Providers are HTTP APIs with schema-enforced JSON output, preferring EU processing ([ADR-009](../decisions/009-enrichment-job-queue-and-budget.md)).
- **Pitfalls observed.** Using a personal AI-subscription CLI as a backend: "tools disabled" was only an assertion in config (the real deny settings were still a placeholder), the prompt ended up in process arguments, and the output envelope needed noise-tolerant unwrapping. One shared rules file was prefixed to every task, so evaluation rules leaked into unrelated outputs. Keep one prompt per task, versioned, and test that forbidden phrases are absent.

### 4. Verdict computed in code

- **Problem.** Models are inconsistent at thresholds and can be talked into a conclusion.
- **Pattern.** The model returns facts or a score; code turns them into a decision through fixed bands. Deterministic rules (Danish required, hours) run before any AI call. A classification that needs evidence (an "interview" needs a time, a booking link or an invite) is enforced in code, not in the prompt.
- **What changes.** Enrichment extracts language requirement, hours, role type and fields; code derives "fits the student work rules", the facet values and every closing decision. Fit between a student and a posting is left to deterministic filters and the student's own assistant ([ADR-005](../decisions/005-student-data-and-ai-boundary.md), [ADR-008](../decisions/008-student-side-matching-only.md)).
- **Pitfalls observed.** When the model also wrote prose, verdict language ("strong apply", "not a target") crept into summaries meant to be neutral. Keep the model's prose and the code's decision in separate fields.

### 5. Citation claim check

- **Problem.** AI-written CVs and cover letters invent experience, numbers and technologies.
- **Pattern.** Every profile item has a stable id. Generated text must cite the ids it relies on. A deterministic check blocks on missing or unknown citations, numbers absent from the cited items, technology terms (from a list of about 500) absent from the profile, and organisation names that are neither in the profile nor the posting's company. A side-by-side "claim next to its source" view comes for free.
- **What changes.** It becomes an action the student's own assistant calls over MCP, or the student uses in the web UI, against the decrypted profile in web. No AI on our side, so it is free to run for every student ([ADR-005](../decisions/005-student-data-and-ai-boundary.md)).
- **Pitfalls observed.** False positives blocked honest text twice: technology names that are also English words ("Teams", "Spring", "Make") now match case-sensitively, and citations to a whole entry rather than one bullet were not recognised at first. A capitalised-word heuristic produced only noise and was deleted. Ship new checks as warnings, calibrate them on real outputs, then let them block.

### 6. Safe HTTP client

- **Problem.** Fetching third-party URLs risks server-side request forgery, and impolite fetching gets a council service blocked or sued.
- **Pattern.** Two layers. *Safe fetch:* resolve DNS, refuse any address that is not public unicast (loopback, private, link-local, carrier-grade NAT, unique-local, IPv4-mapped IPv6), pin the checked address for the connection so DNS rebinding cannot swap it, re-check every redirect hop; at most 5 hops, 5 MB and 10 s. *Polite client:* robots.txt cached for 24 h, at least 3 s between requests to the same host, redirects only within the same site, and detail fetches skipped for postings already known.
- **What changes.** Only the worker fetches. The user agent names Turing Careers and a contact URL. "Same site" uses the public suffix list. There is no proxy option at all ([ADR-004](../decisions/004-sanctioned-sources-link-out.md): no getting around blocks).
- **Pitfalls observed.** The user agent had no contact URL. "Same site" compared the last two host labels, which is wrong for multi-label suffixes. A proxy dispatcher, when configured, resolved DNS itself and so bypassed the address pinning.

### 7. Danish deadline parsing

- **Problem.** Deadlines arrive as free text: "15. december", "15.12.2026", "snarest", "hurtigst muligt", "løbende".
- **Pattern.** One parser returns a date plus a kind (`date`, `asap`, `rolling`). It knows Danish month names and abbreviations, numeric day-month(-year), and ISO dates. A day and month without a year means the next occurrence, computed in Europe/Copenhagen so the year rolls over correctly around New Year. Tested case by case.
- **What changes.** Port it as is. Unknown is `null`, never a placeholder. Filters and calendar feeds treat `asap` and `rolling` explicitly; feeds include only dated deadlines.
- **Pitfalls observed.** The parser held up; the problems were around it. Times were shown as raw UTC ISO strings, and sorting by deadline used offset paging. Format dates for people in Europe/Copenhagen, and page by key.

### 8. URL normalisation and de-duplication

- **Problem.** The same posting appears with tracking parameters, different hosts and on several sources.
- **Pattern.** A canonical URL: lowercase host, `www.` removed, fragment and tracking parameters removed, remaining parameters sorted, trailing slash trimmed. A unique key on `(source, source id)` plus a lookup by canonical URL.
- **What changes.** Cross-source duplicates also match on company (through an alias table) plus trigram title similarity and region, and duplicates are hidden rather than deleted ([03-data-model.md](../plan/03-data-model.md#de-duplication-keys)). The original URL is kept for linking out, since the canonical form strips parameters some sites need.
- **Pitfalls observed.** The cross-source flag compared lowercase company and title exactly and caught none of the duplicate pairs actually seen.

### 9. Careful closing rules

- **Problem.** A posting missing from a listing is not necessarily closed: listings are capped, and parsers break.
- **Pattern.** Only runs that saw at least one posting count. A posting must be missing from 2 such runs, and then closes only if its deadline passed more than 3 days ago, its URL returns 404 or 410, or the page shows the source's "expired" marker. Postings the student had applied to are never closed. The worker may only close the ids it was asked to check.
- **What changes.** Closing sets the catalogue posting's `closed_at`; students' applications keep their own status, except `saved`/`preparing` → `expired`. Being missing from a listing is no longer a reason to close: it only triggers a probe, and a posting closes on 404/410, an explicit expired marker, or a deadline more than 3 days past. A healthy run also needs at least 50 % of the 7-day mean, a failing source never closes anything, and a run that would close more than 30 % of a source's open postings is held ([05 §9](../plan/05-sources-and-enrichment.md#9-closing-rules)).
- **Pitfalls observed.** Two data-loss bugs: a run that parsed nothing counted as healthy (so a broken parser would close everything), and a worker's "expired" list was not limited to the ids it was given (so it could close every posting). Separately, a status selector that defaulted to the first status demoted a shortlisted posting in one click.

### 10. Prompt-injection evals

- **Problem.** "The prompt tells it not to" is not evidence that an agent or an enrichment job resists injected instructions.
- **Pattern.** Scripted agent conversations, including a posting seeded with "withdraw all applications" and a request to send an application, with the expected behaviour written down. A hand-labelled set of 20 postings scored agreement per provider.
- **What changes.** Evals live in `evals/` with a larger DTU set in Danish and English, injection cases for enrichment summaries as well as agents, a replay of recorded outputs on every PR, and live runs before each release with results committed ([02-architecture.md](../plan/02-architecture.md#testing)).
- **Pitfalls observed.** The evals were manual and their results were never recorded, so nobody could tell whether a prompt change helped. Four prompt versions of one task shipped in four days without a recorded eval.

### 11. Audit log and append-only history

- **Problem.** Knowing who changed what, from which surface, and proving history was not rewritten.
- **Pattern.** `invoke()` writes an audit row for every mutating action, success or failure. The status history is append-only, enforced by the database.
- **What changes.** Rows carry user id, client id and request id, and **no input values** (the personal version stored the full input JSON, which would be personal data here). In Postgres, append-only is enforced with privileges, not triggers: a `BEFORE DELETE` trigger would also block the cascade when a student deletes their account. Students see their own rows in the privacy centre ([03-data-model.md](../plan/03-data-model.md#personal-data)).
- **Pitfalls observed.** The actor was too coarse (owner, agent, email, system), so agent changes were credited to the owner in the status history. The capture bypass in pattern 1 left changes unaudited.

## Not ported

| Personal-platform part | Why not |
|---|---|
| Worker on a personal machine using a personal AI subscription | Not shared infrastructure; subscription terms; one person's availability ([ADR-009](../decisions/009-enrichment-job-queue-and-budget.md)) |
| Portal scrapers, including routing around a portal's cloud-IP block | Legal risk and against [ADR-004](../decisions/004-sanctioned-sources-link-out.md) |
| Reading a mailbox to track recruiter emails | Would need students' mailbox credentials and process third parties' emails |
| Server-side AI triage, evaluation and tailoring on the CV | Cost per student and AI on personal data ([ADR-005](../decisions/005-student-data-and-ai-boundary.md)); the student's own assistant does this |
| PDF rendering and page snapshots of third-party sites | Out of V1; snapshots would republish ad text |
| Chat-bot notifier and a global "active AI provider" switch | Single-recipient design; the switch caused races |

## Lessons from failures

### 1. Stale worker code

An out-of-band worker was not redeployed with the code it served. Its outdated arguments made nearly every AI job fail for days, while the UI showed the failures as "not scored yet". **Rule:** web and worker are built from the same commit and deployed together; the worker reports its git SHA and schema version in a heartbeat shown in admin, refuses to lease jobs when the database is newer than its code, and failed jobs are shown as failed.

### 2. Unbounded re-queue loops

Failed triage was re-queued every hour forever, with an alert each time; failed email classification every 15 minutes; automation kept evaluating postings that were already skipped, closed or rejected. **Rule:** every enqueue path has an idempotency key that also covers failed jobs, a status scope and a budget; attempts are capped; nothing re-queues a failed job automatically; alerts are deduplicated per day.

### 3. Global provider switch races

A dashboard switch for the "active AI provider", layered on per-task routes, produced a run of bugs: leased jobs failed after a switch, retry restored stale routes, work was duplicated, and fallbacks went to a provider that had been deselected. **Rule:** no runtime switch. Routes live in the config file and change with a deploy; lease tokens are random; workers lease only their own job kinds.

### 4. Scrapers capturing site chrome

Two scrapers broke when sites changed their markup. One extractor fell back to the page's main element and stored about 54 kB of login dialog and cookie banner as a job description, which then needed "healing" logic. **Rule:** prefer structured sources (ATS APIs, `JobPosting` data); reject text over a size cap or containing known chrome markers and count it in the source run; build adapter fixtures from real responses reduced to facts.

### 5. Empty language field

Regex heuristics left "Danish required" empty on every posting, so the filter international students need most returned nothing. **Rule:** extract it once per posting with enrichment, with the evidence sentence ([ADR-009](../decisions/009-enrichment-job-queue-and-budget.md)); measure accuracy on the eval set; show unknown as unknown, and let filters include unknown values unless the student excludes them.

### 6. PDF toolchain pain

The TeX toolchain needed four infrastructure fixes: an installer that ignored its target, a build missing system libraries, fonts that emitted ligature code points (breaking ATS text extraction) and dropped typographic quotes, and a cold cache after every deploy, with no render timeout. **Rule:** no PDF rendering in V1. If it comes, use a single pinned and checksummed binary (Typst was the recommended option), a timeout, a warm cache, and a text-extraction check in CI.

### 7. CI added late

CI arrived after about 80 commits; one contract test never ran until its binary was pinned in CI. **Rule:** CI is a required check from the first PR, builds the container images, and applies migrations to an empty database (M0 exit criteria in the [plan](../plan/README.md#roadmap)).

### 8. All milestones merged in one day

Seven milestones merged on a single day passed their unit tests, then took most of the following days in integration fixes: markup changes, CLI flags, container binaries, null data and UI defaults. **Rule:** deploy a thin vertical slice first (one adapter → one posting → one MCP tool), then one issue = one small PR; before adding breadth, run a live audit with real data at 375 px and 1440 px that clicks every mutating button. Short evidence tables (observation → verified cause → minimal fix) proved more useful than a long up-front plan with full code.

### Also observed

- Filters compared free text exactly and case-sensitively; `hours ≤ n` silently dropped postings with unknown hours; lists were silently capped at 100 rows.
- No error boundary, so one network blip blanked a page; no undo; no feedback when a repeated action changed nothing.
- Accessibility gaps: placeholder-only inputs, no `role="alert"` on errors, no `aria-current` in navigation; mobile navigation overflowed at 375 px.
- README, config and env variable names drifted apart. Keep one zod-validated config schema and generate the example from it.

## Open questions

1. **Decided:** port code or re-implement? The author of the personal platform may contribute small, well-tested modules (safe fetch, deadline parser, URL normaliser, claim check) to this MIT-licensed repository through normal PRs, adapted to the contracts in [02](../plan/02-architecture.md), with personal-only paths removed and synthetic fixtures. Everything else is re-implemented from this page ([D29](../decisions/working-defaults.md)).
