# ADR-007: One MCP endpoint; public tools anonymous, personal tools after OAuth

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** MCP and AUTH requirements

## Context

Students should be able to add Turing Careers to Claude or ChatGPT in one step. Claude's free plan allows a single custom connector, and both Claude and ChatGPT document servers that mix anonymous and authenticated tools on one URL. The MCP specification revised its transport and authorisation in 2026; clients still use the 2025-11-25 version. Details: [research/mcp-and-agents.md](../research/mcp-and-agents.md).

## Decision

One endpoint, `https://careers.turingcouncil.com/mcp`, over Streamable HTTP, supporting the protocol versions current clients use (pinned in the M0 spike). Public tools need no token, call no AI model and return capped, cached results. Personal tools need an OAuth access token from the council Keycloak whose audience is the canonical MCP URL (Keycloak client `careers-mcp`); called without one they answer with the authorisation challenge each client expects (an HTTP 401 with `WWW-Authenticate` pointing to the protected-resource metadata, or the in-result challenge ChatGPT documents), so clients start the login. The exact signals are pinned in the ADR-011 spike. Rate limits apply per grant for personal tools and per client plus globally for public tools, never only per IP, since hosted clients share IP ranges. Posting text returned to agents is marked as untrusted content.

## Alternatives Considered

- **Two endpoints (public and personal):** clearer separation, but students on Claude's free plan could add only one.
- **Everything behind login:** simpler security, but loses the no-sign-up promise for agents.

## Consequences

Tool listings must make it clear which tools need sign-in. Per research on 2026-11-28, ChatGPT allows write tools only on business and education plans, and Keycloak's MCP features are experimental, so the personal tools may reach Claude users first; see [04-mcp-and-auth.md](../plan/04-mcp-and-auth.md). Every personal tool is tested for the unauthenticated challenge. Protocol upgrades are tracked as issues.

## Revisit Trigger

Major clients stop supporting mixed authentication, or abuse of public tools outgrows per-client limits.
