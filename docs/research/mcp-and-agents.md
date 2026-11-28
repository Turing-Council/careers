# MCP and AI agents

Condensed research behind [ADR-003](../decisions/003-council-keycloak-dtu-only-at-launch.md), [ADR-007](../decisions/007-one-mcp-endpoint-mixed-auth.md) and [04-mcp-and-auth.md](../plan/04-mcp-and-auth.md). **Every fact is as of 2026-11-28.** Vendor docs change often: re-check the source before relying on a detail, and in any case at each milestone start.

## What this means for Turing Careers

- Build on **2025-11-25** (what clients use today) and add **2026-07-28** as soon as the SDK and clients support it (ADR-011 spike).
- **One endpoint with lazy/mixed auth** is a documented pattern in both Claude and ChatGPT, but they trigger sign-in differently: Claude needs an HTTP `401`; ChatGPT reads a challenge inside a tool error.
- **CIMD is the right registration default**, but Keycloak's support is experimental and Keycloak rejects ChatGPT's metadata document. ChatGPT sign-in is the biggest auth risk.
- **Per-IP rate limits fail** for hosted clients: all Claude traffic shares one range.
- **ChatGPT personal plans** may not allow write tools at all; Claude's free plan allows one custom connector.
- Job-search MCP servers exist (Indeed, Himalayas, Dice, others). None covers DTU, Danish-language requirements or Danish student work rules.

---

## 1. MCP specification versions

| Version | What changed that matters here | Source |
|---|---|---|
| 2024-11-05 | First version. HTTP+SSE transport, no authorisation section. | https://modelcontextprotocol.io/specification/2024-11-05 |
| 2025-03-26 | OAuth 2.1 authorisation framework; Streamable HTTP replaces HTTP+SSE; tool annotations (read-only, destructive). | https://modelcontextprotocol.io/specification/2025-03-26/changelog |
| 2025-06-18 | MCP servers are OAuth resource servers found through protected-resource metadata; clients must send RFC 8707 resource indicators; structured tool output; elicitation; `MCP-Protocol-Version` header required on HTTP; JSON-RPC batching removed. | https://modelcontextprotocol.io/specification/2025-06-18/changelog |
| 2025-11-25 | Client ID metadata documents as the recommended registration (SEP-991); incremental scope consent through `WWW-Authenticate` (SEP-835); OIDC Discovery for authorisation servers; protected-resource metadata discovery aligned with RFC 9728 (header optional, `.well-known` fallback); invalid `Origin` must get `403`; experimental tasks; URL-mode elicitation. | https://modelcontextprotocol.io/specification/2025-11-25/changelog |
| **2026-07-28** (current) | Stateless: no `initialize` handshake, no `Mcp-Session-Id`, no GET stream; version and client capabilities in every request's `_meta`; servers must implement `server/discover`. POSTs must carry `MCP-Protocol-Version`, `Mcp-Method` and `Mcp-Name`, checked against the body (`400`, error `-32020`). Results of list calls carry `ttlMs` and `cacheScope` (`public`/`private`). Multi round-trip requests replace server-initiated requests. Authorisation servers should send RFC 9207 `iss`. **Dynamic client registration deprecated** in favour of CIMD (kept for backwards compatibility). Roots, Sampling and Logging deprecated. Deprecations have a twelve-month minimum window. | https://modelcontextprotocol.io/specification/2026-07-28/changelog |

Backwards compatibility for a server that supports only 2026-07-28: answer `GET`/`DELETE` with `405`, ignore `Mcp-Session-Id` and `Last-Event-ID`. A server that must serve older clients implements the older revision's behaviour as well. Source: https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http

**Client rollout.** Anthropic announced on 28 July 2026 that 2026-07-28 support is "rolling out across Claude products soon", without dates; Claude's connector docs still link the 2025-11-25 authorisation spec. Sources: https://claude.com/blog/bringing-mcp-2026-07-28-to-claude, https://claude.com/docs/connectors/building/authentication

## 2. Authorisation building blocks

| Standard | Role in MCP | Source |
|---|---|---|
| OAuth 2.1 with PKCE S256 | Authorisation code flow for user-facing clients; authorisation servers must advertise `S256`. | https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization |
| RFC 9728 Protected Resource Metadata | The MCP server publishes `resource`, `authorization_servers`, `scopes_supported`; clients find it from the `resource_metadata` parameter of a `401` challenge or at `/.well-known/oauth-protected-resource[/path]`. | https://www.rfc-editor.org/rfc/rfc9728 |
| RFC 8414 / OIDC Discovery | Authorisation-server metadata; clients accept either. | https://www.rfc-editor.org/rfc/rfc8414 |
| RFC 8707 Resource Indicators | Clients send `resource=<MCP URL>`; the server must check the token was issued for it (audience). | https://www.rfc-editor.org/rfc/rfc8707 |
| RFC 9207 `iss` | Mix-up protection; clients validate a present `iss`. | https://modelcontextprotocol.io/specification/2026-07-28/changelog |
| Step-up | `403` with `error="insufficient_scope"` and the needed scopes; clients re-authorise. | https://claude.com/docs/connectors/building/lazy-authentication |

The MCP authorisation spec also forbids tokens in query strings and token passthrough to other services. Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization

## 3. Client registration: CIMD vs DCR

| | Client ID metadata document (CIMD) | Dynamic client registration (DCR, RFC 7591) |
|---|---|---|
| How it works | `client_id` is an HTTPS URL; the authorisation server fetches the JSON document and checks `redirect_uris`. | The client calls `registration_endpoint` and gets a new client ID. |
| MCP status | Recommended since 2025-11-25; preferred in 2026-07-28. | Optional; deprecated in 2026-07-28. |
| Client sprawl | None: one document per client product. | Claude registers a **new client on every fresh connection**. |
| Trust signal | The URL host identifies the client; show it on consent instead of the self-asserted name. | Self-asserted metadata only. |
| Sources | https://modelcontextprotocol.io/seps/991-enable-url-based-client-registration-using-oauth-c, https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/ | https://www.rfc-editor.org/rfc/rfc7591, https://claude.com/docs/connectors/building/authentication |

### Keycloak support

Source for this section: https://www.keycloak.org/securing-apps/mcp-authz-server (docs versions 26.6 to 26.8 and nightly).

| Feature | Status | How |
|---|---|---|
| MCP authorisation 2025-03-26 | Supported | |
| MCP authorisation 2025-06-18, 2025-11-25, 2026-07-28 | Experimental | |
| CIMD | Experimental | `--features=cimd`; client policy with a `client-id-uri` condition and a `client-id-metadata-document` executor (trusted domains, same-domain restriction, resource-indicator allow list) |
| Resource indicators (RFC 8707) | Experimental | `--features=resource-indicators`; the resource client's `resource_url` attribute; `aud` then holds only the requested resource; unknown resource → `invalid_target` |
| DCR | Supported | Anonymous registration needs trusted hosts (the IP sending the request), allowed client scopes and web origins |
| RFC 9207 `iss` | Supported | |
| Without resource indicators | Supported | Optional client scopes with an audience mapper adding the MCP URL |

Client-specific findings in the same Keycloak guide:

- **Claude Code** uses loopback redirects; "restrict same domain" must be off; trusted domains `claude.ai`, `localhost`, `127.0.0.1`.
- **Claude Desktop** uses `https://claude.ai/api/mcp/auth_callback`; needs "accept public client with confidential-only grant types" on; cannot use the JWT authorisation grant with Keycloak.
- Separate Claude Code and Claude Desktop profiles reject each other; use one profile.
- **ChatGPT:** "Keycloak does not support OpenID Connect Relying Party Metadata Choices 1.0. Therefore, Keycloak rejects ChatGPT's Client ID Metadata Document." A custom executor is the suggested workaround.
- Metadata fetch limits: 300 s minimum and 259,200 s maximum cache, 5,000 bytes maximum document.

Community write-ups report that Keycloak's CIMD handles only the persistent-client case and has no GA timeline (per research on 2026-11-28; verify): https://skycloak.io/blog/keycloak-cimd-mcp-authorization/

## 4. Claude connectors

Sources: https://claude.com/docs/connectors/building/authentication, https://claude.com/docs/connectors/building/lazy-authentication

- **Surfaces:** one auth stack behind claude.ai, Desktop, mobile, Claude Code and Cowork.
- **Auth types:** `none`, `oauth_dcr`, `oauth_cimd`, `oauth_anthropic_creds` (pre-registered client for directory listings), `custom_connection`, `static_headers` (beta). No `client_credentials` grant.
- **CIMD is used only if** the authorisation-server metadata has `client_id_metadata_document_supported: true` **and** `"none"` in `token_endpoint_auth_methods_supported`; otherwise Claude falls back to DCR.
- **Redirects:** hosted apps `https://claude.ai/api/mcp/auth_callback`; Claude Code a loopback redirect on any port, for both `localhost` and `127.0.0.1` (port-agnostic match required).
- **Discovery:** a `401` with `WWW-Authenticate: Bearer resource_metadata="…"` is required; Claude ignores `WWW-Authenticate` on a `200`. `resource` must equal the URL the user entered. Only the first `authorization_servers` entry is used. Discovery is cached for about five minutes, globally per URL.
- **Scopes:** taken from the `scope` parameter of the `401`, else `scopes_supported`; `offline_access` is appended if the authorisation server lists it.
- **Timeouts:** 10 s for discovery, registration and token endpoints; 30 s for refresh.
- **Refresh:** reactive on `401` and up to five minutes before expiry; refresh tokens must be rotated for public clients; a dead refresh token must return `invalid_grant`. Token endpoint must accept `application/x-www-form-urlencoded`.
- **Consent screen:** show the redirect URI's host, with an extra warning for loopback-only redirects (MCP spec requirement quoted by Claude's docs).
- **Lazy (mixed) auth:** `initialize`, `tools/list` and public tools work without sign-in. A protected call must fail with HTTP `401` **before the MCP SDK runs**; a `200` with `isError: true` shows text, not a sign-in prompt. Claude then shows an inline **Connect** card, runs OAuth and retries the same call. Step-up with `403 insufficient_scope`; list every scope still needed.
- **Plan limit:** the Free plan allows one custom connector. Source: https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp (per research on 2026-11-28; verify)

## 5. ChatGPT

Sources: https://developers.openai.com/apps-sdk/build/auth, https://developers.openai.com/api/docs/guides/developer-mode, https://help.openai.com/en/articles/12584461

- **Plans:** "Full MCP is only available to Business and Enterprise/Edu users, currently"; Pro can connect custom MCP servers with read/fetch permissions only. Free and Plus are not mentioned (help article updated in late November 2026). Third-party reports conflict; treat personal plans as read-only at best.
- **Auth modes:** OAuth, none, or mixed. In mixed mode `initialize` and `tools/list` need no auth, and each tool declares `securitySchemes` (`noauth`, `oauth2` with scopes, or both). Tokens must still be verified on every call.
- **Triggering sign-in:** a tool error result whose `_meta["mcp/www_authenticate"]` carries a Bearer challenge with `resource_metadata`, `error` and `error_description`, together with protected-resource metadata and `securitySchemes`.
- **Registration:** static OAuth credentials if configured; otherwise CIMD is prioritised when the authorisation server supports it; DCR when configured. The app creator, not the end user, appears to choose.
- **Authorisation-server metadata it reads:** `code_challenge_methods_supported` must include `S256`; `client_id_metadata_document_supported`; `token_endpoint_auth_methods_supported`; `registration_endpoint`; `scopes_supported`; `authorization_response_iss_parameter_supported` only if every response carries `iss`.
- **Redirects:** `https://chatgpt.com/connector_platform_oauth_redirect` when issuer identification requirements are met, otherwise `https://chatgpt.com/connector/oauth/{callback_id}`; allow-list the exact URI shown in the connector settings.
- **Resource:** sent on authorise and token requests; the authorisation server should put it in `aud`.
- **Write confirmation:** write tools need user confirmation by default; tools without `readOnlyHint` count as writes. Users can remember a decision for one conversation.
- **Transports:** SSE and Streamable HTTP.
- **Client identity:** ChatGPT presents an OpenAI-managed mTLS client certificate (SAN `mtls.prod.connectors.openai.com`) and publishes egress IP ranges.
- **Keycloak:** rejects ChatGPT's CIMD (section 3).

## 6. Shared IP ranges and rate limiting

- All of Anthropic's outbound traffic to MCP servers comes from a single published IP range (see the list linked here). Source: https://claude.com/docs/connectors/building/authentication, list at https://platform.claude.com/docs/en/api/ip-addresses
- OpenAI publishes ChatGPT's egress ranges for allow-listing. Source: https://developers.openai.com/apps-sdk/build/auth
- Consequence: a per-IP limit puts every Claude (or ChatGPT) user in one bucket. Limit by OAuth subject and client after token checks; keep IP and request-shape limits at the edge. Source: https://aws.amazon.com/blogs/networking-and-content-delivery/protect-mcp-endpoints-at-the-edge-with-amazon-cloudfront-and-aws-waf/
- The authorisation server's discovery and token endpoints are called from the same egress range, so a WAF or bot challenge in front of the identity provider can break sign-in even when the MCP server works. Source: https://claude.com/docs/connectors/building/authentication
- Reference numbers: MongoDB's remote MCP server allows 2,000 requests/min per IP and 500/min per user. Source: https://www.mongodb.com/docs/mcp-server/remote-mcp/rate-limits/ (per research on 2026-11-28; verify)
- Return `429` with `Retry-After`; keep public tools free of model calls so anonymous traffic cannot create AI cost. Source: https://zuplo.com/blog/never-ship-mcp-server-without-rate-limit (per research on 2026-11-28; verify)

## 7. Existing job-search MCP servers

| Server | What it offers | Auth | Relevance | Source |
|---|---|---|---|---|
| Indeed MCP (beta, docs updated 18 Nov 2026) | Job search, job detail, get résumé, company data. Remote Streamable HTTP; Claude.ai and Claude Desktop only. | Indeed account | Small tool surface; no Danish student facets | https://docs.indeed.com/mcp |
| Himalayas | Public tools without login (job and company search, salary data); OAuth 2.1 + PKCE for job-seeker tools (profile editing, saved jobs, tracker with statuses) and employer tools. Works with Claude, ChatGPT and other clients. | Mixed: public + OAuth | The same public/personal split as ours; it lets agents edit the profile, which we do not | https://himalayas.app/mcp |
| Dice MCP (launched 12 Jan 2026) | Tech-job search with filters (location radius, workplace type, visa sponsorship), recurring searches, résumé comparison. Claude, ChatGPT, Gemini. | Not stated | US tech focus | https://www.dice.com/career-advice/dice-launches-mcp-server-for-ai-powered-job-search |
| FoundRole, JobDataLake, Jobicy and similar | Community remote-job servers; several unreviewed or with low maintenance signals. | Varies | Onboarding docs per client worth copying | https://mcpservers.org/servers/foundrole/jobs-mcp-proxy, https://mcpservers.org/servers/jobicy-com-jobs-rss-feed |

No server found covers DTU-specific postings, "Danish required" as a reliable filter, or the Danish rules on student working hours. Sources: the table above and https://enterprisedna.co/directories/mcp/jobicy-remote-jobs-mcp-server (per research on 2026-11-28; verify).

## 8. Not verified or open

- How ChatGPT behaves when CIMD is advertised but rejected (does it fall back to DCR?). Needs the auth spike.
- Exact shape and client signal for ChatGPT's `_meta["mcp/www_authenticate"]` versus Claude's `401` on the same endpoint.
- Whether Keycloak's consent page can show the CIMD host and redirect host, and whether the `consent-required` client-policy executor applies to CIMD clients.
- Whether Keycloak shows only newly requested scopes on step-up consent.
- ChatGPT Free and Plus eligibility for custom MCP servers.
- Which MCP TypeScript SDK release negotiates both 2025-11-25 and 2026-07-28 (ADR-011 spike).
