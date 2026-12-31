# ADR 0042: Per-app access groups in Authelia

- Status: Accepted (2026-12-07)
- Date: 2026-12-07
- Deployment status: live (2026-12-07): forward-auth subjects and OIDC policies in
  [`k3s-apps#311`](https://github.com/KandlerLi/k3s-apps/pull/311), the
  filtered home page in [`k3s-apps#312`](https://github.com/KandlerLi/k3s-apps/pull/312)
- Touches: public boundary (who passes forward-auth on each route) and
  authentication (Authelia OIDC client policies)

## Context

Authelia has one active user, `julian` (group `admins`). More people
(family, friends) may get accounts later, each for some apps only. Until
now, several forward-auth rules and OIDC clients admitted any signed-in
user with two-factor, which was the same as `julian` while he was the only
user. `home.jkandler.de`, the landing page, lists every app.

- **Roles (`admins`, `family`, `guests`)**: few groups, but the apps of a
  role are the same for everyone in it, and people here differ app by app.
- **One group per app**: a user's group list is exactly the apps they may
  open, and maps 1:1 to the tiles on the home page.
- **An identity-aware dashboard (Organizr and similar)**: per-user
  filtering built in, but a new app with its own login and state, for a
  page that is a few links.

## Decision

- **Groups:** one Authelia group per shared app (today `mail` and
  `nextcloud`), plus `admins`, which reaches every app. Users and groups
  stay in `users_database.yml` (the `authelia-users` ExternalSecret).
- **Forward-auth:** every `access_control` rule names a `subject`: the
  app's group or `group:admins`. Ops tools (Grafana, Headlamp, Stalwart
  admin) take `group:admins`. Apps that hold one person's data
  (Vaultwarden, Vikunja, tickbook, Paperless, Euro-Office) and both Argo
  CDs stay `user:julian` until someone needs one; opening one is a change
  to this ADR. Only `home.jkandler.de` admits every signed-in user.
- **OIDC:** every client's `authorization_policy` names the same subjects
  as its forward-auth rule (`admins_only`, `mail_users`,
  `nextcloud_users`, `julian_only`), so "Sign in with Authelia" can't
  reach past forward-auth.
- **Home page:** nginx SSI in the landing page shows a tile only when the
  `Remote-Groups` header forward-auth sets contains the app's group or
  `admins`. This is display only: Authelia enforces access.
- **Accounts in the apps:** a user who gets `mail` also needs a Stalwart
  mailbox; Nextcloud creates the account on the first OIDC sign-in.

## Threat review

| Threat | Bound |
| --- | --- |
| A new user reaches an app outside their groups | Forward-auth and the OIDC client both deny: `default_policy: deny`, and every rule and client names a subject. |
| A rule added later without `subject` | Admits every user again. Reviewed in the PR; the security invariants name this rule. |
| A client spoofs `Remote-Groups` to see more tiles | Traefik overwrites the header with Authelia's answer; and a tile is only a link, the app itself still asks Authelia. |
| `admins` membership too broad | `admins` gets Grafana Admin and every app; only `julian` is in it (the Stalwart `admin` identity was removed on 2026-12-09, HI-6). |

## Consequences

- Adding a person: a user entry with their groups, two-factor enrolment,
  and accounts in the apps that keep their own (Stalwart).
- Adding an app: a group, a forward-auth rule and OIDC policy with that
  group, and a tile wrapped in its SSI condition.
- Nothing changes for `julian`, who is in `admins`.

## Amendment 2026-12-07: personal apps take their own groups

- Status: Accepted (2026-12-07)
- Deployment status: in [`k3s-apps#316`](https://github.com/KandlerLi/k3s-apps/pull/316)

The decision above left the apps that hold one person's data at
`user:julian`, so giving a second person one of them meant editing rules
per user. And `admins` reached every group-based app, so a second admin
would also have reached other people's mailboxes and files. Paperless
synced its superuser flag from `admins`: any admin would have seen every
document.

- **`admins` is operations only:** Grafana, Headlamp, Stalwart admin.
- **Every app with a person's own data takes its own group, which never
  admits `admins`:** `mail`, `nextcloud`, `office` (Euro-Office),
  `paperless`, `tasks` (Vikunja), `tickbook`, `vault` (Vaultwarden), and
  since ADR 0043 `robot` (the robot vacuum's control page). The
  forward-auth rule and the OIDC policy (`mail_users`, `nextcloud_users`,
  `paperless_users`, `tasks_users`, `vault_users`) name the same group.
  `julian` holds all of them explicitly.
- **Both Argo CDs stay `user:julian`** (ADR 0031, 0037).
- **Paperless superuser:** `PAPERLESS_SOCIAL_ACCOUNT_SYNC_SUPERUSER_GROUP`
  is `paperless-admins`, held only by `julian`.
- **One email per person:** Stalwart and Vaultwarden match an OIDC
  sign-in to an account by email, so no two Authelia users share an
  address, and a user's address is their own. A test user's address is
  one nobody owns (`*.invalid`).
- **Vaultwarden:** the group only lets a person reach it; their account
  is still created by hand with SSO sign-ups opened briefly (ADR 0028).

| Threat | Bound |
| --- | --- |
| An admin reads someone's mail, files, documents or vault | `admins` is in no personal app's rule or policy; Paperless superuser needs `paperless-admins`. |
| A user signs in to someone else's account in an app | Each address belongs to one person; apps that match by email then find only that person's account. |
| A new user sees existing Paperless documents | Needs both `paperless` and Paperless permissions: a signed-up user gets none by default, but documents without an owner are visible to every user with view permission. Before the first second user, give every document an owner. |
