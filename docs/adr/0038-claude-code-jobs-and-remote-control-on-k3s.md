# ADR 0038: Claude Code on k3s: scheduled vault jobs and Remote Control from the phone

- Status: Accepted (2026-12-03, with the write amendment); Vikunja,
  property search and task digest amendments Accepted 2026-12-08
- Date: 2026-12-02
- Deployment status: Remote Control live since 2026-12-03 (k3s-apps#261,
  #263), refusal tests passed from the phone; first job (weekly review,
  k3s-apps#265) live since 2026-12-03, limited to `00-inbox/claude/`
  (tracker #85)
- Touches: the AI agent boundary (no agent live since 2026-11-16,
  [decisions](../decisions.md#open-webui-and-home_agent-retired)), the
  Nextcloud boundary, cloud egress, secrets (ADR 0030)

## Context

Julian wants two things on the homeserver, both billed to his Claude
subscription rather than a pay-per-token API key:

1. **Scheduled jobs** that work on his Obsidian vault while the laptop is
   off.
2. **Phone access**: send a request from the Claude app (for example
   "what do my notes say about X") and have it answered from the vault.

The vault syncs through Nextcloud and is not a git repo. That rules out
Claude's cloud scheduling, which only sees git repos. Open WebUI or
another self-hosted chat frontend would need an API key, or a grey-area
wrapper around the subscription, and a chat UI behind a public route,
which is exactly what was retired on 2026-11-16. A custom MCP connector
in the Claude app would let Anthropic's cloud call into a public endpoint
in front of Nextcloud content.

Claude Code covers both needs with official clients: `claude -p` for
unattended runs and **Remote Control** (`claude remote-control`), which
keeps a session on the host and shows it in the Claude app. Its
connection goes out from the host, so it needs no inbound route.

Findings from the laptop spikes (CLI 2.1.312, tracker #85):

- A `claude setup-token` token is **inference-only**. `claude -p` works
  with it, but Remote Control refuses it and needs a **full account
  login** (`claude auth login`).
- An empty config dir is not a clean slate. With a full login the
  session also gets the account's claude.ai connectors (here: Claude
  Docs) and Remote Control's own MCP server `claude-code-remote`, which
  can create cloud sessions and scheduled tasks, register webhooks and
  request more folders on the host. It also gets built-in tools with
  outward effect (artifacts, push, messages).
- Permission deny rules hold for all of them, including server-wide
  rules for MCP servers and claude.ai connectors. With the deny list
  below, a phone session could only read and search. Requests to write,
  run shell commands, publish an artifact, use Claude Docs or request
  another folder were refused, and so was a prompt-injection note that
  asked for a file and a `curl`.

## Decision

A k3s app with two workloads. The agent never holds a Nextcloud
credential and never gets a shell.

### Placement

- Its own namespace, managed like every app (`k3s-apps`, apps Argo CD,
  ESO with its own `k3s-eso-<namespace>` role). It runs on the existing
  nodes, but never on `k3s-node-2` (runner) or `k3s-node-3`
  (Minecraft).
- PodSecurity `restricted`, `automountServiceAccountToken: false`, no
  Service, no ingress route.
- **NetworkPolicy**: no ingress at all. Egress is DNS and HTTPS to
  public addresses for the `claude` containers (Anthropic). The sync
  containers may additionally reach `nextcloud-svc`, and the `nextcloud`
  NetworkPolicy admits them by name, like `sankey-export`. No LAN, no
  other cluster services.
- A host Ansible role or a separate VM were considered. Both would reach
  Nextcloud through the public route (an exception to the Nextcloud
  boundary) and give up ESO, Argo CD and pod isolation. A VM's stronger
  isolation is available later as a dedicated k3s node (see
  Extensions).

### Vault access: sync container plus files

Each workload has a sync container that runs `nextcloudcmd` over
WebDAV against `nextcloud-svc` and keeps a copy of the vault on the
workload's volume. Only the sync container mounts the Nextcloud app
password; the `claude` container sees files and nothing else.

- Nextcloud account `claude-jobs`, non-admin. Its app password is
  generated with `occ` and is not pre-provisioned in a secret store
  (Nextcloud boundary).
- Julian shares folders with it by hand: **read-only**, plus
  **`Inbox/Claude` writable**. Nextcloud enforces this server-side, so a
  change outside `Inbox/Claude` never reaches the vault, whatever the
  agent or the sync container do.

### Jobs workload (CronJob)

- `claude -p` with the `setup-token` token, from Secrets Manager through
  ESO, mounted as a file and read into the process environment only by
  the entrypoint. `ANTHROPIC_API_KEY` is never set; the entrypoint fails
  if it is.
- Tools: `Read Glob Grep`, plus `Edit Write` limited to `Inbox/Claude/**`.
- Each job's rules live in a `CLAUDE.md` in its working directory, not in
  long prompts in the CronJob.
- Sync runs before and after the agent step, in both directions.
  Concurrent edits on the laptop end up as Nextcloud conflict copies; jobs
  write new files rather than rewriting existing notes.
- Pausing: `suspend: true` in Git.

### Remote workload (Deployment, one replica)

- `claude remote-control` in the vault copy, **read-only**: `Read Glob
  Grep`.
- Sync runs one way only (Nextcloud to volume), every few minutes.
- **Full account login**, created once by Julian with `claude auth login`
  through `kubectl exec -it` (runbook). It lives in the Claude config dir
  on the workload's PVC and is never copied out. Like the Minecraft RCON
  password (ADR 0036), it is created inside the workload and is not
  stored in Secrets Manager. A catalog entry in `secrets-manager`'s
  `runbooks/outside-secrets-manager.md` records what it is, where it
  lives and how to revoke and renew it (no value).
- Pausing: scale to 0 in Git. Revoking: log out from the claude.ai
  account settings, or delete the PVC.

### Tool restriction: managed settings

One managed-settings file per workload, from a ConfigMap mounted
read-only at `/etc/claude-code/managed-settings.json`, so neither the
session nor anything it writes can loosen it. It allows the tools above
and denies everything else that is known, in particular:

- `Bash`, `WebFetch`, `WebSearch`, `Agent`, `NotebookEdit` (and `Edit`/
  `Write` outside the jobs' path);
- the MCP servers `claude-code-remote` and all claude.ai connectors
  (`mcp__claude_ai_*`);
- `Artifact*`, `DesignSync`, `SendUserFile`, `Cron*`, `RemoteTrigger`,
  `ScheduleWakeup`, `SendMessage`, `SendToProject*`, `PushNotification`,
  `*Worktree`.

The CLI version is pinned in the image. Every bump repeats the refusal
tests from the spike in the new version before it rolls out, because new
built-in tools are allowed until they are denied.

### Image

One image with the pinned Claude CLI and `nextcloudcmd`, built in CI,
digest-pinned in `k3s-apps`. Runs as a non-root uid with no write access
outside its volumes.

## Threat review

| Threat | Bound |
| --- | --- |
| Prompt injection in a note | No shell, no network tools, no outward tools. Jobs can at most write nonsense into `Inbox/Claude`, which Nextcloud versions undo. Remote can at most give a wrong answer. |
| Exfiltration | Only to Anthropic, which is the accepted egress below. Artifacts, docs, webhooks, cloud sessions and scheduled tasks are denied. |
| Wider Nextcloud access | Agent has no Nextcloud credential. The account sees only Julian's shares, writable only in `Inbox/Claude`. |
| Lateral movement | NetworkPolicy: no LAN, no cluster services. No ServiceAccount token. No shell to use them anyway. |
| Pod, PVC or node compromise | Exposes the vault copy and the **full Claude account login** (chats, projects, Remote Control). Mitigations: MFA on the Claude account, login revocable from the account, PVC only on the app's node. This is the main residual risk this ADR accepts. |
| Taking over the Claude account | Gives remote read access to the shared vault folders through the phone session. Mitigated by MFA on the account. |
| Second access path | claude.ai projects can also ask the Remote Control host to work in its directory. Same tool limits apply; accepted. |
| CLI update adds a tool | Pinned version, refusal tests on every bump. |

## Egress

Every note a job or a phone session reads goes to Anthropic under the
Claude subscription's terms, finance notes included if they are shared.
Julian accepts this explicitly for the folders he shares with
`claude-jobs`. A folder that must not leave the house is not shared.

## Extensions

Each needs an amendment to this ADR with its own threat review:

- **Writing from the phone**: decided in the amendment below.
- **MCP servers**: one at a time, each with its own egress review (first:
  Vikunja, amendment below).
- **Bash**: requires a dedicated tainted k3s node, an egress policy of
  internet-only (no LAN, no cluster), and a re-review of everything the
  deny list currently guards, since a shell bypasses tool rules.

## Consequences

- An AI agent is live again, within the bounds above.
- A full Claude account login lives in the cluster. If it expires without
  refreshing, the remote workload fails until Julian logs in again
  (runbook; lifetime under observation in tracker #85).
- One more image to keep current, and a manual refusal test on every CLI
  bump.
- `security-invariants`: the AI agent boundary names this app and its
  limits; the Nextcloud boundary lists `claude-jobs` next to
  `sankey-export`.

## Amendment (2026-12-02): write access to the whole vault, jobs and phone

- Status: Accepted (2026-12-03)
- Replaces the read-only shares plus `Inbox/Claude`, the jobs' path
  limit, and the remote workload's read-only rule above. Covers the
  "Writing from the phone" extension.

### Context

Julian shared the whole `second-brain` vault with `claude-jobs`
(read-only, variant 1, 2026-12-02) and then decided that Claude should
be able to change notes anywhere, from the jobs and from the phone.

The vault also holds files that Julian's laptop executes or loads as
instructions:

- `.obsidian/` with `plugins/`: JavaScript that Obsidian runs on start
  (including a Claude plugin for Obsidian);
- `CLAUDE.md` at the vault root and `.claude/skills/`: instructions that
  Claude Code and Claudian load when they work in the vault;
- `.claudian/`: the plugin's sessions and tasks;
- `.trash/`: deleted notes.

Nextcloud can't exclude subfolders from a share's edit permission, so
those paths have to be protected on the client side.

### Decision

- **Share:** `second-brain` with `claude-jobs`, **can edit**. The
  separate `00-inbox/claude` share is no longer needed.
- **Protected paths:** `.obsidian/`, `.claude/`, `.claudian/`, `.trash/`
  and every `CLAUDE.md` are in the sync containers' `nextcloudcmd`
  exclude list. They are never downloaded or uploaded, so the agent
  neither reads nor writes them. The managed settings also deny
  `Edit`/`Write` on these paths, in case a copy appears locally.
- **Tools, both workloads:** `Read Glob Grep Edit Write`, limited to the
  vault directory. Still no Bash, web, MCP or outward tools; the deny
  list above stays.
- **Reads are path-scoped too** (corrects the decision above, which allowed
  `Read` without a path). Tested 2026-12-03 with CLI 2.1.334 and dummy
  files: a bare `Read` reads any file the process can, which here includes
  the Claude login and the token, and write access could then copy them
  into a note. So only `Read(<vault>/**)` is allowed, and the Claude config
  dir, the mounted secrets and `/proc` are denied explicitly.
- **Permission mode `dontAsk`**: whatever is not allowed is refused instead
  of prompted for, so the allow list is the boundary and the deny list the
  second layer. This holds only until someone switches the mode: the
  Claude app can do that. Tested from the phone on 2026-12-03, `acceptEdits`
  wrote a non-Markdown file in the vault and `auto` also one in `/tmp`,
  while every deny rule held.
- **Guard hook:** a managed `PreToolUse` hook therefore enforces the tool
  list and the paths in every mode: only file tools, only the vault, writes
  only to `.md` files, unknown tools refused. `auto` and bypass mode are
  disabled.
- **Sync, both workloads:** two-way. The jobs sync before and after the
  agent step; the remote workload runs a loop every few minutes and once
  more on shutdown.
- **The vault copy is an `emptyDir`**, so the files and `nextcloudcmd`'s
  sync journal are always lost together. A new Pod starts with an initial
  sync, which only downloads. A journal that outlived its files would make
  the next sync delete those files in Nextcloud, so the vault copy never
  goes on a PVC.
- Concurrent edits on the laptop and by the agent end up as Nextcloud
  conflict copies; nothing is overwritten silently.

### Threat review (additions)

| Threat | Bound |
| --- | --- |
| Prompt injection rewrites notes | Possible anywhere in the vault except the protected paths. `Edit`/`Write` can't delete files, and without a shell the agent can't delete locally either. Every change is in Nextcloud's version history and can be restored. |
| Code execution on the laptop through Obsidian plugins | Blocked: `.obsidian/` is excluded from sync and denied in the settings. |
| Reprogramming Julian's laptop agents (`CLAUDE.md`, `.claude/skills/`, `.claudian/`) | Blocked the same way. |
| **Injection carried to a laptop agent through an ordinary note** | **Accepted residual risk.** The server agent can write a note that Claude Code or Claudian on the laptop later reads, and those have a shell. The only bounds are the laptop agents' own permission prompts and Julian's review. With read-only access this path did not exist. |
| Agent reads its own login or token and leaks it through a note | Reads limited to the vault, config dir, secrets and `/proc` denied, `dontAsk`. |
| Sync deletes notes in bulk | The journal and the files share one `emptyDir`; no PVC for the vault copy. |
| Account compromise (Claude or pod) | Now also gives write access to the vault, still not to the protected paths. Versions make it recoverable; MFA as before. |

### Consequences

- **The Remote Control login ends about four weeks after `claude auth
  login` and renewing it does not extend that** (CLI notice, 2026-12-03).
  Julian logs in again every four weeks; an expired login stops phone
  access only, the jobs' token is separate.
- Claude's changes land directly in the notes Julian works in. He sees
  them through Nextcloud's activity log and versions, not in one inbox
  folder.
- The exclude list and the settings' deny rules must stay in step when
  the vault gains new tool or config folders (for example another
  Obsidian plugin's data directory).

## Amendment (2026-12-04): Vikunja tasks through Vikunja's own MCP server

- Status: Accepted (2026-12-08)
- First MCP server for the agent (the "MCP servers" extension above), and
  a first tool outside the vault. Vikunja itself: ADR 0039.

### Context

Julian wants Claude to read and write his tasks in Vikunja, from the
laptop and from the homeserver, as a secretary that keeps the overview.
Vikunja 2.8 ships an MCP server at `/api/v2/mcp` (`pkg/modules/mcp`). Per
its source it accepts only API tokens, never a browser session; it lists
and accepts only the tools the token's scopes allow, checked again on
every call; and it never exposes credentials, the account, webhooks,
shares, file transfer or admin routes. A token scoped to reading,
creating and updating tasks and reading projects sees no delete tool at
all. Writing an own MCP server, as first considered, would add code
without a tighter boundary.

### Decision

- **Vikunja's built-in MCP server**, one API token per place, each with
  only the scopes below and an expiry of at most 90 days. The scopes are
  kept in k3s-apps' `scripts/vikunja-api-tokens.json`, and
  `scripts/rotate-vikunja-api-token.sh` makes the tokens from it with
  Julian's browser session (Vikunja doesn't let an API token make tokens):

  | Token | Scopes | Used by |
  | --- | --- | --- |
  | remote | `mcp: access`, `tasks: read_all, read_one, create, update`, `projects: read_all, read_one` | Remote Control Pod |
  | jobs | `mcp: access`, `tasks: read_all, read_one`, `projects: read_all, read_one` | jobs (weekly review: read only) |
  | laptop | as remote, plus `labels: create, read_all, read_one`, `tasks_labels: create, read_all, update_bulk`, `projects: views_buckets, views_buckets_tasks_update` | Claude Code on the laptop (amended 2026-12-04: mirrors the tracker's issues, labels and status into the project "Home-Infra"); also secrets-manager's rotation sync on the laptop |

  No `delete` scope anywhere, and no comments, relations or project
  writes. Only the laptop sets labels and moves tasks between Kanban
  buckets.
- **In the cluster** Claude Code talks to `http://vikunja-svc.apps/api/v2/mcp`;
  the server is declared in the workloads' managed MCP config, nothing
  else is allowed. The token comes from Secrets Manager (`k3s-apps/claude-code`)
  through ESO into the `claude` container's environment only.
- **Tool rules:** `guard.js` and the managed settings allow exactly the MCP
  tools the token offers (`mcp__vikunja__*`), every other MCP server stays
  denied. Remote Control may write without asking, like it edits notes;
  the jobs only read.
- **NetworkPolicies:** the `claude-code` Pods may reach `vikunja-svc` on
  3456; Vikunja's policy admits them by namespace and label.
- **On the laptop** the token is in `claude-pass` (cataloged, ADR 0041),
  read when Claude Code starts, never on a command line. Claude Code asks before each write
  there, as usual.

### Threat review (additions)

| Threat | Bound |
| --- | --- |
| Prompt injection makes Claude create, change or complete tasks | Possible, as intended for a secretary. Not deleting: the tokens have no delete scope, so Vikunja refuses it regardless of the client. Vikunja keeps no task history; the nightly SQLite backup (14 days) and the session transcripts are how a change gets undone. |
| Injection reads tasks and leaks them | Only to Anthropic, the accepted egress; tasks may now hold more private matters than notes. |
| Token leaves the `claude` container | `guard.js` blocks reads outside the vault (`/proc` included) and there is no shell. A leaked token works from the internet, since `/api/` is public (ADR 0039), but only within its scopes and until it expires or is revoked in Vikunja. |
| Vikunja's MCP server grows new tools in an update | Only tools the token's scopes allow are listed; a Vikunja bump repeats a `tools/list` check with each token. |
| Second network path for the Pod | Only to `vikunja-svc:3456`; still no LAN, no other cluster services. |
| The laptop's token relabels or moves tasks wrongly | Labels and buckets only sort tasks, no content is lost; set back by hand. The token stays on the laptop, in `claude-pass` (ADR 0041). |

### Consequences

- Three tokens to rotate (rotation schedule, 90 days).
- A Vikunja or Claude CLI bump repeats the refusal tests, now including
  the task tools (no delete tool listed, writes refused for the jobs
  token).

## Amendment (2026-12-06): a daily property search job with mail in and out

- Status: Accepted (2026-12-08)
- First job that reads text written by strangers, and first network path
  to Stalwart. Task: HI-101.

### Context

Julian is looking for a house and wants a daily digest of new listings
that fit his criteria. ImmoScout24 sends its saved-search alerts by mail.
Fetching the listing pages directly is not an option: the portal blocks
automated clients and its terms forbid it. Contacting sellers is out of
scope; Julian decides on every listing himself.

### Decision

- **A third CronJob in `claude-code`**, daily at 07:00 Berlin, labelled
  `app: claude-code-immo`. It never mounts the vault, the Nextcloud
  password, the Claude account login or a Vikunja token, and has no MCP
  server.
- **Dedicated Stalwart account `immo`** (`immo@jkandler.de`), used only as
  the target of the portal's alerts. Its app password is in Secrets
  Manager (`k3s-apps/claude-code`, key `immo_app_password`), never in
  Julian's own mailbox.
- **Three containers, one Pod**, the same pattern as the sync containers:
  1. `fetch` (init, Python stdlib, holds the app password): reads new
     mails over IMAPS, keeps only those from the portal's domain whose
     `Authentication-Results` header written by Stalwart shows DMARC
     pass, extracts each listing (expose ID, title, price, area, place,
     text) into a file on a shared `emptyDir`. Everything else is
     ignored.
  2. `claude` (init, inference-only token): `claude -p` reads that file
     and the criteria, and writes one `.md` file of lines
     `<expose ID> | <score> | <reason>`. The managed settings and
     `guard.js` are those of the jobs, with the job's own writable
     directory: file tools only, no Bash, web or MCP.
  3. `send` (holds the app password): parses those lines, drops IDs it did
     not extract itself, strips URLs from reasons, builds the links as
     `https://www.immobilienscout24.de/expose/<id>` and submits one mail
     over port 465 to a fixed recipient, also when nothing matched. Only
     after a successful send it deletes the processed mails (moved to a
     folder until 2026-12-16), so a failed run retries them the next morning.
- **Criteria and recipient are private**: they live in Secrets Manager
  (`k3s-apps/claude-code`, keys `immo_criteria` and `immo_recipient`),
  not in the public repo. The prompt in the repo is generic.
- **NetworkPolicy**: a separate policy for `app: claude-code-immo` allows
  DNS, public HTTPS (Anthropic) and `stalwart-smtp` in `apps` on 993 and
  465. The other workloads' policy stays as it is; this Pod reaches
  neither Nextcloud nor Vikunja.

### Threat review (additions)

| Threat | Bound |
| --- | --- |
| Prompt injection in a listing text | Claude has file tools only and writes one file. The worst outcome is a wrong score or an odd reason line in Julian's digest: links and recipient come from the `send` script, which also drops IDs it did not extract and strips URLs. |
| Forged alert mails to `immo@` | `fetch` takes only mails from the portal's domain with DMARC pass in Stalwart's own header; the rest never reaches Claude. |
| Exfiltration | The Pod holds listing data and the criteria; both may go to Anthropic, the accepted egress. Nothing from the vault or tasks is in reach. |
| The app password leaks | It sits only in `fetch` and `send`, never in `claude`. It opens one mailbox that holds portal alerts and can send as `immo@jkandler.de` through SES; revoked in Stalwart, rotated in Secrets Manager. |
| Second network path for the Pod | Only `stalwart-smtp` on 993 and 465; still no LAN and no other cluster services. Stalwart's own authentication applies. |
| Mail volume | One mail a day to one recipient, from a script, not from Claude. |

### Consequences

- One more app password to rotate (`secrets-manager` rotation schedule).
- Julian sets up the alerts on the portal and the `immo` account by hand
  (runbook in `k3s-apps`' `argocd/claude-code/README.md`); creating the
  app password needs the brief switch to the internal directory described
  in the Stalwart runbook.
- The AI agent boundary in `security-invariants` gains this job's egress
  to Stalwart.

## Amendment (2026-12-08): a daily task digest by mail

- Status: Accepted (2026-12-08)
- Second network path to Stalwart, submission only. Task: HI-116.

### Context

Julian wants the day's open tasks in his mailbox each morning, next to the
property digest. Vikunja's own reminder mails were considered: they list
only tasks whose due date has already passed, so a task due later today
and a task with only a start date never appear, and Vikunja would need
mail credentials and egress of its own.

### Decision

- **A fourth CronJob in `claude-code`**, `claude-code-tasks`, daily at
  07:00 Berlin, labelled `app: claude-code-tasks`. One Python container
  (stdlib only), **no Claude**: no inference token, no vault, no
  Nextcloud password, no MCP.
- **Its own Vikunja API token** (`vikunja_token_tasks`): `tasks.read_all`
  and `projects.read_all` over the REST API, no MCP access, no write or
  delete scope. It lists open tasks that are overdue, due today or whose
  start date has come.
- **Dedicated Stalwart account `tasks`** (`tasks@jkandler.de`), used only
  to submit the digest on 465 to a fixed recipient (`tasks_recipient`,
  Secrets Manager), also when nothing is due. Its mailbox is never read.
- **NetworkPolicy**: a separate policy for `app: claude-code-tasks` allows
  DNS, Vikunja on 3456 and `stalwart-smtp` in `apps` on 465 only; no
  internet, no IMAP, no Nextcloud. Vikunja's policy admits the Pod.

### Threat review (additions)

| Threat | Bound |
| --- | --- |
| Task text in a mail | The digest carries task titles, projects and labels to Julian's own mailbox through Stalwart and SES, as any mail of his does. No model reads the text, so no prompt injection. |
| The Vikunja token leaks | Read only, tasks and project names; no delete or write scope, expires after 90 days. |
| The app password leaks | It sits only in this Pod and can send as `tasks@jkandler.de`; the mailbox is empty. Revoked in Stalwart, rotated in Secrets Manager. |
| Second network path to Stalwart | Only 465, and only from this Pod, which runs a fixed script. The property search job stays the only one on 993. |
| Mail volume | One mail a day to one recipient. |

### Consequences

- One more app password and one more 90-day token to rotate
  (`secrets-manager` rotation schedule, `rotate-vikunja-api-token.sh tasks`).
- Julian creates the `tasks` account and app password once through
  Stalwart's management API (secrets-manager runbook `k3s-apps/claude-code.md`).
- The AI agent boundary in `security-invariants` names this job as a
  second, submission-only path to Stalwart.
