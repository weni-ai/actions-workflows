# Contract: `cognito-aws-auth` composite action

**Path**: `cognito-aws-auth/action.yml`  
**Consumer**: `.github/workflows/reusable-workflow.yaml` and optional direct callers  
**Pin guidance**: Consumers should pin this repo ref immutably (tag or SHA) per constitution.

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `cognito-identity-pool-id` | no | `""` | Pool ID (`region:uuid`); highest precedence |
| `cognito-identity-pool-id-secret` | no | `""` | Fallback (caller passes secret value) |
| `cognito-identity-pool-id-var` | no | `""` | Fallback (caller passes var value) |
| `role-arn` | yes | — | IAM role ARN trusting the pool (classic flow) |
| `aws-region` | no | `us-east-1` | AWS region for Cognito/STS |
| `role-session-name` | no | `${{ github.run_id }}` | Session name passed to configure-aws-credentials |
| `debug` | no | `false` | When `true`, emit non-secret diagnostics |

## Pool ID resolution

First non-empty of: `cognito-identity-pool-id` → `cognito-identity-pool-id-secret` → `cognito-identity-pool-id-var`. Callers (including the reusable workflow) pass all three sources; this action owns precedence and validation.

## Outputs

| Name | Description |
|------|-------------|
| _(none for Cognito token)_ | Cognito web identity token MUST NOT be an output |
| Optional non-secret status | If any output is added later, it must be non-secret (e.g. `authenticated=true`); v1 may omit outputs and rely on env credentials |

## Side effects

- Sets standard AWS environment credentials via `aws-actions/configure-aws-credentials@v6` inside the action.
- Writes then deletes a token file under `$RUNNER_TEMP`.

## Permissions required on calling job

```yaml
permissions:
  id-token: write
  contents: read
```

## Security contract

- Refuse to authenticate when invoked from a fork `pull_request` (defense in depth; workflow also guards).
- Mask sensitive values; never print OIDC/Cognito/AWS secrets.
- Cleanup token file on success, failure, and cancellation (`if: always()`).
- Pin: `aws-actions/configure-aws-credentials@v6` (trusted official Action; major version).

## Failure modes

| Condition | Behavior |
|-----------|----------|
| Missing pool id or role ARN | Fail with clear message |
| Fork pull_request | Fail closed / skip with clear message (no credentials) |
| Cognito or STS API error | Fail; cleanup token file; no partial env credentials left when possible |
