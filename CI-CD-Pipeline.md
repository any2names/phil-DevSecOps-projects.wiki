# CI/CD pipeline

Three workflows, six files (three are reusable), 14 distinct actions — all SHA-pinned. Source: [`.github/workflows`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.github/workflows).

## ci.yml — every PR and push to main

Nine jobs, all blocking. Fan-out is deliberate: a Terraform failure should not hide an Ansible failure.

| Job | Does | Fails on |
|---|---|---|
| `python` | ruff, `ruff format --check`, `mypy --strict`, pytest + coverage | any lint/type error, test failure, coverage < 85% |
| `terraform` (×4) | fmt, validate, `terraform test`, real `terragrunt plan`, OPA gate — matrix over azure/aws × dev/prod | unformatted HCL, invalid config, failed assertion, policy `deny` |
| `security` | Checkov, tfsec, gitleaks, Trivy → merged SARIF → Security tab; verifies actions are SHA-pinned | any finding ≥ HIGH, or an unpinned action |
| `arm` | JSON syntax + arm-ttk | template test failure |
| `ansible` | ansible-lint (production profile), Molecule converge → idempotence → verify | lint violation, non-idempotent task, failed assertion |
| `app` | build image, run it, smoke-test `/healthz` and `/api/v1/status`, Trivy image scan | build failure, unhealthy service, fixable HIGH/CRITICAL CVE |

The matrix means a policy change is evaluated against **four** real plans, and the `prod` units exercise the stricter rules (instance allow-list, deletion windows, stateful-destroy protection).

## release.yml — on `v*.*.*` tags

```
build → GHCR → syft SBOM → cosign sign (keyless, OIDC) → cosign attest → platformctl verify
     └→ slsa-github-generator → SLSA L3 provenance
```

No signing key exists to steal or rotate: the identity *is* the workflow, via Sigstore Fulcio + Rekor ([ADR-0005](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0005-keyless-cosign.md)). The SLSA generator is referenced **by tag** on purpose — it rejects SHA pins — and `platformctl actions pin` skips it explicitly.

> Not yet exercised: no `v*` tag has been pushed. Tag `v0.1.0` to run it end to end.

## apply.yml — manual only

`workflow_dispatch` with cloud/environment inputs, bound to a GitHub environment with a **required reviewer**, authenticating by OIDC federation. It plans (with the policy gate) before applying, then generates the Ansible inventory from Terraform outputs.

**It cannot run in this repository as published** — it needs the one-time account setup in [deploy.md](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/runbooks/deploy.md). That is the whole point of [ADR-0004](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0004-validate-only-ci.md): the green badge proves correctness and policy compliance, never that resources exist.

## Local vs CI

`make ci` runs everything that does not need Docker and reports what it skipped rather than silently passing:

```
$ make ci
84 passed · Success! 2 passed (×6 modules) · 27 policy tests passed
Passed: 0 failure(s) — ansible-lint production profile
SKIP: molecule (docker not available)
CI (local subset) passed
```

| Check | Local | CI |
|---|---|---|
| Python, Terraform, policy, ansible-lint, scanners | yes | yes |
| Molecule, container build + image scan, arm-ttk | Docker/pwsh only | yes |
| cosign / SBOM / SLSA | no | on tag |

## Supply-chain hygiene

`platformctl actions pin` resolves each `uses:` to a commit SHA and keeps the tag as a trailing comment; `--check` fails CI if anything drifts back to a mutable ref:

```yaml
- uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
```

It dereferences annotated tags to the underlying commit (a subtlety that silently produces wrong pins if missed) and skips `slsa-framework/slsa-github-generator`. Dependabot watches actions, pip, Docker and Terraform weekly.
