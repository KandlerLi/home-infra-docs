# Runbook: Verify and Restore Backups

Every backup lives on `/mnt/red-hdd` on the homeserver (`current-state.md`,
"Backups"). This runbook has two parts: the **drill**, which proves the
backups are restorable without touching production, and the **restore**
procedures per backup for when they are needed.

Status: the drill passed on 2026-11-21 for all eight checks, including
`nextcloud-db` and `nextcloud-restic` on their first run (restic's first
full snapshot of the live data directory, before the cutover). The restore
procedures below have **not** been exercised end to end; each one restores
into production, so read it fully before starting. Vaultwarden's backup
has also been restored into a scratch instance and logged in to
(2026-11-29, below).

## Drill: prove the backups are restorable

Run from the laptop, in [`home-infra`](https://github.com/KandlerLi/home-infra) (prompts for the homeserver's sudo
password):

```bash
aws login    # optional: without it the Authelia key check is skipped
scripts/verify-backups.sh
```

It copies the newest backups into a root-only scratch directory under
`/mnt/red-hdd`, checks them, deletes the scratch directory, and prints one
PASS/FAIL line per check:

| Check | Proves |
| --- | --- |
| `authelia` | the newest backup decompresses to a sound SQLite database |
| `authelia-key` | the **current** storage encryption key decrypts it |
| `paperless` | every exported original exists and matches the checksum in `manifest.json` |
| `stalwart` | the newest tarball extracts and holds RocksDB's `CURRENT` and the generated config |
| `vaultwarden` | the newest snapshot passes `PRAGMA integrity_check` and holds at least one user |
| `vikunja` | the newest snapshot passes `PRAGMA integrity_check` and holds at least one task |
| `tickbook` | the newest snapshot passes `PRAGMA integrity_check` and holds at least one user |
| `nextcloud-db` | the newest Nextcloud `pg_dump` exists and `pg_restore` can list its tables |
| `nextcloud-restic` | the restic repository opens with its password file, the newest snapshot is under 26 h old and covers `/mnt/black-hdd/nextcloud`, and the newest dump restored out of it is readable |
| `borg` | the passphrase opens AIO's Borg repository and a file comes back intact from the newest archive (skipped once the repository is gone) |

Secrets (Borg passphrase, Authelia key, sudo password) go to the homeserver
on stdin only. Run the drill after any change to a backup job, after a key
rotation, and before risky hardware work (the SSD migration in the task
list, a disk swap).

**Where the keys are:**

- restic (Nextcloud since ADR 0033): `restic_password` in Secrets Manager
  (`home-infra/nextcloud-backup`); on the host as
  `/etc/nextcloud-restic/password` (`www-data`, `0400`). Without it the
  repository is unrestorable.
- Borg (Nextcloud AIO, until AIO is removed): `pass` entry `nc/backup` (verified by the drill on
  2026-10-26). AIO shows the passphrase only once at setup; without it the
  repository is unrestorable.
- Authelia: `authelia_storage_encryption_key` in Secrets Manager
  (`home-infra/authelia`). A backup is encrypted with the key that was live
  when it was taken. Backups from before a rotation need the previous key,
  which Secrets Manager keeps only as `AWSPREVIOUS` until the next write to
  that secret. The last rotation was 2026-10-25 22:37; Authelia backups are
  kept 14 days.

## Restore: Nextcloud (restic + database dump)

Nextcloud runs in k3s (ADR 0033). A restore needs three things: the data
directory (restic), the database and `config.php` (the CronJob's dump in
`/mnt/red-hdd/nextcloud-backup`, also inside every restic snapshot). The
cutover used the same mechanism with AIO's dump, rehearsed on 2026-11-21:
[migrate-nextcloud-to-k3s.md](migrate-nextcloud-to-k3s.md), steps 5–7.

1. Nextcloud into maintenance mode:
   `kubectl -n apps exec deploy/nextcloud -c nextcloud -- php occ maintenance:mode --on`.
2. **Files**, only if the data directory is damaged or lost. As
   `www-data` on the homeserver, with the repository's environment
   (`RESTIC_REPOSITORY=/mnt/red-hdd/nextcloud-restic`,
   `RESTIC_PASSWORD_FILE=/etc/nextcloud-restic/password`):
   `restic snapshots`, then
   `restic restore <id> --target / --include /mnt/black-hdd/nextcloud`.
   Restore into an empty or new directory first if part of it is still
   good.
3. **Database**: pick a dump `nextcloud-db-<UTC timestamp>.dump` (or
   restore one out of restic), then in a Job labelled
   `app: nextcloud-backup` like `restore-aio.yaml`: `DROP DATABASE
   nextcloud WITH (FORCE)`, `CREATE DATABASE nextcloud OWNER nextcloud`,
   `pg_restore --exit-on-error -d nextcloud <dump>`.
4. **`config.php`**, only if lost: the matching
   `nextcloud-config-<timestamp>.php` into the `nextcloud-html` volume's
   `config/` (as uid 33, mode `0640`).
5. `occ maintenance:mode --off`, `occ files:scan --all`, then log in and
   open a representative file.

## Restore: Nextcloud AIO (Borg), until AIO is removed

Into a fresh AIO instance (e.g. after a rebuild where `/mnt/black-hdd` was
lost). AIO's own restore flow does the work:

1. Bring up the mastercontainer (`site.yml`), open
   `https://192.168.178.100:8080` and choose to **restore a former AIO
   instance from backup**.
2. Backup location: `/mnt/red-hdd` (AIO appends `borg`; the repository is
   `/mnt/red-hdd/borg`). Passphrase: `pass show nc/backup`.
3. Pick the archive (newest unless the newest is the broken state) and let
   AIO restore. It restores the data, database and AIO configuration.
4. Check: log in, open a representative file, check the AIO interface
   shows all containers healthy.

## Restore: Authelia (TOTP, WebAuthn, consent)

The database lives in the PVC `authelia-data` in namespace `auth`
(local-path on `k3s-node-1`); the Pod mounts it at `/data/db.sqlite3`.
Steps 2 to 4 ran for real on 2026-10-27, when Authelia moved from
`default` to `auth` (tracker #32), with a copy of the live file instead
of a backup: TOTP login worked afterwards.

1. Pick the backup in `/mnt/red-hdd/authelia-backup`
   (`authelia-db-<YYYYmmdd-HHMMSS>.sqlite3.gz`). If it predates the last
   storage key rotation, set the Secrets Manager value back to the key
   from that time first, or re-encrypt the restored file with `authelia
   storage encryption change-key` afterwards.
2. Stop Authelia: `kubectl scale -n auth deployment authelia --replicas=0`
   (Terraform sets it back to 1 on the next `k3s-apps` apply).
3. On `k3s-node-1`, `gunzip -c` the backup over
   `/var/lib/rancher/k3s/storage/<authelia-data volume>_auth_authelia-data/db.sqlite3`
   (volume name: `kubectl get pvc -n auth authelia-data`), keeping the
   file's owner and mode (`nobody:nogroup`, `0644`). Remove any
   `db.sqlite3-wal`/`-shm` next to it first.
4. Start Authelia again (`kubectl scale -n auth ... --replicas=1` or re-run the
   `k3s-apps` apply) and check `authelia storage encryption check
   --config /config/configuration.yml` in the Pod reports `SUCCESS`, then
   log in with TOTP.

## Restore: Stalwart (mail)

`stalwart-backup` (`k3s-apps`, `argocd/stalwart/backup-cronjob.yaml`) runs at
03:15: it scales Stalwart to 0, tars its whole volume (`etc/` with the
generated config, `data/` with the RocksDB store) to
`/mnt/red-hdd/stalwart-backup/stalwart-<YYYYmmdd-HHMMSS>.tar.gz` and
scales it back to 1. 14 days are kept. If it ever fails before scaling
up, `StalwartDown` fires after 15 minutes:
`kubectl -n apps scale deploy/stalwart --replicas=1`.

Restore into the live volume (`/var/lib/k3s-apps-data/stalwart` on
`k3s-node-1`, a static PV from `k3s-bootstrap`):

1. `kubectl -n apps scale deploy/stalwart --replicas=0` and wait until
   its Pod is gone.
2. Copy the tarball to `k3s-node-1` (from the homeserver: `sudo cat`
   it into `ssh ... 'sudo tee /root/stalwart.tar.gz'`).
3. On `k3s-node-1`: move the current `etc` and `data` aside, then
   `tar -xzf /root/stalwart.tar.gz -C /tmp/s` and copy
   `/tmp/s/stalwart/.` into `/var/lib/k3s-apps-data/stalwart/` with
   `cp -a`. The files belong to uid/gid 2000.
4. `kubectl -n apps scale deploy/stalwart --replicas=1`, then log in to
   Bulwark and check the newest mail is there.

## Restore: Vaultwarden

`vaultwarden-backup` (`k3s-apps`, `argocd/vaultwarden/backup-cronjob.yaml`)
takes an online SQLite snapshot at 04:15 to
`/mnt/red-hdd/vaultwarden-backup/vaultwarden-db-<YYYYmmdd-HHMMSS>.sqlite3.gz`
(14 days kept). `db.sqlite3` is the whole state: attachments and Sends
are off, and Vaultwarden regenerates `rsa_key.pem` on start (that only
signs out the clients).

**Drill into a scratch instance** (done on 2026-11-29 with the
2026-11-29 04:15 backup: 1 user, 204 entries, all decrypted in the web
vault). It runs on the homeserver through the `docker` group, so it needs
no sudo, the backup never leaves the host, and production stays untouched:

1. Restore the newest backup into a throwaway volume and check it:

   ```bash
   docker volume create vw-drill
   docker run --rm --network none --read-only \
     -v /mnt/red-hdd/vaultwarden-backup:/backup:ro -v vw-drill:/data \
     python:3.15-alpine python3 -c '
   import glob, gzip, shutil, sqlite3
   f = sorted(glob.glob("/backup/vaultwarden-db-*.sqlite3.gz"))[-1]
   with gzip.open(f) as i, open("/data/db.sqlite3", "wb") as o: shutil.copyfileobj(i, o)
   c = sqlite3.connect("/data/db.sqlite3")
   print(f, c.execute("PRAGMA integrity_check").fetchone()[0],
         "users", c.execute("select count(*) from users").fetchone()[0],
         "ciphers", c.execute("select count(*) from ciphers").fetchone()[0])'
   ```

2. Start Vaultwarden (the live image tag from `deployment.yaml`) on
   localhost only, with SSO off so the master password logs in. The web
   vault refuses plain HTTP even on localhost, so give Rocket a one-day
   self-signed certificate:

   ```bash
   d=$(mktemp -d)
   openssl req -x509 -newkey rsa:2048 -nodes -days 1 -subj /CN=localhost \
     -addext subjectAltName=DNS:localhost -keyout "$d/key.pem" -out "$d/cert.pem"
   docker create --name vw-drill -p 127.0.0.1:8099:80 -v vw-drill:/data \
     -e DOMAIN=https://localhost:8099 \
     -e 'ROCKET_TLS={certs="/data/cert.pem",key="/data/key.pem"}' \
     -e SSO_ENABLED=false -e SIGNUPS_ALLOWED=false -e DISABLE_ICON_DOWNLOAD=true \
     ghcr.io/dani-garcia/vaultwarden:<live tag>
   docker cp "$d/cert.pem" vw-drill:/data/ && docker cp "$d/key.pem" vw-drill:/data/
   rm -rf "$d" && docker start vw-drill
   ```

3. From the laptop: `ssh -N -L 8099:127.0.0.1:8099 192.168.178.100`, open
   `https://localhost:8099` (not the IP), accept the certificate warning,
   log in with e-mail and master password in the **web vault** (the
   extension and apps reject the self-signed certificate), open a few
   entries. Change nothing.
4. Clean up: `docker rm -f vw-drill && docker volume rm vw-drill`.

**Restore into production** (not exercised yet). The data lives in the PVC
`vaultwarden-data` in namespace `apps` (local-path on `k3s-node-1`). The
Deployment sets `replicas: 1` and the apps Argo CD self-heals, so a plain
`kubectl scale` to 0 is undone at once:

1. In the apps Argo CD, turn off auto-sync for the `vaultwarden`
   Application, then `kubectl -n apps scale deploy/vaultwarden --replicas=0`
   and wait until the Pod is gone.
2. On `k3s-node-1`, move the current `db.sqlite3` (and any
   `db.sqlite3-wal`/`-shm`) aside in
   `/var/lib/rancher/k3s/storage/<vaultwarden-data volume>_apps_vaultwarden-data/`
   (volume name: `kubectl get pvc -n apps vaultwarden-data`), then
   `gunzip -c` the backup into `db.sqlite3` there, owned by `1000:1000`
   (the Pod's user).
3. Turn auto-sync back on. Argo CD scales back to 1. Log in through
   Authelia and check the newest entries.

## Restore: tickbook

`tickbook-backup` (`k3s-apps`, `argocd/tickbook/backup-cronjob.yaml`)
takes an online SQLite snapshot at 04:45 to
`/mnt/red-hdd/tickbook-backup/tickbook-db-<YYYYmmdd-HHMMSS>.sqlite3.gz`
(14 days kept). `tickbook.db` is the whole state. Production restore
works like Vaultwarden's above (not exercised yet), with these
differences: the Application, Deployment and PVC are named `tickbook`
and `tickbook-data`, the file is `tickbook.db` (move its `-wal`/`-shm`
aside too), and it is owned by `973:973`, the ids the Pod and the backup
share.

## Restore: Paperless

`document_exporter` mirrors everything (documents, metadata, users,
settings) into `/mnt/red-hdd/paperless-export` nightly. Restoring means
importing that into an **empty** Paperless instance (fresh database and
media), per Paperless-ngx's `document_importer` documentation:

1. Bring up Paperless from [`k3s-apps`](https://github.com/KandlerLi/k3s-apps) with empty `paperless-postgres` and
   `paperless-data` volumes and an empty `/mnt/black-hdd/paperless-media`.
2. Run `python3 manage.py document_importer <export dir>` in the Paperless
   container with the export mounted (the `paperless-export` PVC).
3. Check: document count matches the drill's count, open a few documents,
   search works.
