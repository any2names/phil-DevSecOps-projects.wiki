# Hermetic plans

The most unusual thing in this repository: **`terraform plan` runs against both clouds with no credentials at all**, so CI evaluates policy on what Terraform would genuinely do, for all four cloud/environment units. This page explains how, because the mechanism is not obvious and it has a real caveat.

## The problem

AWS is easy. The provider accepts `skip_credentials_validation`, `skip_requesting_account_id` and `skip_metadata_api_check`, so dummy keys plan fine.

Azure is not. The `azurerm` provider acquires a token **at configure time**, decodes its claims, then lists subscription resource providers. With no account it fails before evaluating a single resource:

```
Error: building account: could not acquire access token to parse claims:
clientCredentialsToken: received HTTP status 400 ... AADSTS700038:
00000000-0000-0000-0000-000000000000 is not a valid application identifier
```

Left there, the Azure half of the pipeline would be validate-only while AWS got a real policy gate — an asymmetry that would quietly weaken every Azure policy claim.

## The mechanism

When [`platformctl`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/platformctl/platformctl/terraform.py) detects no real credentials **and** `TG_BACKEND=local`, it injects a hermetic environment:

1. **`ARM_USE_CLI=true` with [`scripts/az-shim`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/scripts/az-shim/az) first on `PATH`.** The shim answers `az version`, `az account show`, `az account list` and `az account get-access-token` with a self-minted **unsigned** JWT. The provider only decodes the claims locally; signature verification happens at the Azure API, which a create-only plan never calls.
2. **`TC_TEST_VIA_VCR=1`** — the provider's own hook for recorded (VCR) tests — skips resource-provider registration and listing.

```python
def hermetic_env(repo_root: Path) -> dict[str, str]:
    shim = repo_root / "scripts" / "az-shim"
    return {
        "PATH": f"{shim}{os.pathsep}{os.environ.get('PATH', '')}",
        "ARM_USE_CLI": "true",
        "ARM_TENANT_ID": ZERO_GUID,
        "ARM_SUBSCRIPTION_ID": ZERO_GUID,
        "TC_TEST_VIA_VCR": "1",
        "AWS_ACCESS_KEY_ID": "hermetic-plan-only",
        ...
    }
```

## When it does *not* apply

The shim is a **test double**, and three independent conditions keep it away from anything real:

- any real credential present (`ARM_CLIENT_ID`, `ARM_USE_OIDC`, `ARM_USE_MSI`, `AWS_ACCESS_KEY_ID`, `AWS_ROLE_ARN`) → not hermetic
- `TG_BACKEND=remote` → not hermetic
- `apply.yml` sets both a real OIDC identity and the remote backend → never hermetic

Three unit tests pin exactly that behaviour, so a future change that leaks the shim into a credentialed run fails the suite:

```
test_base_env_hermetic_when_no_credentials
test_base_env_not_hermetic_with_real_credentials
test_base_env_not_hermetic_for_remote_backend
```

## The caveat, stated plainly

This depends on provider internals. If a future `azurerm` release validates tokens locally or drops `TC_TEST_VIA_VCR`, the Azure plan job breaks — and the fallback is `terraform validate` plus `terraform test` with mock providers, which already run and would still pass. That trade-off is recorded as an accepted risk in the [threat model](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/threat-model.md) and argued in [ADR-0007](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0007-hermetic-azure-plan.md).

A related constraint follows from it: **stacks must not use data sources that call the cloud API**, or the hermetic plan stops working. Keep lookups in variables.

## What it buys

| Without | With |
|---|---|
| Azure: validate only | Azure: 14 real planned resources, gated |
| AWS: 25 planned resources, gated | unchanged |
| Policies proven against fixtures | Policies proven against genuine plan JSON |
| Contributors need an Azure tenant | `git clone && make ci` |
