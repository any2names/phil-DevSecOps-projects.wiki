# secure-api-platform

A reference DevSecOps platform: a small FastAPI service deployed onto CIS-hardened VMs in **Azure and AWS** using Terraform/Terragrunt and an ARM template, configured by Ansible, orchestrated by a typed Python CLI (`platformctl`), and gated by OPA policy plus four security scanners in GitHub Actions.

The defining constraint: **every check runs with zero cloud credentials** — including a real `terragrunt plan` for all four cloud/environment combinations. Nothing in CI can touch a cloud account, yet the pipeline still proves the infrastructure is correct, policy-compliant, scanned and signed.

> This wiki is the orientation layer. It explains *why* things are shaped the way they are and links to the canonical files in [`main`](https://github.com/any2names/phil-DevSecOps-projects/blob/main) — it deliberately does not copy them, so it cannot drift.

## The 60-second tour

```bash
git clone https://github.com/any2names/phil-DevSecOps-projects
cd phil-DevSecOps-projects
make bootstrap                        # venv, editable installs, pre-commit hooks
.venv/bin/platformctl plan aws dev    # real plan: 25 resources, 16 policy checks, no credentials
.venv/bin/platformctl plan azure prod # 14 resources, same gate
make ci                               # everything CI runs that doesn't need Docker
```

## What's actually verified

| Layer | Evidence | Runs where |
|---|---|---|
| Python CLI | 84 tests, 96% coverage, `mypy --strict` clean | local + CI |
| Terraform modules | 11 `terraform test` runs, 24 assertions, mock providers | local + CI |
| Plans | 4 real `terragrunt plan`s (azure/aws × dev/prod) | local + CI |
| Policy | 27 Rego unit tests + the gate on real plan JSON | local + CI |
| Config management | ansible-lint (production profile) + Molecule converge/idempotence/verify | lint local, Molecule CI |
| Security | Checkov, tfsec, gitleaks, Trivy → merged SARIF → Security tab | local + CI |
| Container | build, smoke test, Trivy image scan | CI |
| ARM template | arm-ttk | CI |

All 9 CI jobs are green on `main`.

## Where to go next

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Topology, pipeline and secret-flow diagrams; who owns what |
| [Hermetic Plans](Hermetic-Plans) | How both clouds plan with no credentials — the least obvious part |
| [Policy as Code](Policy-as-Code) | The six OPA namespaces and how the gate works |
| [Security Controls](Security-Controls) | Threat model, control inventory, and the suppression register |
| [CI CD Pipeline](CI-CD-Pipeline) | Job graph, what blocks what, local vs CI |
| [platformctl CLI](platformctl-CLI) | Command reference |
| [Runbooks](Runbooks) | Deploy, rotate secrets, drift, compromised signing key |
| [Decision Log](Decision-Log) | The seven ADRs, with the reasoning in one line each |
| [Local Development](Local-Development) | Toolchain setup and make targets |

## Skills → artifacts

| Skill | Where it lives |
|---|---|
| Infrastructure as code | [`infra/terraform/modules`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/infra/terraform/modules) — 3 families × 2 clouds |
| Terraform / Terragrunt | [`infra/terragrunt.hcl`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/infra/terragrunt.hcl) |
| ARM templates | [`infra/arm/keyvault.json`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/infra/arm/keyvault.json), deployed *through* Terraform |
| Ansible | [`roles/harden`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/ansible/roles/harden), [`roles/app_deploy`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/ansible/roles/app_deploy) |
| Workflow orchestration | [`platformctl`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl) |
| Cloud-native automation | [`fetch-secret.sh.j2`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/ansible/roles/app_deploy/templates/fetch-secret.sh.j2) — identity-based secret fetch |
| GitHub Actions | [`.github/workflows`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.github/workflows) |
| Advanced Python | [`platformctl/platformctl`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl/platformctl) — 1,571 LOC, 20 modules |
| Secure by design | [Security Controls](Security-Controls) |
| Policy as code | [`policy/terraform`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform) |
| CI/CD with security | [`ci.yml`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.github/workflows/ci.yml) |
| Secrets / certs | [`secrets.py`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl/platformctl/secrets.py), [`certs.py`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl/platformctl/certs.py) |
| Supply chain | [`release.yml`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/.github/workflows/release.yml) — cosign, SBOM, SLSA |
