# ADR 0044: Secret values move from Secrets Manager to SSM Parameter Store

- Status: Proposed
- Date: 2027-01-01
- Deployment status: not started
- Touches: where secret values live (security invariant), IAM grants of every
  identity that reads them
- Would amend: ADR 0030 and ADR 0032 (the store they name)

## Context

Secrets Manager is the largest item on the AWS bill: $8.52 before tax in
December 2026, and about $7.60 a month for the 19 secrets that remain. It
charges $0.40 per secret and month. None of its paid features are used:
rotation runs through own scripts or by hand, and nothing is replicated or
shared across accounts.

Standard parameters in SSM Parameter Store cost nothing. A `SecureString` is
encrypted with KMS, IAM grants access per parameter, and External Secrets
Operator (ESO), Terraform, Ansible, boto3 and the AWS CLI can all read it.

Checked on 2027-01-01:

- **Size.** A standard parameter holds 4 KB. Every group fits except
  `home-infra/authelia` (5,373 bytes), of which the OIDC issuer key is 3,271.
  The next largest is `renovate/github-app` with 1,772.
- **Terraform can't manage a parameter without touching its value.** There is
  no empty container as in Secrets Manager. The AWS provider (6.75.0)
  decrypts the value on every refresh, also with the write-only `value_wo`
  argument. With `value_wo` it also sends an empty value when only the
  description changes.

## Decision

### 1. One standard `SecureString` per group

The group names stay, with the leading slash Parameter Store requires:
`home-infra/grafana` becomes `/home-infra/grafana`. The value stays the same
JSON object, encrypted with the AWS managed key `aws/ssm`.

The exception is Authelia: `authelia_oidc_issuer_private_key` moves to its own
parameter, `/home-infra/authelia-oidc-issuer`.

### 2. A catalog and a script instead of Terraform

[`secrets-manager`](https://github.com/KandlerLi/secrets-manager) stops being a
Terraform root. It keeps its runbooks and rotation schedule, and gets:

- a catalog file with every parameter's name, description and expected keys,
  never a value;
- one script that writes a parameter. It takes the value from stdin and
  refuses names outside the catalog, missing or unknown keys, and anything
  over 4 KB. Its `check` mode compares the catalog with the live parameters.

This is an exception to "live infrastructure changes only through Terraform".
It is narrow: values are already written outside Terraform today, and here the
parameter is nothing but its value.

Its CI apply, CI role and state go away.

### 3. IAM names exact parameters

Readers get `ssm:GetParameter` on the exact parameter ARNs they need today.
Parameter ARNs have no random suffix, so the wildcards at the end of today's
grants go. Only the operator gets `ssm:PutParameter`. No routine identity gets
`ssm:DeleteParameter`, because a deleted parameter can't be restored.

### 4. Both stores side by side, one group at a time

1. Catalog, script and the new read grants, next to the old ones.
2. A second `SecretStore` per namespace, `aws-parameter-store`.
3. Per group: copy the value without printing it, compare both copies, switch
   the consumers and their rotation script, check the app. No rotation of that
   group between copy and switch.
4. Bulwark goes first as the pilot, Authelia last.
5. After a week without problems, remove the old grants, then delete the
   secrets with their recovery window.

New access and removal of the old access never share an apply, the rule from
the move to Secrets Manager.

## Consequences

- About $9 a month less including tax. ESO's hourly reads, about 25,000 a
  month, cost at most $0.08 in KMS requests.
- **No recovery window.** Secrets Manager keeps a deleted secret for 7 days,
  Parameter Store does not. Overwriting is covered: the last 100 versions stay
  readable.
- **Broad read policies matter more.** AWS' managed `ReadOnlyAccess` includes
  `ssm:Get*`, so an identity holding it may read parameter values. It must not
  be attached to anything here. `GetSecretValue` was not part of it.
- **No plan shows drift.** The script's `check` mode replaces it and has to be
  run by hand.
- The change touches about ten repositories and takes several sessions, for
  roughly $110 a year.

## Rejected

- **Terraform in CI** (`aws_ssm_parameter`): the plan role, which runs on pull
  requests, could read every secret. Today no CI role of that repository can.
- **Terraform applied locally:** keeps values away from CI, but editing a
  description could damage the value.
- **Merging secrets in Secrets Manager:** saves $0.40 per merged secret, leaves
  the rest and gives consumers keys they don't need.
- **SOPS:** encrypted values in public Git again, readable forever if the key
  leaks, and every rotation needs a commit (also rejected in ADR 0032).
- **OpenBao:** another critical service to run, back up and unseal. With the
  homeserver down, nothing in AWS could read its secrets.
- **`pass`:** for the operator's laptop only (ADR 0030). The cluster, Lambda
  and CI would need the GPG key.
