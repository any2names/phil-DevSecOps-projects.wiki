# platformctl CLI

The orchestration layer: 20 modules, 1,571 lines, 84 tests, 96% coverage, `mypy --strict` clean. Source: [`platformctl/platformctl`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl/platformctl).

Two design rules make it testable without any cloud account:

- **Every external process call** goes through `proc.run()` — uniform logging, timing, and a typed `ToolError` carrying argv, exit code and stderr.
- **Every cloud call** goes through a `CloudAdapter` — `fake` (in-memory, used by tests and CI), `azure`, `aws`. SDK imports are lazy, so the azure/aws packages need not be installed to run the suite.

## Commands

| Command | Purpose | Exit codes |
|---|---|---|
| `plan <cloud> <env> [--no-policy]` | terragrunt plan → JSON → change table → OPA gate | 1 on policy deny |
| `scan [--fail-on high] [--tool …]` | Checkov, tfsec, gitleaks, Trivy → one merged SARIF | 1 at/above threshold |
| `drift <cloud> <env> [--accept] [--report f.md]` | plan vs last accepted baseline, markdown report | **2** on drift |
| `ansible inventory <cloud> <env>` | Terraform outputs → `ansible/inventory/<cloud>-<env>.yml` | — |
| `secrets rotate <name> [--execute]` | new version, deprecate previous; **dry-run by default** | — |
| `secrets list <name>` | version history (values never shown) | — |
| `certs check [--warn-days N] [--no-probe]` | store certificates + live TLS probes | 1 if expiring |
| `sbom <image>` / `sign <image>` / `verify <image>` | syft SBOM, cosign keyless sign/attest, verify by OIDC identity | 1 if unverified |
| `actions pin [--check]` | SHA-pin workflow `uses:` references | 1 if unpinned |

## Examples

```bash
# Real plan against both clouds, no credentials needed
platformctl plan aws dev
platformctl plan azure prod

# Normalise four scanners into one SARIF and gate on severity
platformctl scan --fail-on high --out results.sarif

# Rotation is dry-run unless you mean it
platformctl secrets rotate app            # reports what would change
platformctl secrets rotate app --execute  # writes a new version, deprecates the old

# Drift returns 2 so cron/alerting can distinguish it from an error
platformctl drift aws prod --report drift.md || [ $? -eq 2 ] && echo "drift detected"
```

## Configuration

[`platformctl.toml`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl.toml) at the repo root, discovered by walking up from the working directory:

```toml
adapter = "fake"            # fake | azure | aws
infra_dir = "infra"
policy_dir = "policy/terraform"
warn_days = 30

[secret_policy]
length = 40                 # minimum 16, validated by pydantic
alphabet = "ABC...xyz0123456789-_"

[[cert_targets]]
host = "example.com"
```

## Notable implementation details

- **SARIF normalisation** — four scanners with four different severity conventions collapse into one `Finding` model, mapping `security-severity` scores (≥9 critical, ≥7 high, ≥4 medium) and falling back to SARIF `level`.
- **Stale-report guard** — scanner reports are deleted before each run. Without it a tool that fails to produce output leaves the previous run's SARIF in place and the gate silently passes stale data. There is a regression test for exactly that.
- **Property tests** — `hypothesis` drives the plan-JSON parser, asserting the action counters always sum to the number of resource changes across arbitrary action combinations.
- **Secret values are never printed**, not even in `--verbose`; rotation reports version ids and counts only.
