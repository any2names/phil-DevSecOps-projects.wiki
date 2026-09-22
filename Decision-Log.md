# Decision log

Seven ADRs in [`docs/adr/`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr). Each records the decision *and* what it costs — the consequences sections are the useful part.

| # | Decision | Core reasoning |
|---|---|---|
| [0001](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0001-multi-cloud-module-contract.md) | One variable/output contract across Azure and AWS modules | Cloud-specific modules are unavoidable; cloud-specific *callers* are not. Identical stack outputs keep `platformctl` and Ansible cloud-agnostic, and a third cloud becomes an implementation against a known contract. |
| [0002](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0002-terragrunt-over-workspaces.md) | Terragrunt instead of Terraform workspaces | Workspaces share one backend and one provider block and make "which environment am I in" implicit. The unit path `envs/<env>/<cloud>` encodes it explicitly; units shrink to a few lines of inputs. |
| [0003](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0003-opa-conftest-over-sentinel.md) | OPA/Rego via Conftest for policy | Sentinel needs Terraform Cloud/Enterprise — unrunnable locally or in plain Actions. Checkov's custom rules are too weak for cross-resource logic like "prod may not destroy stateful resources". |
| [0004](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0004-validate-only-ci.md) | CI validates and plans; it never applies | Anyone can clone and verify with zero accounts and zero cost. The badge proves correctness and policy compliance, **not** that resources exist — stated explicitly so it is never oversold. |
| [0005](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0005-keyless-cosign.md) | Keyless signing with cosign + GitHub OIDC | A long-lived signing key would be the one stored secret in a repo whose whole premise is not storing them. Trade-off: verification depends on public Sigstore infrastructure. |
| [0006](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0006-arm-wrapped-in-terraform.md) | Key Vault as ARM, deployed through Terraform | An ARM file nothing deploys is a demo, not infrastructure. Key Vault is where ARM's coverage is strongest; Terraform wraps it, decodes its outputs and layers the RBAC grant on top. |
| [0007](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0007-hermetic-azure-plan.md) | Hermetic Azure plan via an `az` CLI shim | Without it the Azure half of the pipeline would be validate-only while AWS got a real policy gate. Depends on provider internals; the fallback is documented. See [Hermetic Plans](Hermetic-Plans). |

## Decisions made during implementation

Not every choice warranted an ADR, but three changed the design:

- **Runtime base image: distroless → `python:3.11-slim`.** Distroless lagged Debian security fixes by 19 fixable HIGH CVEs and failed the Trivy gate. The replacement applies security upgrades at build time, drops `pip`/`setuptools`, and runs non-root. See [Security Controls](Security-Controls).
- **Secret fingerprint: SHA-256 → keyed HMAC.** A truncated hash of a low-entropy secret is a brute-force oracle. Now `HMAC(secret, constant)` with a 16-character minimum.
- **App Python floor: 3.11 → 3.10.** Ubuntu 22.04's system interpreter is 3.10 and Molecule caught it — the container still runs 3.11.
