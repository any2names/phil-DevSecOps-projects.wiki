# Policy as code

Six OPA/Rego namespaces, 27 unit tests, evaluated by [Conftest](https://www.conftest.dev/) against real `terraform show -json` output. Checkov runs alongside for breadth; OPA holds the rules specific to this platform. Source: [`policy/terraform`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform).

## The namespaces

| Namespace | Enforces | File |
|---|---|---|
| `terraform.ingress` | Only 443 may be open to the internet — Azure NSG rules, AWS SG rules and legacy inline blocks | [ingress.rego](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/ingress.rego) |
| `terraform.encryption` | VM encryption at host, encrypted root volumes, CMK on secrets and log groups, KMS rotation | [encryption.rego](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/encryption.rego) |
| `terraform.tags` | `project`, `environment`, `owner`, `cost-center` on every taggable resource | [tags.rego](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/tags.rego) |
| `terraform.secrets` | No secret-value resources in IaC; no credential-shaped strings in any attribute | [secrets.rego](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/secrets.rego) |
| `terraform.instances` | Instance size allow-list per environment | [instances.rego](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/instances.rego) |
| `terraform.protection` | Prod never destroys stateful resources; ARM deployments stay `Incremental`; ≥30-day recovery windows | [protection.rego](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/protection.rego) |

## How the gate runs

`platformctl plan <cloud> <env>` does plan → JSON → Conftest → summary, and exits 1 on any `deny`:

```bash
$ platformctl plan aws prod
                     Plan: +25 ~0 -0 ±0
╭──────────────── Policy: PASS ────────────────╮
│ 16 checks passed                             │
╰──────────────────────────────────────────────╯
```

Conftest exits 1 when a policy fails, which is *data*, not an error — so the wrapper accepts exit codes {0,1} and turns failures into a typed result ([policy.py](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl/platformctl/policy.py)).

## It catches real things

This is not decoration. The first `prod` plan run through the gate failed:

```
FAIL  module.compute.aws_kms_key.disk deletion window must be >= 30 days in prod
FAIL  module.compute.aws_instance.this size "t3.small" is not in the prod allow-list
```

The KMS finding was a genuine gap — the disk key never set `deletion_window_in_days`, so it would have defaulted to 30 but was never *guaranteed* to. The module was fixed rather than the policy weakened.

## Writing a policy

1. Add `policy/terraform/<name>.rego` in package `terraform.<name>`, importing the shared helpers:

   ```rego
   package terraform.mypolicy
   import rego.v1
   import data.terraform.helpers

   deny contains msg if {
       some r in helpers.planned
       r.type == "aws_instance"
       # ...
       msg := sprintf("%s violates ...", [r.address])
   }
   ```

2. Add `<name>_test.rego` with at least one passing and one failing case.
3. `make policy-test` (runs `conftest verify` and a format check).

### Two plan-JSON traps

Both are handled once in [`helpers.rego`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/policy/terraform/helpers.rego) — reach for the helper rather than testing attributes directly:

- **Unknown values** live in `change.after_unknown`, not `change.after`. A value that is "known after apply" looks absent.
- **Explicit `null` is a defined value in Rego**, so `not r.change.after[attr]` does *not* fire for it. That distinction caused a genuine test failure during development; `helpers.missing(r, attr)` encodes the correct check:

  ```rego
  missing(r, attr) if {
      not has_value(r.change.after, attr)
      not r.change.after_unknown[attr]
  }
  has_value(obj, attr) if obj[attr] != null
  ```

Use `helpers.planned` (create/update) and `helpers.destroyed` (delete) rather than iterating `resource_changes` — they filter out no-ops and deletions that would otherwise produce false positives.
