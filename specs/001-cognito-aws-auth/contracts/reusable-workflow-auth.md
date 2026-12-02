# Contract: Reusable workflow AWS auth extension

**Path**: `.github/workflows/reusable-workflow.yaml` (`workflow_call`)  
**Compatibility**: Additive; empty `aws_credential_type` resolves by caller org (`weni-ai` → `role`, `vtex` → `cognito`).

## New / extended `workflow_call` inputs

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `aws_credential_type` | string | no | `""` | `role` = OIDC→STS; `cognito` = Cognito via `cognito-aws-auth`; empty = `cognito` if `github.repository_owner` is `vtex`, else `role` |
| `aws_cognito_identity_pool_id` | string | no | `""` | Cognito Identity Pool ID; first in resolution order |

Existing inputs retained (`aws_region`, `debug`, …).

## New / extended `workflow_call` secrets

| Name | Required | Description |
|------|----------|-------------|
| `COGNITO_IDENTITY_POOL_ID` | no | Alternate pool id source (after input, before vars) |
| `ROLE_ARN` | no | Existing; required in practice for Cognito mode assume-role |

Also honors `vars.COGNITO_IDENTITY_POOL_ID` when input and secret are empty.

## Pool ID resolution order

Resolved **inside** `cognito-aws-auth` (not duplicated per workflow job):

1. `inputs.aws_cognito_identity_pool_id` → action input `cognito-identity-pool-id`
2. `secrets.COGNITO_IDENTITY_POOL_ID` → action input `cognito-identity-pool-id-secret`
3. `vars.COGNITO_IDENTITY_POOL_ID` → action input `cognito-identity-pool-id-var`

If `aws_credential_type=cognito` and all empty → action fails before token exchange.

## Auth behavior by mode

| Mode | Behavior |
|------|----------|
| `role` (default) | `aws-actions/configure-aws-credentials@v6` OIDC assume-role (`audience: sts.amazonaws.com`); existing `@v4` call sites upgraded to `@v6` |
| `cognito` | Per job: call `weni-ai/actions-workflows/cognito-aws-auth@<pin>` with the three pool sources + role ARN + region + debug (fork refuse + pool resolve live inside the action) |
| invalid | Fail with clear error |

## Fork guard

When `github.event_name == 'pull_request'` and the head repository is a fork: **do not** obtain AWS credentials.

- **Cognito**: enforced inside `cognito-aws-auth` (workflow still calls the action; action fails closed).
- **Role**: workflow skips `configure-aws-credentials` on fork PRs.

Same-repo pull requests may still authenticate (existing SSM setup behavior).

## Cross-job data

- MUST NOT pass Cognito web identity tokens via job outputs.
- Existing `secret-output` encoding of `ROLE_ARN`, registry, VCS token continues; Cognito mode still re-authenticates each job that needs AWS.

## Consumer migration (Cognito)

```yaml
jobs:
  call-workflow:
    uses: weni-ai/actions-workflows/.github/workflows/reusable-workflow.yaml@<immutable-ref>
    with:
      aws_credential_type: cognito
      # aws_cognito_identity_pool_id: 'us-east-1:…'  # or secret/vars
      image_repository: '…'
      # …
    secrets: inherit  # ROLE_ARN + optional COGNITO_IDENTITY_POOL_ID
```

## Documentation obligations

Root README documents new inputs/secrets and links to `cognito-aws-auth/README.md`. Security note: pool id / account id are not credentials; IAM repository tag allow-list defines who can assume the role.
