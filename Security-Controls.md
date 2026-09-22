# Security controls

The full STRIDE table lives in [`docs/threat-model.md`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/threat-model.md). This page is the practical view: what is enforced, where, and — just as important — what is deliberately *not* enforced and why.

## Enforced automatically

| Control | Mechanism | Where |
|---|---|---|
| No secrets in git | gitleaks, pre-commit **and** CI over full history | [.gitleaks.toml](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.gitleaks.toml) |
| No secret values in IaC | OPA `terraform.secrets` — denies secret-value resources and credential-shaped strings anywhere in a plan | [secrets.rego](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/secrets.rego) |
| No long-lived cloud credentials | OIDC federation only; CI has no cloud secret of any kind | [apply.yml](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.github/workflows/apply.yml) |
| Supply-chain pinning | every `uses:` pinned to a 40-char SHA, enforced by `platformctl actions pin --check` in CI | [actions.py](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl/platformctl/actions.py) |
| Least-privilege CI | `permissions: {}` at workflow level, minimal grants per job | [.github/workflows](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.github/workflows) |
| Image integrity | cosign keyless signature + SPDX SBOM + SLSA L3 provenance | [release.yml](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.github/workflows/release.yml) |
| Host hardening | SSH key-only + `AllowUsers`, auditd, fail2ban, sysctl, unattended upgrades, legacy package removal | [roles/harden](https://github.com/any2names/phil-DevSecOps-projects/blob/main/ansible/roles/harden) |
| Service confinement | `ProtectSystem=strict`, `NoNewPrivileges`, empty `CapabilityBoundingSet`, syscall filter, non-root | [secure-api.service.j2](https://github.com/any2names/phil-DevSecOps-projects/blob/main/ansible/roles/app_deploy/templates/secure-api.service.j2) |
| Network exposure | only 443 from the internet; SSH from admin CIDRs; egress limited to 443/80/53/123; catch-all deny | network modules |
| Credential theft from IMDS | IMDSv2 required, hop limit 1 (AWS); read-only user-assigned identity (Azure) | compute modules |
| Secret disclosure via API | app returns a **keyed-HMAC fingerprint**, never the secret; `Cache-Control: no-store`; OpenAPI disabled | [main.py](https://github.com/any2names/phil-DevSecOps-projects/blob/main/app/src/secure_api/main.py) |

### One worked example

The status endpoint originally returned `sha256(secret)[:12]`. A security review flagged it: a truncated hash of a low-entropy secret is a brute-force oracle. It became `HMAC(secret, constant)` plus a 16-character minimum:

```python
# Rotation marker, not a hash of the secret: keyed HMAC over a constant, so the
# fingerprint changes when the secret does but cannot be used as a brute-force
# oracle against short inputs (min length 16 is enforced in settings).
fingerprint = hmac.new(cfg.secret.encode(), b"secure-api/fingerprint", hashlib.sha256)
```

## Suppression register

Every suppression carries an inline justification — that rule is in [CONTRIBUTING.md](https://github.com/any2names/phil-DevSecOps-projects/blob/main/CONTRIBUTING.md) and the scanners run with no blanket excludes. The complete list:

| Rule | Where | Why |
|---|---|---|
| `CKV_AZURE_119`, `AVD-AZU-0076` | compute/azure | The VM serves 443 directly. A bastion/private-endpoint variant is future work, recorded as an accepted risk. |
| `AVD-AZU-0068` | compute/azure | The NSG is associated at **subnet** level (the recommended pattern), not the NIC. |
| `CKV2_AWS_5` | network/aws | The SG *is* attached — by `modules/compute/aws`. Checkov cannot see across modules. |
| `CKV2_AWS_64` (×3) | all KMS keys | The default key policy (account root only) is intentional; an explicit policy needs an account id, which a hermetic plan does not have. |
| `CKV2_AWS_57` | secrets/aws | Rotation is performed by `platformctl secrets rotate`, not a rotation Lambda. |
| `AVD-AWS-0104` | network/aws | Egress destination cannot be narrowed for public package mirrors and cloud APIs — **ports** are restricted instead (443/80/53/123). |
| `aws-iam-no-policy-wildcards` | network/aws | CloudWatch log *streams* live under `<log-group-arn>:*`; the group itself is exact. |
| `CKV_GHA_7` | apply.yml | `workflow_dispatch` inputs select a Terragrunt unit; they cannot alter the build. |
| `CKV_GHA_3` | ci.yml smoke test | False positive: `curl` targets localhost and `secret_configured` is a JSON field name. |
| `AVD-AZU-0013` | arm/keyvault.json | False positive: the template sets `networkAcls.defaultAction = Deny` **and** `publicNetworkAccess = Disabled`; Trivy's ARM adapter does not resolve the nested object. |

## A deliberate trade-off worth reading

The runtime image is **not** distroless, even though distroless is the usual "most secure" answer. When the image was built on `gcr.io/distroless/python3-debian12:nonroot`, Trivy found **19 fixable HIGH CVEs** in that base — it lagged Debian security fixes. The image moved to a digest-pinned `python:3.11-slim` that applies security upgrades at build time, drops `pip`/`setuptools`, runs as a non-root uid and ships a `HEALTHCHECK`. Result: **0 vulnerabilities** at the gate.

A scan that passes beats a smaller attack surface that doesn't.

## Accepted risks

- Single VM per cloud, no HA — reference platform, not a production SLA.
- Self-signed TLS when no domain is configured; the ACME path exists and activates when `app_deploy_domain` is set.
- Public IP on the VM (see suppressions above).
- The hermetic Azure plan depends on provider internals — see [Hermetic Plans](Hermetic-Plans).
