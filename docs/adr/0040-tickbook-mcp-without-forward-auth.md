# ADR 0040: tickbook's MCP endpoint public without forward-auth, for AI clients with scoped tokens

- Status: Accepted (2026-12-05)
- Date: 2026-12-05
- Deployment status: `/mcp` routed without forward-auth with tickbook 1.1.0 (2026-12-05); the OAuth
  paths `/oauth/register`, `/oauth/token` and `/.well-known/oauth-*` joined the same route with
  tickbook 1.2.0 (2026-12-05); `/oauth/authorize` stays behind forward-auth
- Touches: the public boundary (a new route with `forward_auth: false`) and AI access to household
  data (the AI agent boundary)

## Context

tickbook (HI-92) is the household book on `tickbook.jkandler.de`, behind
Authelia forward-auth on the whole host; the app takes the user from the
`Remote-User` header. Julian wants AI assistants to use it: ask what is
still open, tick entries off ("rent arrived"), look at net worth. tickbook
1.1 serves an MCP server at `/mcp` for that (HI-94, design in tickbook's
`docs/design.md`, "API tokens and MCP").

MCP clients can't pass forward-auth: Claude Code sends a bearer token,
claude.ai and the Claude apps connect from Anthropic's servers and sign in
with OAuth. So `/mcp` needs its own route.

- **No MCP**: no new exposure; the feature isn't usable.
- **MCP only from the LAN or VPN** (an IP allowlist like `argo-platform`):
  Claude Code at home would work, claude.ai and the phone app never, since
  they connect from Anthropic's network.
- **A local stdio bridge on the laptop** that talks to tickbook through
  Authelia: no public route, but it needs an Authelia session or a second
  credential on the laptop, and still no claude.ai or phone.
- **`/mcp` public, authenticated by tickbook's own tokens** (chosen).

## Decision

- **Two routes** on `tickbook.jkandler.de`, like Vikunja's (ADR 0039):
  `Path(/mcp)` without forward-auth, at a higher priority; everything else
  behind forward-auth as before. With tickbook 1.2 the exception grows by
  the OAuth endpoints that clients reach without a browser session:
  `/oauth/register`, `/oauth/token` and `/.well-known/oauth-*`. The consent
  page `/oauth/authorize` stays behind forward-auth, so granting access
  always takes an Authelia login with two-factor. Rate limit and body limit
  on both routes.
- **Bearer tokens only on `/mcp`.** tickbook ignores the `Remote-User`
  header there, so the missing forward-auth can't be used to claim a user;
  and the UI accepts no bearer token. Both are covered by tickbook's tests.
- **Scoped, per-user tokens**, created only in the UI behind Authelia:
  an access level per area (months: read, tick off, or read and write;
  defaults and accounts: read, or read and write), an expiry, editable,
  regenerable, revocable, the day of last use shown. 256-bit secrets,
  stored as SHA-256 only. No tool deletes anything or touches settings or
  tokens.
- **Claude Code on k3s (ADR 0038) gets no token.** Its egress would reach
  the public route, so giving it one needs an amendment to ADR 0038.
- **Data leaving the house:** with claude.ai, the Claude apps or Claude
  Code, what a tool returns (entries, amounts, balances) goes to Anthropic
  as part of the conversation. That is accepted per token: Julian decides
  which client gets which token, and read-only is the default.
- NetworkPolicy, storage and backup stay as they are: in only from
  Traefik, no egress.

## Threat review

| Threat | Bound |
| --- | --- |
| Flaw in tickbook's MCP or OAuth code, reachable from the internet | Accepted. One small Python app on the official MCP SDK, tested; a Pod takeover reaches only the household book (no egress, no Secrets mounted). The rest of the app stays behind forward-auth. |
| Guessing or brute-forcing a token | 256-bit random secrets; Traefik's rate limit per client. |
| A forged `Remote-User` header on `/mcp` | Ignored there by design and by test. |
| A leaked token | Scoped and expiring; revoke or regenerate in the UI; last use visible. No deletes possible. |
| Prompt injection through entry names or notes | Only Julian writes them; the tools treat them as data and say so in the server instructions; read-only tokens can't act on an injected instruction. |
| Household data at Anthropic | Accepted per token, as above; nothing is sent unless a client with a token asks. |

## Consequences

- One more public path; tickbook's MCP and OAuth code joins the internet-facing surface.
- `security-invariants`: the `forward_auth: false` list gains tickbook's `/mcp` (and the OAuth paths with 1.2); the AI agent boundary notes that outside AI clients reach household data only through these scoped tokens.
- Rollback: remove the `tickbook-mcp` route; the app and its tokens keep working behind forward-auth, unused.
