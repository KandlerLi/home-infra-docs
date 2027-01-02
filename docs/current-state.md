# Current Production State

What is live now. History lives in the ADRs, the git log and the archived
`home-infra-ai-context` handovers; open work is tracked in a private task
list, not here. Facts marked
"checked 2026-10-11" were read live that day (read-only SSH, `gh api`);
everything else is taken from the committed code. Revalidate before relying
on a single fact.

## Homeserver

| Item | State |
| --- | --- |
| Host | `homeserver`, `192.168.178.100` (Ansible inventory `home.yml`, user `julian`) |
| Hardware | Fujitsu ESPRIMO P900, Intel Core i7-2600 (4 cores/8 threads, since 2026-11-14, tracker #57; i5-2400 before), no GPU |
| OS | Debian 13 (`trixie`), kernel 6.12 (checked 2026-10-11) |
| Memory | 32 GiB (checked 2026-10-11) |
| Packages | Debian 13.7 on the homeserver and all three k3s VMs (checked 2026-12-06). From the next `site.yml`/`k3s.yml` rollout, `trixie` and `trixie-updates` come from a pinned snapshot.debian.org timestamp (`debian_snapshot` role, first `20261120T000000Z`, bumped monthly by Renovate) and every rollout runs `apt full-upgrade` to it ([decisions](decisions.md#debian-packages-pinned-to-a-snapshot-timestamp)); `trixie-security` stays live, installed daily by unattended-upgrades, no reboots. Grafana Alloy comes from Grafana's apt repository, pinned in the `monitoring` role, held and bumped by Renovate. No Docker since 2026-12-31 (ADR 0035) |
| System disk | `/`, 231 GB, Samsung PM851 256 GB SSD, bought used (33,736 power-on hours, SMART clean, at install on 2026-10-31); also holds the k3s VM disks in `/var/lib/libvirt/k3s/` |
| Disk encryption | Both HDDs are LUKS2 containers, opened at boot through Tang on the Raspberry Pi `rasp` (`192.168.178.110`), or by passphrase ([runbook](runbooks/encrypted-hdds.md); checked 2026-12-31) |
| Live data | `/mnt/black-hdd`, 916 GB (Nextcloud data, torrent downloads, Paperless media) |
| Backups | `/mnt/red-hdd`, 1.8 TB: `nextcloud-restic/`, `nextcloud-backup/`, `authelia-backup/`, `paperless-export/`, `stalwart-backup/`, `vaultwarden-backup/`, `vikunja-backup/`, `tickbook-backup/`, `minecraft-backup/`, `laptop-restic/` |
| Managed by | [`home-infra`](https://github.com/KandlerLi/home-infra): `site.yml` (host) and `k3s.yml` (k3s VMs, deliberately not part of `site.yml`) |

`site.yml` roles, in order: `base`, `debian_snapshot`, `unattended_upgrades`, `storage`,
`nfs_accounts`, `laptop_backup`, `nextcloud_storage`, `nfs_server`,
`monitoring`, `reboot_required`. `nfs_accounts` and
`nextcloud_storage` only keep host prerequisites (service accounts,
NFS-exported directories) for workloads that run in k3s.

### Running on the host (checked 2026-10-11)

- **restic for Nextcloud's files** (`nextcloud_storage` role): systemd
  timer at 03:45 UTC as `www-data`, backing up `/mnt/black-hdd/nextcloud`
  and the database dumps into `/mnt/red-hdd/nextcloud-restic`.
- **No containers** since 2026-12-31: Docker, its data and the old
  monitoring data are gone ([ADR 0035](adr/0035-monitoring-off-the-host.md)).
- **Monitoring agents** (systemd, checked 2026-12-31):
  `prometheus-node-exporter` from Debian, also on `192.168.101.1:9100` for
  k3s' Prometheus, and `alloy`, which ships the host journal to k3s' Loki.
- **Firewall**: the `FORWARD` chain's policy is `DROP`, set by
  `k3s_ingress_forward`. Rules are saved by `iptables-persistent`.
- **systemd services**: NFS server (NFSv4 only, so without `rpcbind` and
  `rpc-statd`), libvirt (only the k3s network, no `default` one).
- **smartd** checks the disks' SMART status every 30 minutes; a problem
  alerts through Loki (`DiskSmartProblem`).
- **Timers**: `backup-freshness` (feeds the backup-age alerts), `reboot-required-textfile` (every 15 min, also on the k3s VMs; feeds `RebootPending`, HI-102).

### Host shutdown order (checked 2026-10-25)

`libvirt-guests` shuts both k3s VMs down in parallel
(`PARALLEL_SHUTDOWN=2`), and `nfs-server` stops only after it
(`Before=libvirt-guests.service` drop-in), so `k3s-node-1` unmounts its
NFS volumes cleanly instead of hanging until SIGKILL.

### Firmware settings and quirks

BIOS R1.21.0 (Aptio, board D3062-A1). Entered with F2 and a DVI monitor;
nothing in code manages or checks these settings, so compare them by hand
after a battery change or a reset to defaults (checked 2026-12-20):

| Menu | Setting | Value | Why |
| --- | --- | --- | --- |
| Boot | POST Errors | Disabled (was Enabled) | A POST error must not wait for a key press on a host without a keyboard |
| Boot | Boot Option #1 | `debian` | |
| Power | Power Failure Recovery | Always On (was Always Off) | Starts by itself after a power cut (tested 2026-12-20) |
| Advanced → CPU | Intel Virtualization Technology, VT-d | Enabled | The k3s VMs need VT-x |
| Advanced → SATA | SATA Mode | IDE Mode | As found; AHCI not tried |

- **An empty CMOS battery halts POST** with "CMOS Battery Bad! Press <F2>
  to enter setup or any other key to continue" (seen 2026-12-20, battery
  replaced the same day). Without a monitor the host just looks dead. Very
  likely the cause of the halts on 2026-11-21 as well: with the new battery
  and POST Errors disabled, a reboot after almost 8 days of uptime and
  without a keyboard went through (2026-12-29). If it halts again: attach a
  DVI monitor and read the message, then press a key.
- **A DisplayPort monitor hangs POST** (seen 2026-10-31): fans and LED come
  on, but no picture and no boot until the monitor is unplugged. Plugged in
  after Linux is up, it works. Over DVI, POST and the F2 setup show up
  normally (2026-12-20). Without a DVI monitor, boot headless and choose a
  one-off boot device with `efibootmgr`
  ([SSD move runbook](runbooks/migrate-to-ssd.md), Phase 1).
- **`Failed to open \EFI\debian\ - Not Found`** shows up before GRUB and can
  be ignored: it comes from shim, the boot entry is correct and the system
  boots normally (checked 2026-12-20).
- **Wake-on-LAN powers the host back on** about 40–50 s after a
  `poweroff` (onboard NIC `enp0s25` armed for wake; likely the FRITZ!Box
  waking it for its port forwards). Kept on deliberately for remote
  power-on. For hardware work, pull the plug right after the poweroff;
  `shutdown-homeserver-for-maintenance.sh` prints that reminder.

### NFS exports to the k3s VM

All to `192.168.101.10` only, all `root_squash` (`nfs_server` asserts
both): `/mnt/red-hdd/authelia-backup`, `/mnt/red-hdd/stalwart-backup`,
`/mnt/red-hdd/vaultwarden-backup`, `/mnt/red-hdd/vikunja-backup` (ADR 0039), `/mnt/red-hdd/tickbook-backup`, `/mnt/black-hdd/paperless-media`,
`/mnt/red-hdd/paperless-export` (checked 2026-11-16), `/mnt/red-hdd/minecraft-backup`
(ADR 0036).

## Network and public entry

The FRITZ!Box forwards TCP 80, 443, 25, 465, 993, 25565 and 19132 and UDP 19132 to the homeserver's LAN
IP (Terraform in `KandlerLi/fritzbox`, private, local apply only). `k3s_ingress_forward` DNATs those on to the k3s VM
(`192.168.101.10`): 80/443 to Traefik, 25/465/993 to Stalwart; 25565/19132
go to the Minecraft server's node ports on `k3s-node-3` (`192.168.101.12`, ADR 0036). It also
DNATs TCP+UDP 53 to Blocky, which only LAN clients reach: the FRITZ!Box
doesn't forward 53, so there is no public DNS resolver. The
k3s network `192.168.101.0/24` is reachable only from the homeserver.

Admin VPN: the FRITZ!Box's built-in WireGuard (ADR 0025,
`runbooks/fritzbox-wireguard-vpn.md`).

### Public hostnames

All routed by k3s Traefik ([`k3s-apps`](https://github.com/KandlerLi/k3s-apps), each app module's
`ingress_routes`). "Forward-auth" = Authelia, MFA-gated, before the app.
Traefik sees real client IPs since 2026-11-09 (`ingress-svc` with
`externalTrafficPolicy: Local`, `k3s-apps#157`), so rate limits are per
client. It relies on Traefik staying on `k3s-node-1`, the DNAT target.
Traefik drops non-canonical spellings of headers (`Remote_User` for
`Remote-User`; `aliasHeadersStrategy: delete`, since 2026-11-15,
`k3s-apps#200`), so a client can't spoof the identity headers
forward-auth sets for backends that treat both spellings alike.

| Hostname | Service | Auth at the edge |
| --- | --- | --- |
| `jkandler.de` | 301 to `www.jkandler.de` | none |
| `www.jkandler.de` | static site, S3 + CloudFront ([`website`](https://github.com/KandlerLi/website), ADR 0016) | none (not via the homeserver) |
| `auth.jkandler.de` | Authelia | none (it is the login) |
| `nextcloud.jkandler.de` | Nextcloud on k3s (ADR 0033); `/push` to notify_push | none (reviewed exception: sync clients and apps use app passwords); the web login only through Authelia OIDC (force-SSO, `nextcloud_users`: `group:nextcloud`) |
| `nextcloud.jkandler.de/eurooffice` | Euro-Office editor (ADR 0034) | forward-auth for `group:office` (no editing from the phone app or public shares) |
| `grafana.jkandler.de` | Grafana | forward-auth for `group:admins`, then Grafana's own OIDC login (`admins_only`) |
| `home.jkandler.de` | landing page | forward-auth for every signed-in user (ADR 0042) |
| `k8s.jkandler.de` | Headlamp (read-only cluster UI) | forward-auth for `group:admins` |
| `argo.jkandler.de` | Argo CD (ADR 0031) | forward-auth for `user:julian` only, then Argo CD's own OIDC login (`julian_only`) |
| `mail.jkandler.de` | Bulwark webmail | forward-auth for `group:mail`; Authelia SSO into the mailbox (`mail_users`) |
| `stalwart.jkandler.de` | Stalwart | protocol paths (JMAP, CalDAV/CardDAV): none, Stalwart's own auth; `/admin`, `/account` and the management API: forward-auth for `group:admins` |
| `docs.jkandler.de` | Paperless-ngx | none; its own Authelia OIDC login (`paperless_users`; superuser only through `paperless-admins`), API by token |
| `vault.jkandler.de` `/api/`, `/identity/`, `/notifications/hub` | Vaultwarden client API (ADR 0028, 0029) | none; login only through Authelia OIDC (`SSO_ONLY`, `vault_users`), password grant rejected |
| `vault.jkandler.de` (rest) | Vaultwarden web vault | forward-auth for `group:vault`; `/admin` unrouted (404) |
| `tasks.jkandler.de/api/` | Vikunja API for the phone app (ADR 0039, trial) | none (reviewed exception); login only through Authelia OIDC (`tasks_users`), local login and registration off |
| `tasks.jkandler.de` (rest) | Vikunja web UI | forward-auth for `group:tasks`, then Vikunja's own OIDC login |
| `tickbook.jkandler.de/mcp`, `/oauth/register`, `/oauth/token`, `/.well-known/oauth-*` | tickbook's MCP server for AI clients and the OAuth endpoints they get tokens from (ADR 0040) | none (reviewed exception); tickbook's own scoped tokens only, `Remote-User` ignored; tokens only for a code a user approved on `/oauth/authorize`, which stays behind forward-auth |
| `robot.jkandler.de` | robot vacuum's control page, served by `robot-proxy` (ADR 0043) | forward-auth for `group:robot` |
| `robot.jkandler.de/icon.png` | the page's home-screen icon (ADR 0043) | none (reviewed exception): a fixed public image |
| `tickbook.jkandler.de` (rest) | tickbook household book | forward-auth for `group:tickbook`; the app takes the user from the `Remote-User` header |

LAN only, not public: `argo-platform.jkandler.de`, the platform Argo CD
(ADR 0037). It has no public DNS record (Blocky maps it to
`192.168.178.100`), and its route admits only `192.168.178.0/24`
(Traefik IP allowlist, a 403 for everyone else), then forward-auth for
`user:julian` and Argo CD's own OIDC login (client `argocd-platform`).
Checked 2026-11-28: 403 through the public IP, a redirect to Authelia
from the LAN.

### DNS (Route 53)

- [`dyndns`](https://github.com/KandlerLi/dyndns): the apex `jkandler.de` A record (dynamic, updated from the
  homeserver) and CNAMEs to it for `argo`, `auth`, `docs`, `grafana`,
  `home`, `k8s`, `mail`, `minecraft`, `nextcloud`, `robot`, `stalwart`, `tasks`,
  `tickbook`, `vault`, `vpn`.
- [`website`](https://github.com/KandlerLi/website): `www` alias A/AAAA to CloudFront, the only AAAA record.
- [`ses-relay`](https://github.com/KandlerLi/ses-relay): MX, SPF (`-all`), DMARC and the SES DKIM records.
- Public IP values are never recorded in Git.

LAN DNS ends at Blocky in k3s, reached via the homeserver
(`192.168.178.100:53`, IPv4 only). Clients get the FRITZ!Box as DNS, over
IPv4 and IPv6. The FRITZ!Box forwards both to Blocky over
IPv4 because its own upstream DNSv4 server is set to `192.168.178.100` by hand (the fritzbox provider has no resource for it). Its DNSv6 server
stays on the provider's, and queries still go to Blocky (measured
2026-12-31: 40 of 40 test names sent to the FRITZ!Box over IPv6). Its fallback to
public DNS stays on by choice (decided 2026-11-29): DNS keeps working
while Blocky is down, but the FRITZ!Box can stay on the fallback
afterwards and bypass Blocky (it did after the 2026-11-21 outage, until
2026-11-27). `BlockyQueryLogStale` fires then. The first thing to try
is re-saving the DNSv4 setting (not confirmed to help: in 2026-11 it
switched back without a recorded re-save; after the homeserver reboot on
2026-12-31 it did so by itself within 35 minutes).
Blocky's `customDNS` answers `argo-platform.jkandler.de` (LAN only) and the
robot vacuum's three cloud names (next section).
The FRITZ!Box's DNS rebind protection has a host exception for `argo-platform.jkandler.de`
(set by hand on 2026-11-28; the fritzbox provider has no resource for it).
Without it the FRITZ!Box answers NXDOMAIN to clients that use it as DNS.

### Robot vacuum proxy (ADR 0043)

Live since 2026-12-31. The robot vacuum's cloud traffic passes through
`robot-proxy` on k3s, which runs the image of [`KandlerLi/kehoo`](https://github.com/KandlerLi/kehoo)
since 2027-01-02 (before: a script in `k3s-apps`). It relays everything, changes only the push-server lookup
and the room list of cleanings and room changes made on its page, and logs the codes of the commands
it sees. It adds the commands from its control page `robot.jkandler.de`, called Kehoo:

- **Cleaning:** whole home, rooms, zones or a spot, suction, pause, continue, dock.
- **Map:** rooms, walls, no-go zones and the trail, drawn from the robot's reported positions (the
  proxy's own trail query made the robot drop off, see the ADR). Rooms can be renamed, divided
  and joined, no-go zones and walls edited, maps saved, put back or rebuilt.
- **The rest:** schedules (run by the proxy), quiet hours, cleaning report, accessories, messages,
  settings, remote control, voices, and German, French and Spanish.

All of it works on the robot, confirmed by hand on 2027-01-02. Our own voice,
"Baozi", talks like a cat: the vendor's German package, in which the proxy replaces 89 of 150 announcements.
More voices are uploaded on the page (up to five, 8 MiB each, behind Authelia) and stay on the proxy's volume, without
a backup; the first one, a recorded voice with 148 announcements, runs on the robot since 2027-01-01. The robot
downloads it from the proxy over plain HTTP; over HTTPS it gave up.

- Blocky maps `q.smart.360.cn`, `mdm.openapi.360.cn` and `upload.smart.360.cn` (map backups) to
  `203.0.113.10`, a documentation address. A static route in the FRITZ!Box (set by hand) sends
  `203.0.113.0/24` to the homeserver, and `k3s_ingress_forward` DNATs its TCP
  443 to Traefik.
- Traefik's TCP routes admit only LAN clients. The robot (fixed IP
  `192.168.178.24`) gets the Let's Encrypt certificate for `jkandler.de`, which is
  now Traefik's default certificate. Other LAN clients' TLS is passed on untouched.
- The push channel, which carries the commands, is plain TCP on 443. The lookup
  answer sends the robot to `203.0.113.10`, Traefik passes the channel on, and the
  proxy connects to the vendor's server.
- The command key, the push servers, the robot's serial number, schedules, past cleanings, saved maps
  and voice packages are on the volume `robot-proxy-data` (not backed up: a robot restart renews the key,
  the rest would be lost).
- The proxy may send to UDP port 8790 of the robot's address, for remote control. Otherwise it
  reaches nothing in the LAN. On the internet it reaches public DNS and ports 443 and 80; 80 is
  for the vendor's voice packages, which are only served over plain HTTP and checked by checksum.
- Blocky blocks `log3.jia.360.cn`, where the robot uploads its own logs (command key, session,
  movements), and `ota3.jia.360.cn`, probably its firmware updates.
- While Traefik or the proxy is down, the robot is offline. Rollback: remove
  the three `customDNS` entries.
- Known problem: from a laptop on the 5 GHz WLAN, connections to `203.0.113.10`
  hang, cause unknown. The homeserver's answers must not be sent back through
  the FRITZ!Box: that took the robot offline (see the ADR).

## k3s cluster

Two Debian VMs on the homeserver (libvirt, `k3s_node` role), k3s installed
from a checksum-verified release binary. The agent joins with a dedicated
agent token, never the server token (2026-11-26; the server token was
rotated on 2026-11-27, [runbook](runbooks/rotate-k3s-server-token.md)):

| Node | Address | Size | Role |
| --- | --- | --- | --- |
| `k3s-node-1` | `192.168.101.10` | 3 vCPU, 14 GiB (back to 10 after the Minecraft move, tracker #78) | control plane, all app workloads except Minecraft |
| `k3s-node-3` | `192.168.101.12` | 2 vCPU, 6 GiB, 30 GB disk | agent, tainted `workload=minecraft:NoSchedule`; the Minecraft server only (ADR 0036) |

Workloads are declared in Git, never `kubectl apply` by hand:

- **[`k3s-apps`](https://github.com/KandlerLi/k3s-apps)**: every app's manifests under `argocd/`, which Argo
  CD syncs from `main` into `apps`, `auth`, `claude-code` and `monitoring` (2026-11-14):
  the ingress (Traefik as a small Helm chart, every route in its
  `values.yaml`, ACME via DNS-01), Authelia, Blocky (+ query-log
  Postgres), Prometheus, Loki, blackbox_exporter, speedtest-exporter, Grafana,
  Alertmanager, kube-state-metrics, Alloy (Pod logs to Loki), Claude Code, tickbook,
  Stalwart, Bulwark, Paperless, Vaultwarden, Headlamp and
  the landing page, PVCs included, and per app the ExternalSecrets that
  ESO turns into its Secrets from AWS Secrets Manager (ADR 0032, since
  2026-11-15); Reloader restarts a Pod when its Secret changes. No
  Terraform since 2026-11-15; its CI (incl. claude-code's image build)
  runs on GitHub-hosted runners.
- **[`stalwart-config`](https://github.com/KandlerLi/stalwart-config)** (applied locally
  with `scripts/roll-out.sh`): Stalwart's runtime settings through its management API.
- **[`k3s-bootstrap`](https://github.com/KandlerLi/k3s-bootstrap)**: the cluster's privileged layer, since
  2026-11-28 as GitOps manifests in `platform/`, synced **by hand** by the
  platform Argo CD (ADR 0037, tracker #80): namespaces with their Pod
  Security labels, privilege-defining RBAC (including the apps Argo CD's
  Roles, AppProject and Applications), cluster-scoped PersistentVolumes,
  the privileged node-exporter DaemonSet, the External Secrets Operator
  and Reloader (one each per app namespace, Roles only), and the apps Argo CD's
  install ([decisions](decisions.md#argo-cd-trial-core-mode-one-app), ADR 0031).
  Still a local Terraform apply: the platform
  Argo CD itself (`argocd_platform.tf`: cluster-wide, syncs only
  `k3s-bootstrap`'s `platform/`, never automatically, ntfy push on
  OutOfSync and every sync) and what holds a secret or the AWS account ID:
  both Argo CDs' OIDC client Secrets and ESO's ServiceAccounts with their IAM role
  annotation (bound to `terraform-state`'s read-only `k3s-eso-<namespace>`
  roles).

Namespaces (tracker #32), each with its Pod Security Admission level:

| Namespace | PSA `enforce` | Holds |
| --- | --- | --- |
| `node-exporter` | privileged | node-exporter (host network, PID, filesystem) |
| `monitoring` | restricted | Prometheus, Loki, blackbox_exporter, speedtest-exporter, Grafana, Alertmanager, kube-state-metrics, Alloy |
| `auth` | restricted | Authelia |
| `claude-code` | restricted | Claude Code: Remote Control and the weekly review job (ADR 0038) |
| `apps` | restricted (from k3s-bootstrap#44) | every other `k3s-apps` workload, Traefik included |
| `argocd` | restricted | Argo CD: controller, repo-server, server, Redis |
| `argocd-platform` | restricted | the platform Argo CD (ADR 0037), plus its notifications controller |
| `default` | baseline | no workloads |

Volumes on
`k3s-node-1` are static `Retain` PVs under `/var/lib/k3s-apps-data`
(Blocky and Paperless Postgres, Paperless data, Bulwark, Traefik's ACME
store, Stalwart's mail, the Minecraft world); Authelia, Vaultwarden, Vikunja, tickbook and Claude Code (its
login only) use dynamic local-path claims.

## Applications

- **Claude Code Remote Control** (ADR 0038; live 2026-12-03): driven from
  the Claude app, no inbound route. A sync container copies the
  `second-brain` vault from Nextcloud into an `emptyDir` and back every two
  minutes (account `claude-jobs`, in-cluster on `nextcloud-svc`); Claude
  reads that copy and changes `.md` files in it. No shell, web or MCP
  tools; a managed hook enforces tools and paths in every permission mode.
  `.obsidian/`, `.claude/`, `.claudian/`, `.trash/` and `CLAUDE.md` files
  are never synced. The Claude account login lies on a PVC and ends about
  every four weeks (current one 2027-01-29); renewal in k3s-apps'
  `argocd/claude-code/README.md`. A CronJob (Sundays 19:00) writes a weekly
  review into `00-inbox/claude/`, its only writable directory, with an
  inference-only token. This is the only AI agent: Open WebUI and `home_agent` were retired on
  2026-11-16 ([decisions](decisions.md#open-webui-and-home_agent-retired)).
- **Mail**: Stalwart for `info@`/`julian@jkandler.de`; inbound on 25,
  outbound relayed through SES (eu-central-1, production access),
  IMAP 993 / submission 465 with app passwords. Settings are code in
  the `stalwart-config` repo except the authentication directory (manual,
  set to Authelia OIDC). Runbook: `runbooks/stalwart-mail-server.md`.
- **Paperless-ngx** (ADR 0023): media on `black-hdd`, nightly
  `document_exporter` to `red-hdd`, phone upload via the API with a token.
- **Vikunja** (ADR 0039; live 2026-12-04, two-week trial, tracker #86): the
  central task list on `tasks.jkandler.de`, SQLite, phone app mDone (OIDC).
  CalDAV, link sharing, attachments, email reminders and webhooks are off;
  NetworkPolicy allows only Traefik in, and out only DNS and Traefik.
  Claude has no access to it.
- **tickbook** (HI-92): the household book on `tickbook.jkandler.de`
  ([`tickbook`](https://github.com/KandlerLi/tickbook), own image on GHCR):
  monthly planned income and expenses from templates, ticked off when
  booked, plus accounts and net worth. SQLite, one book per user named by
  Authelia's `Remote-User` header; NetworkPolicy allows only Traefik in
  and nothing out. Since 1.1 an MCP server at `/mcp` (ADR 0040, HI-94),
  public and authenticated only by per-user tokens with scoped
  permissions, so AI clients can read the book and, if allowed, tick
  entries off: Claude Code with an API token, claude.ai and the Claude apps
  through OAuth since 1.2 (consent page behind Authelia). Replaced the Finanzfluss workbook and the Sankey
  export (retired 2026-12, HI-93).
- **Vaultwarden** (ADR 0028, 0029; live 2026-11-10): password manager for
  website logins, test accounts only so far; nightly backup since 2026-11-10. Login only through Authelia
  OIDC, master password decrypts client-side. Orgs, Sends, attachments,
  icon downloads and push are off; NetworkPolicy allows only Traefik in,
  and out only DNS and Traefik (`auth.jkandler.de` is pinned to Traefik's
  ClusterIP). Infrastructure secrets stay in `pass`.
- **Nextcloud** (ADR 0033): official image, rootless as `www-data` (33),
  with PostgreSQL 19, Redis, cron and notify_push in the same Pod;
  data directory `/mnt/black-hdd/nextcloud` over NFS, code and config on
  node-local volumes. A NetworkPolicy admits only Traefik,
  claude-code-remote and the backup Job.
- **Euro-Office** (ADR 0034): document editor for Nextcloud, Euro-Office's
  Kubernetes build `cluster-docs` as proxy, docservice and converter,
  rootless as 101, with PostgreSQL, Redis and RabbitMQ in the same Pod; no
  persistent storage. Reaches Nextcloud through Traefik's pinned
  ClusterIP; NetworkPolicy in from Traefik and Nextcloud, out to DNS and
  Traefik only.
- **Minecraft** (ADR 0036): Paper with Geyser and Floodgate, so Java
  and Bedrock players share one world, and Multiverse-Core for more worlds;
  `kandiman` is operator (decisions.md, "Minecraft admin"); public as `minecraft.jkandler.de`
  on 25565/tcp and 19132/udp+tcp (NetherNet signaling), no Authelia in front: `online-mode` plus an enforced
  whitelist. Rootless as 980:975 on its own node `k3s-node-3`; NetworkPolicy in on the game ports only,
  out to DNS and public HTTPS only. Rejected logins and joins alert via
  Loki's ruler (`MinecraftLoginRejected`, `MinecraftPlayerJoined`).

## Backups

| What | How | Where |
| --- | --- | --- |
| Nextcloud database + `config.php` | k3s CronJob 03:30 UTC, `pg_dump` over NFS, 14-day retention | `/mnt/red-hdd/nextcloud-backup` |
| Nextcloud files (+ the dumps) | restic on the host, 03:45 UTC, 7 daily / 4 weekly / 6 monthly | `/mnt/red-hdd/nextcloud-restic` |
| Authelia (TOTP/WebAuthn, sessions) | k3s CronJob 03:45 UTC over NFS, then a check that the current storage key decrypts it, 14-day retention | `/mnt/red-hdd/authelia-backup` |
| Paperless | nightly `document_exporter` CronJob over NFS | `/mnt/red-hdd/paperless-export` |
| Stalwart mail | none outside the k3s VM | — |
| Vaultwarden (database only) | k3s CronJob 04:15, online SQLite snapshot over NFS, 14-day retention | `/mnt/red-hdd/vaultwarden-backup` |
| Vikunja | k3s CronJob 04:30, online SQLite snapshot over NFS, 14-day retention | `/mnt/red-hdd/vikunja-backup` |
| tickbook | k3s CronJob 04:45, online SQLite snapshot over NFS, 14-day retention | `/mnt/red-hdd/tickbook-backup` |
| Minecraft world | `mc-backup` sidecar every 24 h from Pod start, `save-off` over RCON, tar over NFS, 14-day retention | `/mnt/red-hdd/minecraft-backup` |
| Laptop: `pass`, GPG, SSH, cloud CLI config | restic on the laptop (dotfiles `backup` role), hourly systemd user timer when at home (catches up after downtime), SFTP-only account `laptop-backup` (`laptop_backup` role), 7 daily / 4 weekly / 12 monthly; password on paper; a failed run notifies on the laptop, not in `backup-freshness` | `/mnt/red-hdd/laptop-restic` |

Backup age is alerted on via `backup-freshness` + Prometheus. Restorability
is checked by `home-infra`'s `scripts/verify-backups.sh` (all checks passed
2026-12-20; `runbooks/verify-backups.md`). Everything is on the same
homeserver; there is no off-site copy.

## Monitoring and alerting

Prometheus in k3s (`monitoring` namespace, ADR 0035) scrapes the host's
exporters on `192.168.101.1`, the three k3s nodes and blackbox probes of
the public hostnames (HTTPS probes also cover certificate expiry), plus an
hourly Ookla speedtest of the internet connection (HI-100). Loki
in k3s keeps the Pod logs and the host journal (30 d). Both send alerts
to Alertmanager in k3s, which notifies ntfy (rendered by ntfy's own
message templates) and email (SES); Loki's ruler has the Minecraft login alerts
and `DiskSmartProblem`, on what the homeserver's smartd logs as critical. `RebootPending` fires when the homeserver or a k3s VM has had a
kernel update waiting for a reboot for over 7 days (`reboot_required`
role, `/run/reboot-required`); nothing reboots automatically. Every k3s CronJob is covered from kube-state-metrics (HI-114): `CronJobRunNotSucceeded` when its last scheduled run hasn't succeeded an hour after it started, `CronJobNotScheduled` when an unsuspended CronJob's next run is over an hour overdue. Grafana (`grafana.jkandler.de`) reads Prometheus, Blocky's
query-log Postgres and Loki. Its dashboards, generated by `k3s-apps`' `scripts/grafana-dashboards.py`: Overview (home, links to
the rest), Resources (host and nodes, apps → Pods), Kubernetes workloads, Services & certificates, Internet, Backups, DNS – Blocky
and DNS – Query log. Separately, [`homeserver-health-check`](https://github.com/KandlerLi/homeserver-health-check) (Route 53
health check + CloudWatch + SNS) alerts when the homeserver is unreachable
from outside, and [`aws-budget`](https://github.com/KandlerLi/aws-budget) alerts on cost.

## AWS and GitHub control plane

- One AWS account. Day-to-day operator identity is the IAM user `julian`
  (MFA, scoped write policy + `ViewOnlyAccess`, ADR 0018); root only for
  `terraform-state` applies.
- CI reaches AWS through GitHub OIDC with a separate plan and apply role
  per repo, all defined in [`repo-infra`](https://github.com/KandlerLi/repo-infra) (local apply only, ADR
  0010). All Terraform state is in the shared S3 bucket from
  [`terraform-state`](https://github.com/KandlerLi/terraform-state).
- Bulwark's two secrets live in SSM Parameter Store, the pilot of
  [ADR 0044](adr/0044-secrets-in-ssm-parameter-store.md) (live 2027-01-01).
  `secrets-manager` is applied locally only since then.
- All other secrets live in AWS Secrets Manager containers defined by
  [`secrets-manager`](https://github.com/KandlerLi/secrets-manager); values are seeded by hand and rotated per its
  `rotation-schedule.md`.
- GitHub repository settings, branch protection, Actions permissions and
  PR policy for every repo: [`repo-infra`](https://github.com/KandlerLi/repo-infra) `config.yml`. Public repos
  get branch protection (ADR 0022); `home-infra-ai-context` is archived.
  CI applies on merge with no approval step beyond the PR review.

## Known gaps

Open work is tracked privately. Notable standing gaps: no off-site backup; Stalwart
mail not backed up off the VM; the hardware watchdog did
not fire during the 2026-09-24 silent freeze.
