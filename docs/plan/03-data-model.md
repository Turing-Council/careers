# 03 Data model

Tables, keys, tenancy, encryption, retention and migrations for Turing Careers. This is the design, not the DDL: the Drizzle schema in `packages/core/src/db` is the source of truth once it exists, and it must follow the rules here. Processes and the action registry are in [02-architecture.md](02-architecture.md); the legal basis for each retention period is in [06-privacy-and-security.md](06-privacy-and-security.md), whose retention schedule wins if the two ever differ.

Requirements: APP-01–APP-09, PRO-01–PRO-02, PRO-04, PRO-08, ALR-02–ALR-07, AUTH-03, AUTH-08, ADM-01–ADM-09, SRC-10–SRC-13, ENR-01, ENR-13, PRV-04, PRV-06–PRV-09, NFR-10–NFR-11 ([01](01-requirements.md)).

## Conventions

- **Ids** are `uuid` with default `uuidv7()` (built into Postgres 18): time-ordered, safe in URLs, no sequence to guess. `audit_log` uses a `bigint` identity because it is append-heavy and never exposed.
- **Times** are `timestamptz`. Deadlines and start dates are `date` in Europe/Copenhagen.
- **Enumerations** are `text` with a `CHECK` constraint, not Postgres enum types, so a value can be added or retired with expand/contract.
- **Missing is `null`.** Never `''`, `"None"`, `"N/A"` or `"–"`. Free-text columns carry `CHECK (col IS NULL OR btrim(col) <> '')`; normalisers turn placeholder strings into `null` before insert.
- **Untrusted text** (from sources, partners or clients) lives in columns ending `_untrusted` until it has been cleaned.
- **Ciphertext** columns end in `_enc` and are `bytea`.
- **Foreign keys** to `users` are `ON DELETE CASCADE` on personal tables and `ON DELETE SET NULL` elsewhere, so deleting a student is one statement.

## Entity overview

```mermaid
erDiagram
  companies ||--o{ company_aliases : "known as"
  companies |o--o{ sources : "has"
  companies ||--o{ postings : "offers"
  sources ||--o{ source_runs : "runs"
  sources ||--o{ postings : "lists"
  postings ||--o{ posting_versions : "versions"
  postings |o--o{ postings : "duplicate_of"
  posting_versions }o--o| enrichments : "content_hash"
  posting_versions ||..o{ ai_jobs : "enriched by"
  users ||--o| user_keys : "data key"
  users ||--o| profiles : "owns"
  users ||--o{ applications : "tracks"
  postings |o--o{ applications : "tracked as"
  applications ||--o{ application_events : "history"
  users ||--o{ saved_searches : "saves"
  users ||--o{ feed_tokens : "subscribes"
  saved_searches |o--o{ feed_tokens : "feed of"
  users ||--o{ alert_deliveries : "receives"
  users ||--o{ grants : "authorises"
  users ||--o{ consents : "gives"
  users ||--o{ sessions : "signs in"
  users |o--o{ audit_log : "acted"
  postings |o--o{ takedowns : "target"
  companies |o--o{ takedowns : "target"
  sources |o--o{ takedowns : "target"
  postings |o--o{ problem_reports : "reported"
```

Not drawn: `ai_budget_months`, `rate_limits`, `worker_heartbeats`, `deletion_tombstones` (no foreign keys).

## Public catalogue

Public data. No row-level security; the `careers_web` and `careers_worker` roles read and write these tables.

| Table | Key columns | Constraints and notes |
|---|---|---|
| `companies` | `slug`, `name`, `name_normalised`, `website_url`, `careers_url`, `cvr` (optional, public), `sector`, `study_lines` text[], `typical_roles_note`, `description` (our words, written by admins), `is_partner`, `partner_from`, `partner_until`, `hidden_at`, timestamps | `slug` unique, `^[a-z0-9-]+$`. Seeded from the council's Companies database without contact people ([05 §4](05-sources-and-enrichment.md#4-company-registry)). `hidden_at` hides the company and all its postings (takedown or opt-out). |
| `company_aliases` | `company_id`, `alias_normalised` | `alias_normalised` unique. Lowercased, legal forms (`a/s`, `aps`, `gmbh`) and punctuation removed. This is how "Example A/S" on one source and "Example" on another become one company. |
| `sources` | `key`, `adapter`, `company_id` (null for multi-company feeds), `params` jsonb, `interval`, `listing_complete`, `next_run_at`, `paused_at`, `removed_at` | `key` unique; synced from the config file at worker start. A key missing from the file gets `removed_at` and its live postings close with reason `source_removed`. One built-in row `partner` (adapter `partner`) is created by a migration. |
| `source_runs` | `source_id`, `started_at`, `finished_at`, `error_code`, `error_detail` (≤ 1 kB), counts `seen`, `new`, `changed`, `closed`, `rejected`, `requests` | Counts ≥ 0; `rejected` counts items that failed to parse or validate or were rejected as site chrome. A run *counts* when `error_code IS NULL AND seen > 0`; only counting runs feed the 7-day mean. A run is *healthy* when it counts, has `rejected` at most 10 % of `seen` and `seen` is at least 50 % of the 7-day mean; only healthy runs feed closing ([05 §9](05-sources-and-enrichment.md#9-closing-rules)). |
| `postings` | identity: `source_id`, `source_key`, `company_id`, `company_name` (denormalised for search), `canonical_url`, `apply_url`. facts: `title`, `role_type`, `fields` text[], `skills` text[], `location_text`, `region`, `remote`, `paid`, `posting_language`, `danish_required` (`required`, `preferred`, `not_required`, null), `danish_evidence_untrusted` (one short sentence, ≤ 200 chars), `hours_min`, `hours_max` (per week), `summer_only`, `work_rules_fit`, `deadline`, `deadline_kind`, `starts_on`. ours: `summary` (≤ 600 chars). lifecycle: `status`, `first_seen_at`, `last_seen_at`, `first_published_at`, `closed_at`, `closed_reason`, `duplicate_of`, `current_version_id`, `locked_fields` text[]. search: `search` tsvector | `UNIQUE (source_id, source_key)`. `role_type` in the six role types. `status` in `live`, `closed`, `taken_down`; `(status = 'live') = (closed_at IS NULL)`. `0 ≤ hours_min ≤ hours_max ≤ 80`. `(deadline_kind = 'date') = (deadline IS NOT NULL)`; `deadline_kind` in `date`, `asap`, `rolling`, null = unknown. `duplicate_of <> id`. `work_rules_fit` (`fits`, `summer_only`, `exceeds`, null) is computed in code, never by a model. `locked_fields` are admin corrections that neither sources nor enrichment overwrite. `search` is `GENERATED ALWAYS … STORED` (Postgres 18 defaults to virtual generated columns, which cannot be indexed). |
| `posting_versions` | `posting_id`, `content_hash`, `fetched_at`, `facts_untrusted` jsonb (source fields as received, normalised), `text_untrusted` (contact details stripped), `text_length`, `enrichment_status` | `UNIQUE (posting_id, content_hash)`. `content_hash` is SHA-256 of the normalised facts and text. `enrichment_status` in `pending`, `enriched`, `rules_only`, `failed` ([05 §14](05-sources-and-enrichment.md#14-pipeline)). `text_untrusted` is set to null once the version's enrichment is applied or has finally failed, and at most 14 days after the fetch ([ADR-004](../decisions/004-sanctioned-sources-link-out.md): full text only as long as enrichment needs it). |
| `enrichments` | `content_hash`, `prompt_version`, `provider`, `model`, `result` jsonb (zod-validated), `tokens_in`, `tokens_out`, `cost_dkk` numeric(10,6), `created_at` | `UNIQUE (content_hash, prompt_version)`: identical text from two sources or two reruns is enriched once. `result` is applied to the posting by code (02, flow 6). |
| `ai_jobs` | `kind`, `subject` (content hash), `prompt_version`, `idempotency_key`, `state`, `priority`, `hop`, `provider`, `attempts`, `total_attempts`, `manual_retries`, `not_before`, `lease_token`, `lease_until`, `error_code`, `error_detail` (≤ 1 kB), `cost_dkk`, `created_at`, `finished_at` | `idempotency_key` unique and kept after failure, so the same content and prompt version can never be queued twice. `state` in `queued`, `leased`, `done`, `failed`, `cancelled`. `attempts ≤ 3` per hop, `total_attempts ≤ 9`, `manual_retries ≤ 1`. `(state = 'leased') = (lease_token IS NOT NULL)`. `lease_token` is a random uuid per lease, never an attempt counter. |
| `ai_budget_months` | `month` (first day), `limit_dkk`, `spent_dkk`, `stopped_at`, `alerted_pct` (the highest of 50, 80 and 100 % already alerted) | Primary key `month`. `spent_dkk` grows in the same transaction that completes a job. The limit is copied from the config file when the month starts or the file changes. Kept indefinitely for the treasurer (no personal data). |

**Partner postings are ordinary postings** whose source is the built-in `partner` source. Admins enter them through an admin action; they then go through the same normalise → de-duplicate → enrich → publish path, and the admin's fields are `locked_fields`. They close on their deadline, by an admin, or (rolling ones) 60 days after entry unless renewed ([05 §3.1](05-sources-and-enrichment.md#31-partner-entry)); nothing closes them for being absent from a listing. The UI labels them "Partner" from `sources.adapter = 'partner'`, and `companies.is_partner` labels sponsor companies. No separate table.

## Personal data

Every table here has `user_id`, row-level security (in V1, from M2 when these tables arrive), and a cascade from `users`.

| Table | Key columns | Constraints and notes |
|---|---|---|
| `users` | `keycloak_sub`, `email`, `display_name`, `locale`, `created_at`, `last_active_at`, `inactivity_warned_at` | `keycloak_sub` unique. Only what [ADR-003](../decisions/003-council-keycloak-dtu-only-at-launch.md) allows: never a student number or CPR. `last_active_at` (web or MCP) is updated at most once a day. Created on first sign-in or first MCP token through a `SECURITY DEFINER` function (the lookup happens before `app.user_id` is known). |
| `user_keys` | `user_id` (primary key), `dek_wrapped`, `kek_id`, `created_at`, `rewrapped_at` | One data key per student, created at the first encrypted write. |
| `profiles` | `user_id` (primary key), `data_enc`, `schema_version`, `revision`, `updated_at` | The structured profile (education, experience, projects, skills with aliases, languages, each item with a stable id) as one encrypted JSON document ([ADR-005](../decisions/005-student-data-and-ai-boundary.md)). Updates are `WHERE revision = expected` so two tabs or an agent cannot silently overwrite each other. |
| `applications` | `posting_id` (null, `ON DELETE SET NULL`), `title`, `company_name`, `apply_url`, `status`, `status_changed_at`, `deadline`, `notes_enc`, timestamps | `UNIQUE (user_id, posting_id) WHERE posting_id IS NOT NULL`. `status` in the nine statuses of the [plan README](README.md#names-use-these-everywhere); "saved postings" are applications in `saved`. Title, company and link are copied at creation, so the tracker keeps working after the posting is purged (12 months after closing), and a student can track an application found elsewhere by entering them by hand, with nothing fetched (APP-09). |
| `application_events` | `application_id`, `at`, `from_status`, `to_status`, `actor`, `client_id`, `note_enc` | Append-only: app roles have no `UPDATE` or `DELETE`; rows go only when the student is deleted (the cascade runs as the table owner). `actor` in `student`, `agent`, `system`; `(actor = 'agent') = (client_id IS NOT NULL)`, so agent changes are never credited to the student. `system` may only write `to_status = 'expired'`, from `saved` or `preparing`, when the posting closes (APP-06). |
| `saved_searches` | `name`, `filters` jsonb, `filters_version`, `alerts`, `watermark_at`, `created_at` | `filters` validates against the same zod schema as the search action's input. `alerts` in `off`, `daily` (default), `weekly`. At most 20 per student (checked in the action). Stored in plain text because the worker matches them for alerts. |
| `feed_tokens` | `kind`, `saved_search_id`, `token_hash`, `created_at`, `last_used_at`, `revoked_at` | `token_hash` unique: SHA-256 of a 256-bit random token shown once in the feed URL. `kind` in `applications`, `saved_search`; `(kind = 'saved_search') = (saved_search_id IS NOT NULL)`. |
| `alert_deliveries` | `kind`, `for_date`, `saved_search_ids` uuid[], `posting_count`, `reminder_count`, `status`, `attempts`, `provider_message_id`, `sent_at`, `error_code` | `UNIQUE (user_id, kind, for_date)` makes digests idempotent. No email body is stored. |
| `grants` | `client_id`, `client_name_untrusted`, `scopes` text[], `first_used_at`, `last_used_at`, `revoked_at` | `UNIQUE (user_id, client_id)`. Created on the first valid token from that client. After revocation, tokens issued before `revoked_at` are refused; reconnecting from the assistant (a new sign-in and consent) works again. Revocation also reaches Keycloak ([04 §2.7](04-mcp-and-auth.md#27-grants)). |
| `consents` | `kind`, `version`, `given_at`, `withdrawn_at` | `kind` in `privacy_notice`, `email_alerts`. `UNIQUE (user_id, kind) WHERE withdrawn_at IS NULL`. Withdrawal is a new timestamp, not a delete. |
| `audit_log` | `id` bigint, `at`, `request_id`, `caller_kind`, `user_id` (`ON DELETE SET NULL`), `client_id`, `action`, `target_type`, `target_id`, `ok`, `error_code` | Append-only like `application_events`. One row per mutating action (success or failure), per personal tool call by an agent, reads included ([04 §3.11](04-mcp-and-auth.md#311-activity-log-what-did-my-agent-do)), and per sign-in (PRV-08). **No input values**, so it never holds profile text, notes or filters. The privacy centre shows a student their own rows. |

### Operational tables

| Table | Key columns | Notes |
|---|---|---|
| `sessions` | `id_hash` (primary key), `user_id`, `is_admin`, `id_token_enc`, `refresh_token_enc`, `keycloak_sid`, `auth_time`, `created_at`, `last_seen_at`, `idle_expires_at`, `expires_at` | BFF sessions ([04 §1.3](04-mcp-and-auth.md#13-session)). Looked up by hash before the user is known, so no row-level security; the worker has no grant. ID and refresh tokens are encrypted with `SESSION_KEY`, not the student's data key. |
| `rate_limits` | `bucket` (primary key), `window_start`, `count` | `UNLOGGED`: fast, and losing it on a crash only resets limits. |
| `worker_heartbeats` | `process` (primary key), `git_sha`, `schema_version`, `started_at`, `seen_at`, `loops` jsonb | Shown in admin and `/api/health`; a stale or old-version worker is visible at once. |
| `deletion_tombstones` | `sub_hash` (primary key), `deleted_at` | The erasure ledger: SHA-256 of the Keycloak `sub` of a deleted student. Used only to re-apply deletions after every restore; purged when the backups that could contain the student have aged out. |

## Admin

| Table | Key columns | Constraints and notes |
|---|---|---|
| `takedowns` | `received_at`, `due_at` (`received_at + 24 h`, generated), `target_kind`, `posting_id`, `company_id`, `source_id`, `url_canonical`, `reason`, `reference`, `status`, `handled_by` (`ON DELETE SET NULL`), `handled_at`, `note` | `target_kind` in `posting`, `company`, `source`, `url`; `num_nonnulls(posting_id, company_id, source_id, url_canonical) = 1` and it matches `target_kind`. `reason` in `rightsholder`, `employer`, `inaccurate`, `other`. `status` in `open`, `done`, `rejected`. `reference` points to where the request arrived: a problem report, the site's contact address or GitHub's private form; requesters' names and emails stay there, not here. An open or done takedown is checked at publish and in every catalogue query, so a re-fetch never brings the posting back. |
| `problem_reports` | `received_at`, `posting_id` (null for a site-wide report, `ON DELETE SET NULL`), `kind`, `note_untrusted` (≤ 2,000 chars), `reply_email` (optional), `status`, `takedown_id`, `closed_at` | Reports from the "Report a problem" form (PUB-15), shown in `/admin/postings`. `kind` in `wrong_language`, `wrong_hours`, `closed`, `scam`, `takedown`, `other` ([07 §5.4](07-ux.md#54-posting-page-jobsid)); a `takedown` report links the `takedowns` row it opened. `status` in `open`, `done`, `rejected`. Deleted 90 days after `closed_at` (ADM-09). |

Partner reports ([ADR-008](../decisions/008-student-side-matching-only.md)) are computed on request from `applications` with a minimum group of 10 and need no table.

## De-duplication keys

| What | Key | Effect |
|---|---|---|
| Same posting, same source | `UNIQUE (source_id, source_key)`; `source_key` is the ATS job id, else SHA-256 of the canonical URL | Upsert, never a second row |
| Same posting, other source | Same `canonical_url`; or same `company_id` + trigram title similarity ≥ 0.8 + overlapping `region` (or both remote) + first seen within 30 days, merged automatically only if the deadline or apply URL also matches ([05 §7](05-sources-and-enrichment.md#7-de-duplication)) | New row gets `duplicate_of`, or goes to the admin duplicates queue; only canonical rows are listed. Admins can set or clear `duplicate_of` by hand |
| Same content | `posting_versions (posting_id, content_hash)`; `enrichments (content_hash, prompt_version)` | No new version for an unchanged posting; one enrichment per distinct text |
| Same AI work | `ai_jobs.idempotency_key = kind:subject:prompt_version`, kept after failure | No enqueue path can loop |
| Same digest | `alert_deliveries (user_id, kind, for_date)` | A restart never sends twice |
| Same tracked posting | `applications (user_id, posting_id)` | "Save" twice is a no-op that says so |

Canonical URL: lowercase host, `www.` removed, fragment removed, tracking parameters (`utm_*`, `gclid`, `fbclid`, `ref`, …) removed, remaining query parameters sorted, trailing slash trimmed. The stored `apply_url` keeps the original form, because some sites need their parameters.

## Tenancy

Three layers, each enough on its own to stop the common mistakes.

**1. Scoped data access in core.** `invoke` gives the handler `ctx.data`, built for the caller ([02](02-architecture.md#the-invoke-pipeline)). Personal repositories take the user id from `ctx` only; none accepts a user id argument. Personal tables are not exported from `core/db` except to the scoped-access module, enforced by the `exports` map and a lint rule.

**2. Postgres row-level security, as defence in depth.** In V1, from M2 when the first personal table arrives, every personal table has RLS enabled and forced. The scoped-access module opens a transaction and sets the user with a transaction-local setting, so the value never leaks to the next request on a pooled connection. With nothing set, the policies match no rows.

```sql
CREATE FUNCTION app_user_id() RETURNS uuid LANGUAGE sql STABLE
  AS $$ SELECT nullif(current_setting('app.user_id', true), '')::uuid $$;

ALTER TABLE applications ENABLE ROW LEVEL SECURITY;
ALTER TABLE applications FORCE ROW LEVEL SECURITY;
CREATE POLICY own_rows ON applications TO careers_web
  USING (user_id = app_user_id()) WITH CHECK (user_id = app_user_id());
CREATE POLICY reminders ON applications FOR SELECT TO careers_worker USING (true);
```

```ts
export const asStudent = <T>(userId: string, fn: (tx: Tx) => Promise<T>) =>
  db.transaction(async (tx) => {
    await tx.execute(sql`select set_config('app.user_id', ${userId}, true)`);
    return fn(tx);
  });
```

**3. Database roles and grants.** Least privilege per process; no app role has `BYPASSRLS` or owns a table.

| Role | Catalogue | Personal tables |
|---|---|---|
| `careers_owner` | owner | owner. Used only by `migrate`. Owns the `SECURITY DEFINER` functions (user resolution, purges, expiring applications of closed postings). |
| `careers_web` | read and write | Own rows only, through the policies. No `UPDATE` or `DELETE` on `application_events` and `audit_log`. Insert into `deletion_tombstones`. |
| `careers_worker` | read and write | Through `USING (true)` policies for its role: `SELECT` on `users (id, email, locale, last_active_at)`, `saved_searches`, and `applications` without `notes_enc`; read and write `alert_deliveries`; insert `audit_log`; execute the purge functions and the function that moves `saved`/`preparing` applications of a closed posting to `expired` with a `system` history row (APP-06). **No grant at all** on `profiles`, `user_keys`, `sessions`, `grants`, `feed_tokens`, `consents`. |

These are the three database roles. The break-glass role in [06](06-privacy-and-security.md#access-control) (`careers_breakglass`) is an operator tool, `NOLOGIN` except during a recorded break-glass, and no process uses it.

A CI test lists every table with a `user_id` column from the catalogue views and fails if RLS is not enabled and forced or no policy exists, so a new table cannot forget it.

## Envelope encryption

| Piece | Choice |
|---|---|
| What is encrypted | `profiles.data_enc`, `applications.notes_enc`, `application_events.note_enc`: the free text that may hold anything. Structured columns (status, dates, posting ids) stay plain so they can be queried. |
| Data key (DEK) | 32 random bytes per student, created at the first encrypted write. |
| Data encryption | AES-256-GCM from `node:crypto`, a random 96-bit nonce per write. Blob: `version ‖ nonce ‖ ciphertext ‖ tag`. Associated data = `table:column:user_id`, so a ciphertext copied to another student's row fails to decrypt. |
| Wrapping | The DEK is encrypted with the active key-encryption key (AES-256-GCM) and stored with its `kek_id` in `user_keys`. |
| Key-encryption key (KEK) | `PROFILE_KEKS` (id → key) and `PROFILE_KEK_ACTIVE` in web's environment only, with copies in the council password manager held by at least two people. Never in the database, the repository or the backups. A stolen database or backup therefore exposes no profile. |
| Who decrypts | web only, inside a request, for the student's own data or a granted agent's call. The worker has no KEK and no grant on these tables. Decrypted data is never cached or logged. |
| KEK rotation | Yearly, and at once when a holder leaves or exposure is suspected: add a new key id, make it active, run `just rotate-kek` (re-wraps every DEK, no data re-encryption), check that no row uses the old id, then remove the old key once every backup holding DEKs wrapped with it has expired (35 days; [09](09-operations.md#rotate-keys)). |
| DEK rotation | Per student when their data may have been exposed with an old KEK: decrypt and re-encrypt that student's rows under a new DEK in one transaction. |
| Loss | Losing every copy of the KEK makes profiles and notes unreadable; students re-import their profile from an export. The restore drill checks that a sample profile decrypts. |

## Retention

The worker's nightly purge enforces these. The authoritative schedule, with the legal basis, is in [06-privacy-and-security.md](06-privacy-and-security.md#retention-schedule); this table maps it onto tables.

| Data | Kept | Then |
|---|---|---|
| `posting_versions.text_untrusted` | until that version's enrichment is applied or has finally failed, at most 14 days | set to null |
| Closed or taken-down `postings` with their versions | 12 months after `closed_at` | deleted; `applications.posting_id` becomes null (the application keeps its own title, company and link) |
| `enrichments` | while a posting version references the hash | deleted |
| `ai_jobs` | done 30 days, failed or cancelled 90 days | deleted (`idempotency_key` goes with them) |
| `source_runs` | 90 days | deleted |
| `companies`, `sources`, `ai_budget_months` | while useful; no personal data | admin decision |
| `users` and everything cascading from them | until the student deletes the account, or 24 months after the last web sign-in or MCP use (warning email 30 days before) | deleted with the cascade below |
| `alert_deliveries` | 30 days | deleted |
| `audit_log` | 12 months | deleted by a `SECURITY DEFINER` purge function |
| `sessions` | until `expires_at` (30 days absolute, 14 days idle) | deleted |
| `feed_tokens` revoked | 30 days after revocation | deleted |
| `rate_limits` | the current window | overwritten |
| `problem_reports` | 90 days after closing | deleted |
| `takedowns` | 3 years after handling (proof that we complied); no personal data | deleted |
| `deletion_tombstones` | until every backup that could hold the student has expired (35 days) + 7 days | deleted |
| Backups (base backups and WAL) | 30 days (the ADR-010 tool's retention); an R2 lifecycle rule deletes anything older than 35 days | expire in R2 |

## Export format

One JSON document, `turing-careers-export-YYYY-MM-DD.json`, versioned so an import can check it. Times in ISO 8601; ids as in the database; everything decrypted.

```json
{
  "format": "turing-careers-export",
  "version": 1,
  "exportedAt": "2027-03-15T10:00:00Z",
  "account": { "email": "…", "displayName": "…", "locale": "en", "createdAt": "…" },
  "profile": { "schemaVersion": 1, "education": [], "experience": [], "projects": [], "skills": [], "languages": [] },
  "applications": [{ "id": "…", "title": "…", "company": "…", "status": "applied", "notes": "…", "events": [] }],
  "savedSearches": [{ "name": "…", "filters": {}, "alerts": "weekly" }],
  "grants": [{ "client": "…", "scopes": [], "firstUsedAt": "…", "revokedAt": null }],
  "consents": [], "alertDeliveries": [], "activity": []
}
```

The `profile` section is exactly what profile import accepts, so the export is also the portability format. Feed tokens and session data are not exported (they are credentials).

## Deletion cascade

`DELETE FROM users WHERE id = app_user_id()` in one transaction, after Keycloak revocation ([02](02-architecture.md#8-export-and-delete-privacy-centre)):

| Cascades (deleted) | Kept, unlinked |
|---|---|
| `user_keys`, `profiles`, `applications` → `application_events`, `saved_searches` → `feed_tokens`, `alert_deliveries`, `grants`, `consents`, `sessions` | `audit_log` rows with `user_id` set to null until their 12 months pass; `takedowns.handled_by` set to null |

The same transaction inserts a `deletion_tombstones` row and an anonymous `account_deleted` audit row. Copies in backups remain until the backups expire (at most 35 days); the privacy notice says so. The erasure ledger is re-applied after every restore, before the app starts, even though a restore to the latest point already includes every deletion (re-applying is idempotent). If a restore has to stop at an earlier point, the runbook in [09-operations.md](09-operations.md#restore) first copies `deletion_tombstones` out of the damaged database (or the newest readable backup). Data held by processors (email provider logs, Sentry) follows their DPA retention.

## Migrations

- **Generated, not hand-written.** Change the Drizzle schema, run `just db-generate`, commit the generated SQL and snapshot. Never edit generated files.
- **What Drizzle cannot express** (role grants, `FORCE ROW LEVEL SECURITY`, `SECURITY DEFINER` functions, `UNLOGGED`) goes in a custom migration created with `drizzle-kit generate --custom`. These always get a human review.
- **Expand/contract.** Every migration must work with the code version before it, because the old worker or web may still run during a deploy:
  1. *Expand:* add a nullable column, a new table or a new `CHECK` value. Ship code that writes both and reads the new.
  2. *Backfill* in a worker job (or in the migration for small tables).
  3. *Contract* in a later PR, after the deploy is verified: drop the old column, tighten to `NOT NULL`.
  Renames are add + copy + drop. A drop or rename needs human approval ([AGENTS.md](../../AGENTS.md)) and the PR template's expand/contract box ticked.
- **Safety.** Migrations set `lock_timeout = '5s'`. Tables are small in V1, so plain `CREATE INDEX` is fine; use `CONCURRENTLY` in its own migration once a table passes ~1 million rows.
- **Order.** The `migrate` service runs before web and worker start. The worker refuses to lease jobs when the database is newer than its code.
- **CI** applies all migrations to an empty Postgres 18, runs `drizzle-kit check`, and fails if `drizzle-kit generate` would produce a new file (schema and migrations out of step).

## Main indexes

| Table | Index | Serves |
|---|---|---|
| `postings` | `UNIQUE (source_id, source_key)` | upsert |
| `postings` | `(canonical_url)` | cross-source de-duplication |
| `postings` | partial `(deadline, id) WHERE status = 'live' AND duplicate_of IS NULL` | catalogue by deadline, keyset paging |
| `postings` | partial `(first_published_at DESC, id)` with the same condition | "newest" and alert digests |
| `postings` | GIN `(search)` | full-text search |
| `postings` | GIN `(title gin_trgm_ops)` | fuzzy title, duplicate detection |
| `postings` | GIN `(fields)`; `(company_id)` | facets, company pages |
| `companies` | `UNIQUE (slug)`; GIN `(name gin_trgm_ops)` | URLs, autocomplete |
| `company_aliases` | `UNIQUE (alias_normalised)` | company matching |
| `posting_versions` | `UNIQUE (posting_id, content_hash)`; `(content_hash)` | change detection, enrichment lookup |
| `enrichments` | `UNIQUE (content_hash, prompt_version)` | reuse |
| `ai_jobs` | `UNIQUE (idempotency_key)`; partial `(priority DESC, created_at) WHERE state = 'queued'`; partial `(lease_until) WHERE state = 'leased'` | enqueue, lease, sweep |
| `source_runs` | `(source_id, started_at DESC)` | health, closing |
| `applications` | partial `UNIQUE (user_id, posting_id)`; `(user_id, status)`; `(deadline) WHERE status IN ('saved', 'preparing')` | tracker, reminders |
| `application_events` | `(application_id, at)` | history |
| `saved_searches` | `(user_id)`; partial `(alerts) WHERE alerts <> 'off'` | alert run |
| `feed_tokens` | `UNIQUE (token_hash)` | feed lookup |
| `alert_deliveries` | `UNIQUE (user_id, kind, for_date)` | idempotent digests |
| `grants` | `UNIQUE (user_id, client_id)` | token check |
| `audit_log` | `(user_id, at DESC)`; `(at)` | privacy centre, purge |
| `sessions` | `(user_id)`; `(expires_at)` | sign-out everywhere, purge |
| `takedowns` | `(status, due_at)` | admin queue, 24-hour deadline |
| `problem_reports` | `(status, received_at)`; `(closed_at)` | admin queue, purge |

## Open questions

D-numbers refer to the [working defaults](../decisions/working-defaults.md).

1. **Decided:** inactive accounts are deleted 24 months after the last web sign-in or MCP use, with a warning email 30 days before (D1).
2. **Decided:** tracker notes (`notes_enc`, `note_enc`) are encrypted with the same per-student key as the profile (D8, [ADR-005](../decisions/005-student-data-and-ai-boundary.md)).
3. **Open:** may a partner let us show their whole ad? — **Default adopted until decided:** no in V1; partner postings follow the same facts + summary + link rule as everything else ([ADR-004](../decisions/004-sanctioned-sources-link-out.md)), so there is one display path; revisit with the sponsorship team — **Owner:** council
4. **Decided:** backups are kept 30 days with an R2 lifecycle backstop at 35 days; erasure reaches backups "within 35 days", and the erasure ledger is re-applied after any restore (D5).
5. **Decided:** activity and audit log rows are kept 12 months (D2).
6. **Decided:** closed postings are kept 12 months, and each application keeps its own copy of title, company and link (D6).
