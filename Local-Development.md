# Local development

Everything except Docker- and PowerShell-dependent steps runs locally, with no cloud account.

## Setup

```bash
git clone https://github.com/any2names/phil-DevSecOps-projects
cd phil-DevSecOps-projects
make bootstrap   # .venv, editable installs of platformctl + app, pre-commit hooks
```

### Toolchain

```bash
brew install hashicorp/tap/terraform terragrunt conftest gitleaks tfsec trivy opa cosign syft
uv tool install checkov     # or: pipx install --backend pip checkov
```

| Tool | Minimum | Why |
|---|---|---|
| Python | 3.12 | `platformctl` (the app itself supports 3.10+) |
| Terraform | **1.7** | `terraform test` with `mock_provider` |
| Terragrunt | 1.x | env/cloud layering |
| conftest / opa | current | policy gate and unit tests |
| checkov, tfsec, gitleaks, trivy | current | the scan gate |

> If Homebrew already has the core-tap `terraform`, run `brew uninstall terraform` before installing `hashicorp/tap/terraform` — the two taps conflict.

## Make targets

| Target | Does |
|---|---|
| `make bootstrap` | venv, dependencies, pre-commit hooks |
| `make lint` | ruff check, ruff format --check, mypy --strict |
| `make test` | pytest with coverage (fails under 85%) |
| `make tf-fmt` / `tf-validate` / `tf-test` | Terraform formatting, validation, module tests |
| `make policy-test` | `conftest verify` + policy format check |
| `make ansible-lint` | production profile |
| `make molecule` | full converge/idempotence/verify — **skips with a message if Docker is absent** |
| `make scan` | all four scanners → merged SARIF |
| `make arm-check` | ARM JSON syntax |
| `make ci` | everything above that can run locally |

## Working on each layer

```bash
# Python
.venv/bin/pytest platformctl/tests -q
.venv/bin/pytest --cov --cov-report=term-missing

# Terraform — a single module
cd infra/terraform/modules/network/aws
terraform init -backend=false && terraform test

# A real plan with the policy gate (no credentials)
.venv/bin/platformctl plan azure dev

# Policy
conftest verify -p policy/terraform
conftest test .platformctl/plans/aws-dev.json -p policy/terraform --all-namespaces

# Ansible
cd ansible && ../.venv/bin/ansible-lint
```

## What CI catches that you cannot locally

Without Docker: Molecule (converge, **idempotence**, verify), the container build and image scan. Without PowerShell: arm-ttk. Idempotence in particular is easy to break and invisible locally — a task that reports `changed` on every run fails only in CI.

## Conventions

- Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `test:`, `chore:`).
- Test first, then implementation.
- `make ci` green before opening a PR.
- Any scanner suppression carries a one-line justification inline — see the register in [Security Controls](Security-Controls).
