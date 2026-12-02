# Data Model: Cognito AWS Auth

**Feature**: `001-cognito-aws-auth` | **Date**: 2026-12-02

Ephemeral auth configuration and session artifacts for the reusable workflow and `cognito-aws-auth` action. No persistent database.

## Entities

### CredentialType

| Field | Type | Rules |
|-------|------|-------|
| value | enum | `role` \| `cognito` |
| default | enum | `role` |

**Transitions**: Selected once per workflow_call via input; immutable for the run. Invalid values → fail before AWS calls.

### CognitoPoolRef

| Field | Type | Rules |
|-------|------|-------|
| identity_pool_id | string | Pattern roughly `region:uuid`; required when CredentialType=`cognito` |
| source | enum | `input` \| `secret` \| `vars` |
| aws_region | string | Default `us-east-1`; reused from workflow input |

**Resolution**: First non-empty among input `aws_cognito_identity_pool_id`, secret `COGNITO_IDENTITY_POOL_ID`, `vars.COGNITO_IDENTITY_POOL_ID`.

### RoleAssumptionTarget

| Field | Type | Rules |
|-------|------|-------|
| role_arn | string | IAM role ARN; required for Cognito mode and for role mode when AWS access needed |
| account_id | string | Derived from `role_arn` (12 digits) |
| session_name | string | Prefer `github.run_id` (align with existing role mode) |

**Source precedence** (existing): role input if present → `secrets.ROLE_ARN`.

### AuthSession (ephemeral, per job)

| Field | Type | Rules |
|-------|------|-------|
| github_oidc_token | secret string | Audience `cognito-identity.amazonaws.com` for Cognito mode; never logged |
| cognito_identity_id | string | From `GetId`; non-secret; optional debug |
| cognito_oidc_token | secret string | From `GetOpenIdToken`; file under `$RUNNER_TEMP` only; never action/job output |
| aws_access_key_id | secret string | Set by configure-aws-credentials into env |
| aws_secret_access_key | secret string | Env only; masked |
| aws_session_token | secret string | Env only; masked |
| aws_region | string | Env |

**Lifecycle**:
1. `unauthenticated` → (fork guard pass) → `exchanging` → `assuming` → `ready` → `cleaned`
2. Any failure → `failed` with cleanup of token file
3. Job cancel → cleanup still attempted (`always()`)

### UntrustedContext

| Field | Type | Rules |
|-------|------|-------|
| is_fork_pull_request | boolean | `pull_request` AND head repo is fork |
| effect | enum | When true: must not create AuthSession credentials |

## Relationships

```text
CredentialType ──determines──► auth path (role | cognito)
CognitoPoolRef ──required by──► AuthSession when cognito
RoleAssumptionTarget ──required by──► AuthSession (both paths when AWS needed)
UntrustedContext ──blocks──► AuthSession credential acquisition
```

## Validation Summary

- Cognito mode without pool id → fail
- Cognito mode without role ARN → fail
- Fork PR → no credentials
- Cognito token must not appear in job outputs, artifacts, or caches
- Debug may log pool id presence, source label, region, role ARN shape, step status — never raw tokens/keys
