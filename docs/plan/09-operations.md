# Operations

How Turing Careers is built, deployed, configured, backed up, watched and repaired. It applies from M0. The security reasons behind these choices are in [06-privacy-and-security.md](06-privacy-and-security.md); the database and backup decision is [ADR-002](../decisions/002-self-hosted-postgres-on-dokploy.md). The pattern follows the council's other projects: Dokploy behind a Cloudflare Tunnel, images built in GitHub Actions and pushed to GHCR, R2 in the EU for encrypted backups.

Hosting, the domain and every account below must be council-owned, with at least two people able to act; see [TODO.md](../../TODO.md).

Requirements: OPS-01–OPS-16, NFR-04–NFR-07, NFR-14, PRV-12, PRV-17 ([01](01-requirements.md)).

## Environments

| | Local | Test | Production |
|---|---|---|---|
| URL | `localhost` | `careers-test.turingcouncil.com` | `careers.turingcouncil.com` |
| Deploys | `just up` (one command) | Every merge to `main` | A release tag `vX.Y.Z` |
| Data | Synthetic seed | Synthetic seed plus a few live ATS sources | Real |
| Sign-in | Mock OIDC issuer | The council Keycloak's test realm, testers only ([04](04-mcp-and-auth.md)) | Council Keycloak (before it is live: `/admin` behind Cloudflare Access) |
| Enrichment | Stub provider or recorded responses | Real providers, small budget | Real providers, monthly budget |
| Email | Local mail catcher | Allow-listed testers only | Real |
| Backups | None | None (rebuildable) | WAL archiving and nightly base backups to R2 |
| Search engines | n/a | `noindex` and a "test" banner | Indexed |

- Production data is never copied to test or local. Test can be wiped at any time.
- Test and production run the same images; only configuration differs.
- `just up` starts Postgres, the mock OIDC issuer and a mail catcher (Mailpit) in Docker, and runs web and worker against them ([02](02-architecture.md#local-development)).

## CI/CD

```
PR       → CI: lint, types, tests, isolation suite, migration check, image build (no push)
main     → build → push ghcr.io/turing-council/careers-{web,worker}:sha-<sha>, move :test
         → Dokploy webhook (test stack) → smoke test
vX.Y.Z   → approval (GitHub environment "production") → point :prod at the same digests (no rebuild)
         → Dokploy webhook (production stack) → smoke test
```

- **Images are built only in GitHub Actions**, never on the host: the host is shared and a build would starve Postgres. Images hold no secrets, so they can be public. Base images are pinned by digest.
- **Channel tags.** The stacks use `:test` and `:prod` with `pull_policy: always`, and each Dokploy webhook only triggers a redeploy. GitHub therefore holds two webhook URLs and no Dokploy API token. Releasing retags existing digests (`docker buildx imagetools create`), so production runs exactly what test ran. The workflow summary and release notes record each digest.
- **Approval.** The `production` environment requires a reviewer other than the person who tagged.
- **Smoke test** after every deploy: `/api/health` reports the expected version; a public posting page returns 200 with the CSP header; `/me` without a session redirects to sign-in and sends `Cache-Control: private, no-store`; `/mcp` lists the public tools; a personal tool without a token gets 401 pointing to the resource metadata. A failure alerts the team. Rollback stays manual (runbook below).

**Migrations.**

- A one-shot `migrate` service runs from the worker image. `web` and `worker` are replaced only after it exits successfully; if it fails, the old containers keep running.
- Every migration is **expand/contract**, so the previous image works against the new schema and rollback is just the previous image:

| Step | What | When |
|---|---|---|
| Expand | Add tables, nullable columns, indexes (plain `CREATE INDEX` while tables are small; `CONCURRENTLY`, in its own migration outside a transaction, once a table passes about a million rows, as in [03](03-data-model.md#migrations)) | Release N |
| Migrate | Code writes both shapes and reads the new one; a batched worker job backfills | Release N (or N+1) |
| Contract | Drop the old column or table once no deployed version reads it | Release N+1 or later, with human approval |

- Never rename or drop in one step. Drops and renames need human approval ([AGENTS.md](../../AGENTS.md)).
- CI applies all migrations to an empty database and to the previous release's schema. The reviewer checks the expand/contract box in the PR template.
- Each deploy causes a few seconds of downtime while containers are swapped. Zero-downtime deploys are not a V1 goal.

## The Dokploy stack

One Dokploy project, "Turing Careers", with a compose stack per environment. The production stack:

| Service | Image | Job | Networks | Start limits |
|---|---|---|---|---|
| `migrate` | `careers-worker` | One-shot migrations | internal | 0.5 CPU, 512 MiB |
| `web` | `careers-web` | Pages, `/api`, `/mcp`, `/admin` | internal, edge | 1 CPU, 1 GiB |
| `worker` | `careers-worker` | Sources, enrichment, alerts, purges | internal (with internet egress) | 0.5 CPU, 768 MiB |
| `postgres` | `postgres:18` plus the backup tool | Database; ships WAL to R2 | internal | 1 CPU, 2 GiB |
| `backup` | The backup tool | Nightly base backup, retention, monthly restore drill | internal | 0.5 CPU, 512 MiB |
| `cloudflared` | `cloudflare/cloudflared` | Tunnel from Cloudflare to `web` | edge | 0.25 CPU, 128 MiB |

The test stack uses half these limits and has no `backup` service.

- **No published ports and no Dokploy domain.** Traffic reaches `web` only through the tunnel, so no host-level reverse proxy can route around Cloudflare, and `CF-Connecting-IP` can be trusted.
- **The tunnel and the `careers.` and `careers-test.` hostnames** live in the council-owned Cloudflare account.
- **Postgres stays on the stack's private network**, never on a network shared with the host's other projects.
- **Resource limits on every service**, because the host runs other services too. Revisit them after a month of metrics.
- **Volumes:** `pgdata` only; V1 stores no uploads. Docker log rotation keeps about 14 days.
- **Health:** `web` serves `/api/health` (OPS-11: database reachable, schema at the expected version, worker heartbeat age, release version, enrichment budget state, nothing personal; 503 when the database is unreachable or the schema is wrong) and `/api/health/live` (process up, for the container health check); `postgres` uses `pg_isready`; `worker` writes a heartbeat row every minute, and the worker alert fires as in OPS-12 (silent for 30 minutes with jobs waiting, or a loop failing 3 times in a row).
- **Admin access before Keycloak:** until the council Keycloak is live, a Cloudflare Access application with one-time PIN on the council's Cloudflare account guards `/admin` (and only `/admin`; never `/mcp` or `/.well-known/*`), limited to the careers team ([04 §1.7](04-mcp-and-auth.md#17-admins)).

```yaml
# Illustrative excerpt of the production stack
services:
  migrate:
    image: ghcr.io/turing-council/careers-worker:prod
    pull_policy: always
    command: ["node", "dist/migrate.js"]
    networks: [internal]
  web:
    image: ghcr.io/turing-council/careers-web:prod
    pull_policy: always
    depends_on: { migrate: { condition: service_completed_successfully } }
    networks: [internal, edge]          # no ports:, no Dokploy domain
    deploy: { resources: { limits: { cpus: "1", memory: 1g } } }
```

## Secrets and configuration

Names only. `.env.example` in the repository lists every name with dummy values. This table and the configuration table in [02](02-architecture.md#configuration) list the same names; change both together.

| Name | Used by | Lives in |
|---|---|---|
| `DATABASE_URL` (role differs per process), `POSTGRES_PASSWORD` | migrate, web, worker, backup, postgres | Dokploy env |
| `CONFIG_FILE`, `PUBLIC_BASE_URL`, `LOG_LEVEL`, `GIT_SHA` (build argument) | web, worker | Dokploy env (not secret) |
| `PROFILE_KEKS` (JSON map of key id → key), `PROFILE_KEK_ACTIVE` | web only | Dokploy env; escrowed in the council password manager |
| `SESSION_KEY` | web | Dokploy env |
| `KEYCLOAK_ISSUER`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET`, `MCP_AUDIENCE` (the canonical MCP URL) | web | Dokploy env; the client secret is regenerable in Keycloak |
| `LINK_SIGNING_KEY` | web, worker | Dokploy env |
| AI provider keys, one per provider, named in the config file (e.g. `AI_EU_PRIMARY_API_KEY`) | worker | Dokploy env |
| `EMAIL_API_KEY`, `EMAIL_FROM`, `OPS_ALERT_EMAIL` | worker | Dokploy env |
| `BACKUP_ENCRYPTION_KEY`, `R2_ENDPOINT`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` | postgres, backup | Dokploy env; the encryption key is escrowed |
| `R2_DRILL_ACCESS_KEY_ID`, `R2_DRILL_SECRET_ACCESS_KEY` (read-only) | backup (restore drill) | Dokploy env |
| `TUNNEL_TOKEN` | cloudflared | Dokploy env |
| `SENTRY_DSN` (from M2) | web, worker | Dokploy env |
| `DOKPLOY_WEBHOOK_TEST`, `DOKPLOY_WEBHOOK_PROD` | GitHub Actions | GitHub environment secrets |

- Production secrets live only in Dokploy env and the council password manager (two or more holders), never in a personal vault.
- Each password-manager entry records its owner, where it is used and its next rotation date.
- Non-secret settings that change per environment live in the versioned config file named by `CONFIG_FILE` (`config/careers.<env>.yaml`: sources, AI providers and task routes, schedules, the budget `monthly_budget_dkk`); see [02](02-architecture.md#configuration). A process with a missing or invalid value refuses to start; there are no default keys.

## Backups and restore

| What | How |
|---|---|
| Continuous | WAL archiving to R2. `archive_timeout = 300` makes a quiet database still ship WAL at least every 5 minutes |
| Nightly | Base backup at 03:00 Europe/Copenhagen |
| Encryption | Client-side before upload, with `BACKUP_ENCRYPTION_KEY`. Profiles and notes inside are also envelope-encrypted |
| Storage | A private R2 bucket with EU jurisdiction; a write token scoped to that bucket for backups and a read-only token for drills. Bucket lock for 7 days if available (per research on 2026-11-28; verify: https://developers.cloudflare.com/r2/buckets/bucket-locks/) |
| Retention | The backup tool keeps 30 days of base backups plus the WAL they need. An R2 lifecycle rule deletes anything older than 35 days as a backstop |
| Tool | WAL-G or pgBackRest, chosen in the M0 spike (ADR-010, reserved). Both encrypt client-side; confirm the cipher settings in the spike |
| Targets | RPO ≤ 15 minutes, RTO ≤ 4 hours (NFR-07) |

**Restore drill**, monthly and before every Postgres major upgrade. It runs as a one-shot job in the production stack at night, with its own limits, and never on GitHub-hosted runners, because the restored data is personal:

1. Restore the latest base backup and WAL from R2 into an ephemeral Postgres 18 container, using the read-only token.
2. Check that the schema version matches production, and that the row counts of key tables are within 1 % of the counts the worker recorded at backup time.
3. Measure RPO: the age of the newest worker heartbeat in the restored data.
4. Decrypt the synthetic canary profile with the KEK.
5. Record the result and duration on the admin health page, alert on failure, and destroy the container and volume.

Once before M2, and yearly after that, run the drill on another council-controlled machine to prove recovery from loss of the host. Each quarter a key holder checks the escrowed key fingerprints against the admin health page. Keycloak's own backups belong to its owners; a restore assumes Keycloak `sub` values are stable.

## Monitoring

| Signal | Source | Alert when |
|---|---|---|
| Uptime | Off-host uptime service, every minute, on the home page, `/api/health` and the public `/mcp` tool list (OPS-10) | Two consecutive failures |
| Worker | Heartbeat row and loop status | Silent for 30 minutes with jobs waiting, or a loop failing 3 times in a row (OPS-12) |
| Source health | `source_runs` | The triggers in [05 §10](05-sources-and-enrichment.md#10-source-health) (once a day per source) |
| Enrichment | `ai_jobs` and the budget | 50 %, 80 % and 100 % of the monthly budget; oldest queued job over 24 h; more than 20 % of jobs failing in a day |
| WAL archiving | `pg_stat_archiver` | Last archived WAL older than 15 minutes, or any failed archive |
| Base backups and drills | Result rows written by the `backup` service | Last base backup older than 26 h; last drill failed or older than 35 days |
| Disk | Host disk and `pgdata` | 80 % (warning), 90 % (urgent) |
| Containers | Docker | More than 3 restarts in an hour; out-of-memory kills |
| Email | Provider and alert job | Digest job failed; bounces above 5 % in a day |
| Errors (from M2) | Error tracking | A new issue type or an error-rate spike |

- The worker sends alerts to a private council careers channel and by email to the operators: one alert per problem per day.
- The admin health page shows all of these in one place, plus the KEK and backup-key fingerprints and the purge counts.

## Runbooks

### Deploy and rollback

1. Merge to `main`. Test deploys by itself; check the smoke test and click through the key journeys on test.
2. Tag `vX.Y.Z` on that commit. The release notes list any migrations.
3. Someone other than the tagger approves the `production` run.
4. Watch the smoke test and errors for 15 minutes.
5. Rollback: run the release workflow for the previous tag. It points `:prod` at the previous digests and triggers the webhook. The expanded schema still works with the older image.
6. If a migration damaged data, stop and follow [Restore](#restore).
7. Write down what happened in the release issue.

### Restore

1. If data was lost or exposed, start [Security incident](#security-incident) as well. Stop `cloudflared` (or turn on maintenance mode) and the worker.
2. Choose the target time: the latest, or just before the bad change. First export the erasure ledger (`deletion_tombstones`) from the current database, or from the newest readable backup.
3. Keep the old volume under a new name for investigation; create a fresh `pgdata`.
4. Restore the base backup and WAL to the target time with the backup tool. On a new host, take the keys from the password manager.
5. Start Postgres, check the schema version, and deploy the image that matches it.
6. Re-apply the erasure ledger after every restore, even one to the latest point: delete every account it lists (re-applying is idempotent).
7. Start the worker, then web; run the smoke test.
8. Record the actual RPO and RTO. Tell students if their recent changes were lost.
9. Delete the old volume after the incident review, within 35 days.

### Rotate keys

**Provider tokens and secrets** (AI, email, R2, tunnel, Keycloak client secret, `SESSION_KEY`, `LINK_SIGNING_KEY`):

1. Create the new value at the provider; update Dokploy env and the password-manager entry.
2. Redeploy the affected services and verify: smoke test; for R2, a new WAL segment arrives; for email, a test message.
3. Revoke the old value. A new session key signs everyone out, so rotate it at night.

**Backup encryption key:**

1. Add the new key and force a new base backup; run a drill against it.
2. Keep the old key in the password manager until every older backup has expired (35 days), then delete it.

**Profile KEK:**

1. Generate a 256-bit key and save it in the password manager first.
2. Add it to `PROFILE_KEKS` under a new key id and set `PROFILE_KEK_ACTIVE` to that id; keep the old entry in the map; deploy web.
3. Run `just rotate-kek` ([03](03-data-model.md#envelope-encryption)). It rewraps data keys only and reports counts.
4. Check: no data key left on the old KEK ID, a test profile opens, the fingerprint on the health page matches the escrow.
5. After 35 days, the backup window, remove the old key id from `PROFILE_KEKS` and delete the old key from the password manager.
6. If the old KEK may be compromised, also run the re-encrypt job (new data keys for every student) and follow [Security incident](#security-incident).

### Source broken

1. The alert or the admin page shows the failing source and its recent runs.
2. Pause the source in the admin area. A failing source never closes postings: closing only counts healthy runs ([05 §9](05-sources-and-enrichment.md#9-closing-rules)).
3. Find the cause: board token or URL changed, employer moved to another ATS, format change, block or rate limit.
4. If the source blocked us or asked us to stop, keep it paused and treat it as a takedown. Never work around a block.
5. Fix the adapter (with a fresh recorded fixture and a regression test) or the source's config entry, in one PR.
6. Resume it and check that the next run's posting count is in line with the 7-day mean.

### Enrichment budget exhausted

1. New enrichment stops by design and postings show unenriched facts. Students are not blocked.
2. On the admin page, check spend by source and task. A spike usually means a loop or a source that produces a new content version on every fetch.
3. For a loop or a noisy source: pause it, fix the content hash or the enqueue path with a test, and cancel the duplicate jobs.
4. For real growth: ask the treasurer for a higher budget, and change `monthly_budget_dkk` in the config file (by PR) only after approval.
5. Otherwise wait: the budget resets on the 1st and the queue resumes.

### Keycloak down

1. Confirm: sign-in fails and the discovery document at `id.turingcouncil.com` does not load.
2. The public catalogue and public MCP tools keep working, because they never call Keycloak. Signed-in students keep working until their tokens need refreshing.
3. Turn on the "sign-in temporarily unavailable" banner.
4. Tell the Keycloak owners in the council's ops channel. Don't change careers client settings to work around it.
5. After recovery, test a web sign-in and an MCP OAuth connection, then remove the banner.

### Takedown

1. A request arrives through the "Report a problem" link (type: Takedown), the site's contact address or GitHub's private form; all land in `/admin/postings` with the time received ([05 §11](05-sources-and-enrichment.md#11-takedowns)).
2. Hide the posting or company at once; hiding is reversible. Target: within 24 hours of receipt.
3. Add it to the suppression list so the next source run doesn't bring it back.
4. Verify the requester (an employer email domain, or evidence of rights). Keep it hidden while asking; if the request turns out to be abusive, restore the posting and record why.
5. Reply with what was done.
6. If a source owner objects to the whole source: pause it, tell the council, and remove it from the sources config (or change the sanctioned list) only by PR with human approval.

### Data-subject request

1. Point the student to the privacy centre first: export, edit and delete are self-service.
2. Otherwise record the request: date, type, deadline (one month). Verify identity by sign-in or by a reply from the account email.
3. Deletion for someone who can no longer sign in (for example a graduate without their DTU email): the chairperson approves another proof of identity, then an operator runs the "delete account by ID" system action, which deletes without showing any data.
4. Access requests without sign-in: send the export only after the identity check, through a channel the person controls.
5. Restriction or objection: the chairperson decides with the careers team lead; record the reasoning.
6. Reply before the deadline and close the record.

### Security incident

1. Whoever notices posts in the private incident channel and starts a timestamped record. The 72-hour clock runs from when we become aware a breach is likely.
2. Contain: revoke sessions and grants, rotate exposed secrets, stop `cloudflared` or turn on maintenance mode if data is leaking, pause the worker or a source if it is the way in.
3. Preserve evidence: logs, the old volume, image digests.
4. Assess: which data, how many students, encrypted or not, exposed or only possibly accessed.
5. Within 72 hours the chairperson notifies Datatilsynet, unless the breach is unlikely to cause a risk; record the reasoning in the breach log either way.
6. If the risk to students is high, tell them directly and plainly what happened and what they should do.
7. Fix the root cause with a regression test; update the threat model.
8. Write a post-incident note within two weeks: private while sensitive, a public summary once safe.

## Capacity notes

- **Data:** postings in the low thousands live; personal data is a few kilobytes per student. Expect a database under 5 GB in year one, and 30 days of backups in the tens of GB at most. R2 storage cost is then small (per research on 2026-11-28, 10 GB a month is free; verify: https://developers.cloudflare.com/r2/pricing/).
- **Load peaks:** the soft launch at TechConnect and the summer-job season from January to April. Public pages and public MCP results are cacheable at Cloudflare, so one `web` container should carry them. Add replicas before adding services.
- **Worker:** source runs are bound by politeness delays, not CPU. Enrichment is bound by the budget: cost is new posting versions times the price per call.
- **Postgres:** `shared_buffers` at about a quarter of its memory limit; small connection pools (web 10, worker 5).
- **Shared host:** measure for a month after M1 and set the limits from real numbers. When a limit is reached, the "not used yet" table in the [plan README](README.md) says what to add.

## Open questions

D-numbers refer to the [working defaults](../decisions/working-defaults.md). Open questions apply their default until the owner decides.

1. **Decided:** test sign-in uses the council Keycloak's test realm with a testers group, never test users in the production realm, so no student account data lands on test ([04](04-mcp-and-auth.md)).
2. **Decided:** the restore drill runs as a job in the production stack on council infrastructure, never on GitHub-hosted runners, plus a yearly drill on a second council machine (D28).
3. **Open:** test and production on the same host? — **Default adopted until decided:** yes, with test at half the limits, until a month of metrics shows the headroom — **Owner:** council
4. **Decided:** RPO ≤ 15 minutes and RTO ≤ 4 hours (NFR-07); revisit after the first drills.
5. **Open:** R2 bucket lock. — **Default adopted until decided:** a 7-day lock on the backup bucket if R2 supports it for this use; otherwise rely on scoped tokens — **Owner:** lead
6. **Open:** alert channel and on-call (also [02, open questions](02-architecture.md#open-questions)). — **Default adopted until decided:** a private council channel plus email to the operators through a role address (`OPS_ALERT_EMAIL`), best effort, with slower response announced during exam periods — **Owner:** council
7. **Open:** which uptime service? — **Default adopted until decided:** a free off-host service that checks every minute (OPS-10) — **Owner:** careers team
8. **Open:** release tags. — **Default adopted until decided:** semantic versions `vX.Y.Z`, with `v1.0.0` at the M3 launch — **Owner:** lead
