# Runbooks

Four operational procedures live in [`docs/runbooks/`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/runbooks). Summaries here; the files are canonical.

## [First deployment](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/runbooks/deploy.md)

One-time setup per cloud, then a manual apply. The prerequisites exist because nothing is stored in this repo:

- **Azure** — app registration with a federated credential for `repo:<owner>/<repo>:environment:prod`, Contributor + Key Vault Data Access Administrator, a state storage account, and three environment secrets.
- **AWS** — IAM OIDC provider, a role trusting the same subject, state bucket + lock table, `AWS_ROLE_ARN`, and a real Ubuntu 22.04 AMI id (the repo ships `ami-0123456789abcdef0` as a documented placeholder).
- **Both** — your admin egress CIDR in place of `203.0.113.0/24`, your SSH public key, and a `prod` environment with a required reviewer.

Then: Actions → **apply** → approve → download the inventory artifact → seed the secret → run `site.yml` → record a drift baseline.

## [Rotate the runtime secret](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/runbooks/rotate-secrets.md)

```bash
platformctl secrets rotate app             # dry run — reports what would change
platformctl secrets rotate app --execute   # new version; previous versions deprecated
ansible -i inventory/<cloud>-<env>.yml api -b -m systemd -a "name=secure-api state=restarted"
```

`ExecStartPre=fetch-secret.sh` re-reads the store on every start, so a restart is the whole rollout. Verify by watching `secret_fingerprint` change in `/api/v1/status`. Rollback: re-enable the previous version and restart — Azure keeps soft-deleted versions 90 days, AWS keeps `AWSPREVIOUS` for 24 hours.

Cadence: every 90 days, or immediately on suspected exposure.

## [Respond to drift](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/runbooks/respond-to-drift.md)

`platformctl drift <cloud> <env>` exits **2** when the plan would change anything relative to the accepted baseline. Triage by cause:

| Cause | Action |
|---|---|
| Console change by a human | Revert, or codify it in a PR. Never accept undocumented manual changes. |
| Provider default changed after an upgrade | Review, merge, then `--accept` to re-baseline. |
| Security-relevant (new ingress, encryption off) | Treat as an incident: check auditd / CloudTrail / Activity Log for *who*, revert via apply. |

## [Compromised signing identity](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/runbooks/revoke-signing.md)

Signing is keyless, so the "key" is the `release.yml` workflow identity. Response: freeze the workflow and tighten branch protection → find the affected window in the Rekor transparency log → publish affected digests in `SECURITY.md` so consumers can deny-list them → fix the cause, rotate maintainer credentials, re-tag and re-release.
