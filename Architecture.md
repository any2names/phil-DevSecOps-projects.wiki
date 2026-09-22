# Architecture

Three views: what gets built, how the pipeline gates it, and how a secret reaches the running process. Full diagrams also live in [`docs/architecture.md`](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/architecture.md).

## Infrastructure topology

Both clouds get the same shape — a public-facing hardened VM, a private subnet, and a secret store the VM reads via its own managed identity.

```mermaid
flowchart LR
  subgraph Azure
    direction TB
    ARG[Resource group] --> AVN[VNet 10.10.0.0/16]
    AVN --> ASN[Subnet 10.10.1.0/24]
    ASN --> ANSG[NSG: 443 from Internet<br/>22 from admin CIDRs<br/>catch-all deny]
    ASN --> AVM[Ubuntu 22.04 VM<br/>encryption at host<br/>user-assigned identity]
    AKV[Key Vault via ARM<br/>RBAC · purge protection<br/>public access disabled] -. Key Vault Secrets User .-> AVM
  end
  subgraph AWS
    direction TB
    VPC[VPC 10.20.0.0/16] --> SN[Subnet 10.20.1.0/24]
    SN --> SG[SG: 443 in<br/>22 per admin CIDR<br/>egress 443/80/53/123 only]
    SN --> EC2[Ubuntu 22.04 EC2<br/>IMDSv2 · encrypted gp3<br/>instance profile]
    VPC --> FL[Flow logs to CloudWatch<br/>KMS encrypted · 365 days]
    SM[Secrets Manager + CMK] -. GetSecretValue .-> EC2
  end
  Admin((Admin CIDR)) -- 22 --> AVM & EC2
  Internet((Internet)) -- 443 --> AVM & EC2
```

### The module contract

Every module family has an `azure/` and an `aws/` implementation sharing the same inputs, and both stacks emit **identical outputs**:

```
vm_public_ip · vm_private_ip · secret_store_id · secret_store_uri · identity_id
```

That contract is what makes everything above the modules cloud-agnostic — `platformctl ansible inventory` and both Ansible roles never branch on cloud except for the one secret-fetch call. See [ADR-0001](https://github.com/any2names/phil-DevSecOps-projects/blob/main/docs/adr/0001-multi-cloud-module-contract.md).

| Family | Azure | AWS |
|---|---|---|
| `network` | VNet, subnet, NSG + 3 rules, association | VPC, subnet, IGW, route table, SG + scoped rules, flow logs + KMS + IAM role |
| `compute` | Linux VM, NIC, public IP, user-assigned identity | EC2, EIP, instance profile, IAM role, KMS disk key, key pair |
| `secrets` | ARM-deployed Key Vault + RBAC role assignment | Secrets Manager secret + CMK + least-privilege role policy |

## Pipeline

```mermaid
flowchart LR
  PR[Pull request] --> Py[python: ruff · mypy · pytest 96%]
  PR --> TF[terraform: fmt · validate · test<br/>× azure,aws × dev,prod]
  TF --> Plan[terragrunt plan to JSON<br/>hermetic, no credentials]
  Plan --> OPA{OPA gate<br/>6 namespaces}
  PR --> Sec[security: checkov · tfsec<br/>gitleaks · trivy to SARIF]
  PR --> Ans[ansible: lint · Molecule<br/>converge · idempotence · verify]
  PR --> ARM[arm: arm-ttk]
  PR --> App[app: build · smoke · trivy image]
  OPA -->|deny| Block[PR blocked]
  Sec --> Tab[(Security tab)]
  Tag[tag v*] --> Rel[GHCR · cosign keyless<br/>SBOM · SLSA L3]
  Man[workflow_dispatch] --> Gate{env: prod<br/>required reviewer} --> OIDC[OIDC federation] --> Apply[terragrunt apply] --> Inv[generate inventory] --> Play[site.yml]
```

## Secret flow

No secret value ever exists in Terraform, in state, in the repo, or in a CI variable.

```mermaid
sequenceDiagram
  participant TF as Terraform
  participant KV as Key Vault / Secrets Manager
  participant OP as Operator (platformctl)
  participant VM as VM (managed identity)
  participant SVC as secure-api.service
  TF->>KV: create store, grant VM identity read-only
  Note over TF,KV: store created empty — no value in IaC or state
  OP->>KV: platformctl secrets rotate app --execute
  KV-->>OP: new version id (value never printed)
  SVC->>VM: ExecStartPre fetch-secret.sh (runs as root)
  VM->>KV: IMDS token then GET secret (Azure) / aws secretsmanager (AWS)
  KV-->>VM: value
  VM->>SVC: /etc/secure-api/env (0640 root:secure-api)
  SVC->>SVC: start as non-root; secret only in memory
```

The app never returns the secret — `/api/v1/status` exposes a keyed-HMAC fingerprint so rotation is observable without creating a brute-force oracle.

## Who owns what

| Component | Owns | Does not own |
|---|---|---|
| Terraform modules | resources, security defaults, input validation | environment values, state config |
| Terragrunt | env/cloud layering, provider + backend generation | resource definitions |
| ARM template | the Key Vault definition | who may read it (Terraform grants that) |
| OPA policies | what a plan is allowed to contain | how resources are built |
| Ansible | OS hardening, service deployment, secret fetch | provisioning |
| platformctl | orchestration, parsing, gating, reporting | any cloud resource definition |
| GitHub Actions | ordering, isolation, permissions, artifacts | logic — it delegates to platformctl and make |
