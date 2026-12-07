# ADR 0039: Vikunja on k3s as the central task list, its API public without forward-auth

- Status: Accepted (2026-12-04, trial ended early; see "Update 2026-12-04")
- Date: 2026-12-03
- Deployment status: live since 2026-12-04; first login exposed two config gaps (Authelia access rule,
  `client_secret_basic`), both fixed in k3s-apps
- Touches: the public boundary (a new route with `forward_auth: false`)

## Context

Julian wants one place that shows everything open, with due dates and
reminders, on the iPhone and in the browser; later Claude should read and
write it. Tasks are spread over the tracker's issues and checkboxes in the
`second-brain` vault. Apple Reminders over Nextcloud Tasks was tried and
its reminders don't work well. The question is whether Vikunja holds up in
daily life, so the trial runs with real tasks and away from home.

- **Nextcloud Tasks plus an own push**: no new service, but no good iPhone
  app; the fallback.
- **Todoist**: the best app, but the tasks leave the house.
- **Vikunja, LAN and VPN only**: smallest exposure, but the app syncs only
  with the VPN up, so it is no everyday test.
- **Vikunja, public** (chosen): the iPhone client (mDone) speaks to
  `/api/` and can't pass forward-auth.

## Decision

Vikunja in `apps`, as `k3s-apps/argocd/vikunja`, on `tasks.jkandler.de`,
built like Vaultwarden (ADR 0028, 0029).

- **Two routes:** the web UI behind Authelia forward-auth; `/api/` without
  it. `/dav`, `/feeds` and every other path stay behind forward-auth.
  Rate limit and body limit on both.
- **Login only through Authelia** (`julian_only`, since ADR 0042's
  amendment `tasks_users`; two-factor, as for the
  other clients): `auth.local.enabled: false`,
  `service.enableregistration: false`. The client's redirect URIs are the
  web callback and `mdone://oidc-callback`.
- **Off:** CalDAV, link sharing, attachments, project backgrounds, email
  reminders, webhooks, TOTP (Authelia does it), and the outside avatar
  services.
- **NetworkPolicy** like Vaultwarden's: in only from Traefik, out only DNS
  and Traefik (Authelia's public name pinned to Traefik's ClusterIP).
- **Rootless**, PodSecurity `restricted`, read-only root filesystem, image
  pinned by digest, minimum release age as for every image.
- **Storage:** SQLite on a node-local volume; a nightly online snapshot to
  `/mnt/red-hdd/vikunja-backup` over NFS, 14 days, watched by
  `backup-freshness`.
- **Secrets** `k3s-apps/vikunja`: the OIDC client secret and Vikunja's
  signing secret, through ESO.
- **Claude gets no access here.** That needs an amendment to ADR 0038.
- **Trial:** two weeks with real tasks. If it fails, the app is retired
  with the `retire-k3s-app` runbook; the tasks leave through Vikunja's
  export.

## Threat review

| Threat | Bound |
| --- | --- |
| Flaw in Vikunja's API, reachable from the internet | Accepted (for the trial, and since 2026-12-04 for good). Single user, no registration, no passwords to guess, few features on; a takeover of the Pod reaches only DNS and Traefik, so also the public routes any client can reach, and the task data. |
| Stolen session on the phone | Revocable in Vikunja; token lifetimes as short as the app tolerates. |
| Another app claims the `mdone://` scheme | Needs a malicious app on Julian's iPhone during a login; the code alone is useless without the client secret, which only Vikunja holds, so it would have to be redeemed through Vikunja's own API. |
| Third-party iPhone app | Open source (MIT), says it talks only to the server; can be replaced. Task texts are in it. |
| Task texts | May name private matters and infrastructure weaknesses: only text that may lie on an internet-facing service goes into Vikunja; private details of a home-infra task go into a vault note (see the update). |

## Consequences

- One more public API, one more app to update and back up.
- `security-invariants`: the `forward_auth: false` list gains Vikunja's
  API route.
- Rollback: remove the two routes (the app keeps running in-cluster), then
  retire it.

## Update 2026-12-04: adopted, the tracker archived

Julian decided during the trial to keep Vikunja and drop the GitHub
tracker. Open home-infra work lives in the project "Home-Infra", each task
referenced as `HI-<n>` (also in PR titles, instead of `[#<n>]`). The
private `KandlerLi/home-infra-tracker` is archived (repo-infra#78); its
open issues were closed with a pointer to their task, and its history
stays readable there.

Vikunja stays neutral, as the threat review requires. What the private
tracker used to hold, evidence and unfixed weaknesses, goes per task into
`02-areas/home-infra-tasks/hi-<n>.md` in the `second-brain` vault
(Nextcloud), referenced from the task by path only. The vault is also
read by the agents of ADR 0038; that is no new reader, since they already
see the rest of the vault.
