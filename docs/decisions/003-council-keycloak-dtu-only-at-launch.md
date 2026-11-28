# ADR-003: Council Keycloak for sign-in; DTU accounts only at launch

- **Status:** Accepted
- **Date:** 2026-11-28
- **Related Issue / Requirement:** AUTH requirements, MCP requirements

## Context

The council chose one Keycloak at `id.turingcouncil.com` as the identity broker for all its projects ([study ADR-003](https://github.com/Turing-Council/study/blob/main/docs/decisions/003-keycloak-identity-broker.md)). Turing Careers needs student sign-in for the personal section and an OAuth authorisation server for AI agents.

## Decision

Use the council realm. Clients: `careers-web` (confidential, authorisation code + PKCE, backend-for-frontend; tokens stay server-side) and `careers-mcp` (the Keycloak client that represents the MCP resource; access tokens carry the canonical MCP URL as audience, via resource indicators). Admins are the `careers-admin` group. At launch only DTU accounts (students and staff) can sign in: DTU email self-registration with verification (`dtu.dk`, which includes student `s######@dtu.dk` addresses; `student.dtu.dk` only if DTU still issues it), then DTU's own login (Entra ID or WAYF) behind Keycloak when DTU approves it. Store the Keycloak `sub`, email and display name; never the student number or CPR. Tests use a mock OIDC issuer. Until the council Keycloak is live, the admin area sits behind Cloudflare Access with one-time PIN on the council's Cloudflare account.

## Alternatives Considered

- **App-local auth (Better Auth / Auth.js with magic links):** no dependency on Turing Study's timeline, but a second login for students and a second OAuth server for agents.
- **Cloudflare Access:** free only up to 50 users and not an OAuth server for MCP clients.

## Consequences

The personal section (M2) depends on the council Keycloak going live. Student email addresses stop working after graduation, so account recovery and alumni access need a decision before graduates use it. Keycloak MCP-related features (client ID metadata documents, resource indicators) are re-tested on every Keycloak upgrade.

## Revisit Trigger

The council Keycloak is not live by 1 March 2027, or graduates and other universities become a target audience.
