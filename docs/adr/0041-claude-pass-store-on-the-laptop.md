# ADR 0041: A separate password store for Claude Code's tokens on the laptop

- Status: Accepted (2026-12-05)
- Date: 2026-12-05
- Deployment status: live on the laptop (2026-12-05): `claude-pass` holds `vikunja/claude-laptop`
  and `tickbook/claude-laptop`; Claude Code's MCP servers read them through `claude-mcp-headers`
- Touches: secrets and state (where cataloged credentials outside Secrets Manager live, and how
  they are protected at rest)

## Context

Claude Code on the laptop reaches Vikunja (ADR 0038, Vikunja amendment)
and tickbook (ADR 0040) with its own scoped API tokens. The Vikunja token
was in the operator's `pass` store and read by a `headersHelper` when a
session starts; the tickbook token sat in plain text in `~/.claude.json`.

`pass` decrypts with the operator's GPG key, whose passphrase gpg-agent
caches for 10 minutes. So almost every new Claude Code session asked for
the passphrase, and when the prompt timed out the MCP server failed to
connect. Each such prompt also unlocks the whole store, the critical
credentials included, for the cache window, while Claude Code runs under
the same user.

- **Longer gpg-agent cache**: fewer prompts, but every `pass` entry stays
  unlocked for hours.
- **Token cached in `$XDG_RUNTIME_DIR` after one prompt per boot**: one
  prompt per login, the main store still unlocked for it.
- **GNOME Keyring through `secret-tool`**: unlocked at login, but a second
  store for one kind of secret, and a new package.
- **A separate `pass` store with its own passphrase-less key**: no prompt
  at all, and Claude Code never needs the main store.

## Decision

A separate store for Claude Code's own tokens:

- **Store and key:** `~/.password-store-claude`, encrypted to a key without
  passphrase in its own keyring `~/.gnupg-claude`. The operator's store,
  key and gpg-agent are untouched.
- **Access:** `~/.local/bin/claude-pass` runs `pass` against it;
  `~/.local/bin/claude-mcp-headers <service>` turns
  `<service>/claude-laptop` into the `Authorization` header and is the
  `headersHelper` of both MCP servers. Scripts that use the laptop's
  Vikunja token (k3s-apps' `rotate-vikunja-api-token.sh laptop`,
  secrets-manager's `sync-rotation-to-vikunja.sh`) use `claude-pass` too.
- **Only Claude Code's scoped tokens go in**, each cataloged in
  secrets-manager's `runbooks/outside-secrets-manager.md` (storage class
  `claude-pass`). Nothing an operator logs in with, nothing with delete or
  admin rights.
- **Guardrail for the main store:** Claude Code's user settings deny
  `pass`, `gpg` and reads of `~/.password-store` and `~/.gnupg`.
- **Backup:** both directories join the laptop's restic backup next to
  `pass` and `~/.gnupg` (dotfiles). They need no offline copy: every token
  in them can be minted again.

## Threat review

| Threat | Bound |
| --- | --- |
| A process under the operator's user reads `claude-pass` | It can, without any prompt. It gets only the tokens Claude Code already uses, within their scopes (no delete in Vikunja or tickbook) and until they expire (90 days) or are revoked. |
| Claude Code reads the main store | Not needed any more, so the store is rarely unlocked. Deny rules refuse the direct paths; they are not a hard boundary, since the user is shared. A separate Unix user for Claude Code would be one, judged not worth it here. |
| A copy of the store leaks (backup, lost disk) | Encrypted to its key; the key is in the same backup, so this protects only copies without `~/.gnupg-claude`. The backup itself is encrypted (restic) and the disk is LUKS. |
| Token in plain text in Claude Code's config | Gone: `~/.claude.json` names only the helper. The tickbook token that sat there is rotated (HI-96). |

## Consequences

- No GPG prompt when Claude Code starts; the MCP servers connect at once.
- At-rest protection of these two tokens drops from the operator's
  passphrase to file permissions; accepted for narrowly scoped,
  expiring tokens.
- A new Claude token goes into `claude-pass` and the catalog, never into
  `pass` or `~/.claude.json`.
