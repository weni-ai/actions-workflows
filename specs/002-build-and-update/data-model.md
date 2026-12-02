# Data Model: Build and Update Workflow Package

**Feature**: `002-build-and-update` | **Date**: 2026-12-02

No persistent database. Entities describe workflow configuration, resolution state, dry-run side effects, and CI probe context.

## Entities

### PackageHome

| Field | Type | Rules |
|-------|------|-------|
| directory | path | Must be `build-and-update/` |
| readme | path | `build-and-update/README.md` — full consumer contract |
| test_root | path | `build-and-update/test/` |

**Relationships**: Documents `CallableWorkflow`; owns `TestBoilerplate`.

### CallableWorkflow

| Field | Type | Rules |
|-------|------|-------|
| path | path | `.github/workflows/reusable-workflow.yaml` (unchanged this feature) |
| uses_ref | string | Consumers pin immutable ref; docs show this path |

**Lifecycle**: Remains preferred entrypoint until a future rename feature.

### EffectiveCredentialType

| Field | Type | Rules |
|-------|------|-------|
| input_raw | string | `inputs.aws_credential_type`; may be empty |
| value | enum | `role` \| `cognito` after resolution |
| role_present | boolean | `aws_role_arn` input or `secrets.ROLE_ARN` non-empty |
| cognito_pool_present | boolean | Any of input / secret / vars pool id non-empty |
| resolved_in | enum | `setup` job (required) |

**Resolution**:
1. Non-empty `input_raw` → validate ∈ {`role`,`cognito`} else fail
2. Else if `role_present` ∧ `cognito_pool_present` → `cognito`
3. Else if `role_present` → `role`
4. Else → unresolved (fail when AWS required; dry-run local path may continue without AWS)

**Transitions**: `unset` → `resolved` | `failed` once in setup; later jobs consume `resolved` only (no owner re-derivation).

### DryRunMode

| Field | Type | Rules |
|-------|------|-------|
| enabled | boolean | True when input `dry_run` equals `true` (string) |
| default | boolean | False |

**Effects when enabled**:
- `image_push_allowed` = false
- `git_push_allowed` = false
- `local_build_required` = true
- `local_target_patch_required` = true
- `change_observability` = summary and/or artifact

### TestBoilerplate

| Field | Type | Rules |
|-------|------|-------|
| dockerfile | path | Under `build-and-update/test/` |
| sample_caller | path | Sample workflow YAML documenting `uses:` |
| deployment_fixture | path | e.g. `build-and-update/test/deploy/app/deployment.json` |
| image_name | string | Stable test repository name for dry-run |

**Relationships**: Consumed by `PackageCiWorkflow` dry-run call; patched in-place on runner only (never committed by CI).

### PackageCiWorkflow

| Field | Type | Rules |
|-------|------|-------|
| path | path | `.github/workflows/test-reusable-workflow.yaml` |
| hermetic_gate | boolean | Always runs |
| dry_run_gate | boolean | Always runs; must not require AWS secrets |
| aws_probe_gate | boolean | Trusted events + secrets present only |

### TrustedAwsProbeContext

| Field | Type | Rules |
|-------|------|-------|
| is_fork_pull_request | boolean | If true → probes must not authenticate |
| is_trusted_event | boolean | Same-repo PR OR push to default branch OR `workflow_dispatch` |
| secrets_available | boolean | ROLE_ARN (and probe-specific config) present |
| allow_result | enum | `success` \| `skipped` \| `failed` |
| deny_result | enum | `denied_as_expected` \| `unexpected_allow` (fail) \| `skipped` \| `failed` |

**Lifecycle**:
1. Fork → skip/refuse AWS (`skipped` / fail-closed)
2. Trusted + no secrets → `skipped` (suite green if hermetic + dry-run pass)
3. Trusted + secrets → run allow then deny; `unexpected_allow` fails CI

### ObservableDryRunChangeSet

| Field | Type | Rules |
|-------|------|-------|
| updated_files | list of paths | e.g. patched `deployment.json` |
| diff_artifact | optional artifact | Uploaded for humans/CI |
| summary_markdown | string | Written to `$GITHUB_STEP_SUMMARY` |
| committed | boolean | Must be false |
| image_pushed | boolean | Must be false |

## Validation rules (cross-entity)

- `DryRunMode.enabled` ⇒ `ObservableDryRunChangeSet.committed == false` ∧ `image_pushed == false`
- `EffectiveCredentialType` must not depend on `github.repository_owner`
- `PackageCiWorkflow.aws_probe_gate` requires `TrustedAwsProbeContext.is_trusted_event` and not fork
- Public docs (`PackageHome.readme`) must list every `workflow_call` input/secret including `dry_run`
