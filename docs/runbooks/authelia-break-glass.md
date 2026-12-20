# Runbook: Regain Access to Authelia

For a lost phone, a lost security key, or a forgotten password.
Vaultwarden, Nextcloud, Paperless, Grafana and the other SSO apps log in
only through Authelia, so losing it locks all of them. `kubectl` and AWS
do not depend on Authelia; they are the way back in.

Status: written 2026-12-20 against Authelia 4.39.28. The commands' syntax
is checked in the running Pod, but neither procedure has been exercised
yet. Record the date here after each drill:

| Drill | Last run |
| --- | --- |
| A3, both second factors lost | never |
| B, forgotten password | never |

## What you need

| For | Needs |
| --- | --- |
| Any `kubectl` step | The laptop, with the SSH tunnel to the k3s API server; the home LAN or the [VPN](fritzbox-wireguard-vpn.md) |
| Registering a factor | The mailbox in `users_database.yml`: Authelia sends a one-time code there. It is hosted outside this homelab, so it works without Authelia |
| A new password | `aws login` as the IAM user `julian`, which may write `home-infra/authelia` |

Open the tunnel first:

```bash
ssh -f -N -o ExitOnForwardFailure=yes -L 6443:192.168.101.10:6443 julian@192.168.178.100
export KUBECONFIG=$HOME/.kube/k3s-node-1.yaml
kubectl -n auth get pods
```

`aws login` asks for `julian`'s own MFA code, which is on the phone. If
the phone is gone, sign in to the AWS console as root with the security
key, remove the old MFA device under IAM → Users → `julian` → Security
credentials, and assign a new one.

## A. Lost second factor

### A1. Phone lost, security key still there

1. Log in at `https://auth.jkandler.de` with password and security key
   ("Methods" → "Security Key" if it asks for a one-time password).
2. Under Settings → Two-Factor Authentication, delete the one-time
   password and register it again on the new phone.

### A2. Security key lost, phone still there

1. Log in with password and one-time password.
2. In the same settings page, delete the lost key's WebAuthn credential
   and register the replacement.

If the website is not usable, delete the key by its description:

```bash
kubectl -n auth exec deploy/authelia -c authelia -- \
  authelia storage user webauthn list --config /config/configuration.yml
kubectl -n auth exec deploy/authelia -c authelia -- \
  authelia storage user webauthn delete julian --description yubikey-1 \
  --config /config/configuration.yml
```

### A3. Both lost

Until step 4 is done, the password and the mailbox alone protect the
account, so go through the steps in one sitting.

1. Take a backup and wait for it to finish:

   ```bash
   job="authelia-backup-manual-$(date +%Y%m%d%H%M%S)"
   kubectl -n auth create job --from=cronjob/authelia-backup "$job"
   kubectl -n auth wait --for=condition=complete --timeout=120s "job/$job"
   ```

2. Delete both factors:

   ```bash
   kubectl -n auth exec deploy/authelia -c authelia -- \
     authelia storage user totp delete julian --config /config/configuration.yml
   kubectl -n auth exec deploy/authelia -c authelia -- \
     authelia storage user webauthn delete julian --all --config /config/configuration.yml
   ```

3. Log in at `https://auth.jkandler.de` with the password.
4. Register a one-time password and every security key at hand, confirming
   with the code from the mailbox.
5. Log in once in a private window with each factor.

If it goes wrong, restore the backup from step 1:
[Restore: Authelia](verify-backups.md#restore-authelia-totp-webauthn-consent).

### If the device was stolen

Deleting a factor does not end sessions that are already open. They live
in the Redis sidecar and survive a Pod restart. End all of them, which
logs everyone out of the portal:

```bash
kubectl -n auth exec deploy/authelia -c redis -- redis-cli -h 127.0.0.1 flushall
```

Apps that keep their own session after the SSO login stay signed in; end
those in the app.

## B. Forgotten password

The "Reset password" link on the login page does not work here: Authelia
would have to write `users_database.yml`, which is mounted read-only from
Secrets Manager.

1. Generate the hash. The command prompts for the new password, so it
   stays out of the shell history:

   ```bash
   kubectl -n auth exec -it deploy/authelia -c authelia -- \
     authelia crypto hash generate argon2
   ```

2. Write it to Secrets Manager. Paste only the digest, from `$argon2id$`
   on, without the `Digest: ` label. The rest of the group stays
   untouched, and nothing is written unless the digest looks right:

   ```bash
   aws login    # IAM user julian
   ```

   ```bash
   bash -c '
     set -euo pipefail
     read -rp "Digest: " hash
     [[ $hash == "\$argon2id\$"* ]] || { echo "not an argon2id digest" >&2; exit 1; }
     id=home-infra/authelia region=eu-central-1
     old=$(aws secretsmanager get-secret-value --region $region --secret-id $id \
       --query SecretString --output text)
     new=$(jq -ce --arg h "$hash" \
       "if has(\"authelia_admin_password_hash\") then .authelia_admin_password_hash = \$h else error(\"key missing\") end" \
       <<<"$old")
     aws secretsmanager put-secret-value --region $region --secret-id $id \
       --secret-string file:///dev/stdin --query VersionId --output text <<<"$new"
   '
   ```

3. Sync it into the cluster. Reloader then restarts Authelia:

   ```bash
   kubectl -n auth annotate externalsecret authelia-users \
     force-sync=$(date +%s) --overwrite
   kubectl -n auth get pods -l app=authelia -w
   ```

4. When the new Pod is `2/2 Running`, log in in a private window.

If the login fails, the previous hash is still in Secrets Manager as
version stage `AWSPREVIOUS`, until the next write to that secret.

## Drills

- **B** is harmless: hash the *current* password again. The salt makes it
  a new digest, so the whole path runs, and the password stays the same.
- **A3** really deletes both factors. Run it with phone, security key and
  mailbox at hand, and keep a logged-in browser window open.
