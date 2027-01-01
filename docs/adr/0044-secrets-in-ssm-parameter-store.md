# ADR 0044: Secret values move from Secrets Manager to SSM Parameter Store

- Status: Accepted (2027-01-01)
- Date: 2027-01-01
- Deployment status: test passed and Bulwark pilot live since 2027-01-01
  ([`terraform-state#54`](https://github.com/KandlerLi/terraform-state/pull/54),
  [`secrets-manager#113`](https://github.com/KandlerLi/secrets-manager/pull/113),
  [`k3s-bootstrap#150`](https://github.com/KandlerLi/k3s-bootstrap/pull/150),
  [`k3s-apps#384`](https://github.com/KandlerLi/k3s-apps/pull/384)); the other
  groups are still in Secrets Manager
- Touches: where secret values live (security invariant), IAM grants of every
  identity that reads them
- Amends: ADR 0030 and ADR 0032 (the store they name)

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
  `home-infra/authelia` (5,373 bytes). The largest single value is its OIDC
  issuer key with 3,271.
- **Grouping only saved money.** The 19 groups hold 56 values. They were put
  together because each secret costs $0.40; parameters are free up to 10,000.
- **Terraform reads the value.** A parameter can't exist empty, unlike a
  Secrets Manager container. The AWS provider (6.75.0) decrypts the value on
  every refresh, also with the write-only `value_wo` argument, which only keeps
  it out of the state. With `value_wo` it also sends an empty value when only
  the description changes.

## Decision

### 1. One standard `SecureString` per value

Each value becomes its own parameter below its group's name, as a plain string
encrypted with the AWS managed key `aws/ssm`:

```text
/home-infra/authelia/session-secret
/home-infra/authelia/oidc-issuer-private-key
/home-infra/grafana/oidc-client-secret
```

Values that only work together stay one parameter holding a JSON object, so a
reader never gets one old and one new half: user name and password, access key
ID and secret key, GitHub App ID and private key. That makes 51 parameters.

### 2. Terraform creates them, applied locally

[`secrets-manager`](https://github.com/KandlerLi/secrets-manager) stays the
Terraform root that owns every entry, now as `aws_ssm_parameter`:

- `value_wo` with a placeholder, so no value reaches the state;
- `ignore_changes = all`, so Terraform never writes to a parameter after
  creating it;
- `prevent_destroy`.

The real value is written separately, as today. A plan still shows a missing
parameter. A changed description no longer reaches AWS; the one in Git counts.

The root is applied locally only, like `repo-infra` and `terraform-state`. Its
CI apply and AWS roles go away, and CI checks only formatting and syntax. The
operator, who reads and writes all values already, gets access to this root's
state. The runbooks and the rotation schedule, which already counts per value,
stay.

### 3. IAM grants by path or exact name

Readers get `ssm:GetParameter` on what they read today: a group's path
(`/home-infra/authelia/*`), or single parameters where they need only some.
Only the operator gets `ssm:PutParameter`. No routine identity gets
`ssm:DeleteParameter`, because a deleted parameter can't be restored.

### 4. Both stores side by side, one group at a time

1. **Test with a throwaway parameter** that never holds a real value: after
   its value and its description in Git change, a plan must show no changes
   and an apply must leave the value alone. If not, this ADR goes back to
   review before anything else is built.
2. **Pilot with Bulwark** (two values): read grant, a second `SecretStore`
   named `aws-parameter-store`, copy, switch. Then a few days of normal use,
   and a decision whether the rest follows.
3. **Per group:** copy the values without printing them, compare both copies,
   switch the consumers and their rotation script, check the app. No rotation
   of that group between copy and switch. Authelia goes last.
4. **After a week without problems** per group, remove its old grants, then
   delete the old secret with its recovery window.

New access and removal of the old access never share an apply, the rule from
the move to Secrets Manager.

## Consequences

- About $9 a month less including tax once every group has moved. Each group
  saves its share as soon as its old secret is deleted. ESO's hourly reads,
  about 41,000 a month, cost at most $0.13 in KMS requests.
- **Rotation touches one value.** No more reading, merging and writing back a
  JSON object, so a mistake can't damage a group's other values. Each value has
  its own history of up to 100 versions.
- **No recovery window.** Secrets Manager keeps a deleted secret for 7 days,
  Parameter Store does not.
- **New secrets need a local apply** instead of a merge.
- **Broad read policies matter more.** AWS' managed `ReadOnlyAccess` includes
  `ssm:Get*`, so an identity holding it may read parameter values. It must not
  be attached to anything here. `GetSecretValue` is not part of it.
- The change touches about ten repositories and takes several sessions, for
  roughly $110 a year.

## Rejected

- **Terraform applied by CI:** the plan role, which runs on pull requests,
  could read every secret. Today no CI role of that repository can.
- **A catalog and a script instead of Terraform:** an exception to the rule
  that live infrastructure changes only through Terraform, without need.
- **One parameter per group:** a smaller change, but it keeps the JSON objects
  that only existed to save money, and Authelia would need a split anyway.
- **Merging secrets in Secrets Manager:** saves $0.40 per merged secret, leaves
  the rest and gives consumers values they don't need.
- **SOPS:** encrypted values in public Git again, readable forever if the key
  leaks, and every rotation needs a commit (also rejected in ADR 0032).
- **OpenBao:** another critical service to run, back up and unseal. With the
  homeserver down, nothing in AWS could read its secrets.
- **`pass`:** for the operator's laptop only (ADR 0030). The cluster, Lambda
  and CI would need the GPG key.
