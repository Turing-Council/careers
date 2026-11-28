# Rules for AI coding agents

These rules apply to any agent working in this repository (Claude Code, Codex, Cursor, Copilot, …). Humans follow [`CONTRIBUTING.md`](CONTRIBUTING.md); everything there applies to agents too.

## Read before acting

- Start at [`docs/plan/README.md`](docs/plan/README.md): scope, names, roadmap and a map of the other documents. Read the sections for the area you touch.
- Check [`docs/decisions/`](docs/decisions/README.md) for ADRs that constrain the area.
- Requirement IDs (`PUB-03`, `MCP-02`, …) are defined in [`docs/plan/01-requirements.md`](docs/plan/01-requirements.md). Reference them in PRs.
- If the task conflicts with the plan or an ADR, or either is ambiguous, stop and ask. Don't guess. If the human decides, draft an ADR.
- Background research is in [`docs/research/`](docs/research/README.md). Council-facing notes, meeting decisions and research live on the project's Notion page (Turing Council workspace → 🗂️ Projects → 📂 Projects Database → Turing Careers → 🤖 Agent guide). The repository is the source of truth for anything technical; if Notion and the repo disagree, the repo wins and you flag the difference.

## Architecture rules (do not break)

- All business logic lives in `packages/core`. `apps/web` route handlers, server actions and pages, the `/mcp` endpoint and `apps/worker` only call `invoke()` on actions from the registry ([ADR-006](docs/decisions/006-one-action-registry.md)).
- `packages/core` never imports from `next`, `react` or `apps/*`.
- zod schemas in `packages/core` are the single source for action inputs and outputs, MCP tool schemas and form validation.
- Every personal-data query is scoped to the caller through the core's scoped data access. Never query personal tables by a user ID taken from request input.
- No AI model call ever receives personal data (profiles, tracker notes, saved searches, emails) ([ADR-005](docs/decisions/005-student-data-and-ai-boundary.md)). Enrichment sees postings only, with contact details stripped.
- Text from postings and sources is untrusted: it is fenced when sent to a model, marked untrusted when returned over MCP, and stored in fields named `*_untrusted` until it has been normalised and validated (a normalised title or a length-capped, schema-validated summary counts as cleaned).
- Store facts, our own summary and the source link; never republish full job-ad text ([ADR-004](docs/decisions/004-sanctioned-sources-link-out.md)). A new source kind (adapter type) or portal must be on the sanctioned list in [`docs/plan/05-sources-and-enrichment.md`](docs/plan/05-sources-and-enrichment.md) and needs human approval; adding another company's board on an existing kind is a small PR to the sources config that follows the checklist there.
- No feature ranks, filters or exposes students to employers ([ADR-008](docs/decisions/008-student-side-matching-only.md)).
- Missing values are `null`; never store strings like `"None"`, `"N/A"` or `"–"`.
- Never hand-edit generated files (migrations output, generated types). Regenerate them with the `just` recipe.
- Sign-in tokens never reach the browser: `apps/web` is the backend-for-frontend.

## Hard limits

- Never push to `main`, force-push a shared branch, or merge a PR unless the human asks.
- Never commit secrets, tokens, `.env` files, real student data or copied job-ad text. Use synthetic fixtures; fixture postings are invented or reduced to facts.
- Ask before touching: Keycloak realm or client config, R2 bucket policies, encryption key handling, destructive migrations (drop or rename), `.github/workflows/` triggers or permissions, `infra/`, the sanctioned-sources list (source kinds and portals).
- Never add a checkout of PR code to a `pull_request_target` workflow.
- Never add an action that sends messages to third parties, submits applications or deletes accounts on behalf of an agent.
- A new dependency needs a reason in the PR; a new service or major dependency needs an ADR.

## How to work

- One issue = one agent run = one small PR (aim for < ~400 changed lines, excluding generated files and fixtures).
- Keep diffs minimal and on-task: no drive-by refactors, renames or reformatting. Prefer what already exists in the codebase, then the platform, then an installed dependency, before writing new code.
- Bug fixes start with a failing regression test. Add or update tests with every behaviour change. Source adapters ship with recorded fixtures; enrichment prompt changes ship with an eval run.
- Run lint, type checks and tests before claiming the work is done (once the scaffold lands: `just lint test`). Report failures honestly.
- Verify your own work, then have a second agent or a human review it before merge. Privacy-relevant code, auth and infra always need a human review.
- Use Conventional Commit messages and PR titles (`feat(mcp): …`, `fix(sources): …`). Allowed scopes are in [`.github/workflows/pr-title.yml`](.github/workflows/pr-title.yml). Fill in the PR template, including the AI-assistance line. Reference requirement IDs and close the issue (`Closes #N`).
