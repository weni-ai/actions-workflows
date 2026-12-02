# Data Model: Fix AWS probe auth and skip unused secret parameters

**Feature**: `003-fix-probe-ssm` | **Date**: 2026-12-02

Logical entities for this fix (no persistent database). Values exist only in the Actions job environment / step outputs.

## Entities

### CredentialMode

| Field | Type | Rules |
|-------|------|-------|
| value | enum: `cognito` \| `role` \| `none` | Resolved from presence of ROLE_ARN + Cognito pool |
| role_arn_present | boolean | Non-empty `secrets.ROLE_ARN` (probes) or input/secret ROLE_ARN (reusable) |
| cognito_pool_present | boolean | Non-empty pool from secret and/or vars (probes); input/secret/vars (reusable) |

**Resolution**:
1. `role_arn_present` ∧ `cognito_pool_present` → `cognito`
2. `role_arn_present` ∧ ¬`cognito_pool_present` → `role`
3. Otherwise → `none`

**Relationships**: Selects ProbeAuthPath; reusable workflow already exposes equivalent via `aws_credential_type` setup output.

---

### ProbeGate

| Field | Type | Rules |
|-------|------|-------|
| trusted_event | boolean | Same-repo PR, default-branch push, or `workflow_dispatch`; not fork |
| credential_mode | CredentialMode.value | From resolution above |
| run | boolean | `true` only when trusted ∧ mode ≠ `none` ∧ (mode `role` ⇒ ROLE_ARN) ∧ (mode `cognito` ⇒ ROLE_ARN ∧ pool) |

**Transitions**:
- Start → evaluate fork/event → if untrusted: `run=false`
- Else resolve CredentialMode → if `none` or Cognito missing pool: `run=false`
- Else `run=true` → authenticate → allow/deny probe steps
- Auth failure after `run=true` (Cognito or role): **terminal fail** (no return to skip)

---

### SecretStoreBinding

Named setup secret that may be sourced from input, GitHub secret, or SSM.

| Field | Type | Rules |
|-------|------|-------|
| name | enum | `encode_secret`, `vcs_token`, `registry_username`, `registry_password`, `registry_url` |
| override_value | string \| empty | Input and/or GitHub secret; wins over SSM |
| ssm_path | string \| empty | Workflow input default; empty ⇒ never fetch SSM |
| needed | boolean | True iff equivalent non-dry-run path consumes this value (see research need-gate table) |
| resolved_value | string \| empty | Final value after precedence |
| fetch_attempted | boolean | True only when needed ∧ override empty ∧ ssm_path non-empty ∧ ROLE_ARN present |
| fetch_status | enum: `skipped` \| `ok` \| `soft_fail` | `soft_fail` ⇒ resolved_value empty + warning logged |

**Validation**:
- `fetch_attempted` must be false when `needed` is false (SC-003).
- Soft-fail log must not contain `resolved_value` or raw SSM payload.
- Default `registry_password.ssm_path` remains `/cloud/registry/PASSWORD`.

**Relationships**: `registry_password.needed` depends on whether username/password RegistryLoginPath would apply.

---

### RegistryLoginPath

| Field | Type | Rules |
|-------|------|-------|
| kind | enum: `role` \| `username_password` \| `none` | Derived from ROLE_ARN + username emptiness |
| username_nonempty | boolean | After overrides / configured SSM username path presence |

**Rules**:
- `username_password` when username would be non-empty → password may be need-gated true.
- `role` when ROLE_ARN present and username empty → password needed = false.
- Dry-run does not force `none` for need assessment (need uses equivalent non-dry-run kind).

---

### SoftFailEvent

| Field | Type | Rules |
|-------|------|-------|
| parameter_name | string | SSM path attempted |
| reason_class | enum: `AccessDenied` \| `ParameterNotFound` \| `other` | Mapped from AWS CLI error text |
| logged | boolean | Must be true on soft_fail |
| secret_leaked | boolean | Must remain false |

## State summary (setup secret)

```text
override present? --yes--> use override (fetch_attempted=false)
        |
        no
        v
needed? --no--> skip (empty or prior default; fetch_attempted=false)
        |
       yes
        v
ssm_path empty or no ROLE_ARN? --yes--> skip / fall through to other secret sources
        |
        no
        v
SSM get --> ok: resolved_value=value
        --> fail: resolved_value=""; soft_fail; log reason_class
```
