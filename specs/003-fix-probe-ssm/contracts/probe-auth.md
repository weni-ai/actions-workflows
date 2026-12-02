# Contract: Trusted AWS probe authentication

**Path**: `.github/workflows/test-reusable-workflow.yaml`  
**Jobs**: `aws-allow-probe`, `aws-deny-probe`  
**Related**: [data-model.md](../data-model.md) `ProbeGate`, `CredentialMode`

## Triggers / trust

Unchanged from prior package contract:

- Trusted: same-repository `pull_request`, push to default branch, `workflow_dispatch`
- Fork PRs: never authenticate; `run=false`

## Gate outputs

| Output | Meaning |
|--------|---------|
| `run` | `true` only when trusted and required config for resolved mode is present |

### Required configuration

| Resolved mode | Required to set `run=true` |
|---------------|----------------------------|
| `cognito` | Non-empty `secrets.ROLE_ARN` **and** non-empty Cognito pool from `secrets.COGNITO_IDENTITY_POOL_ID` or `vars.COGNITO_IDENTITY_POOL_ID` |
| `role` | Non-empty `secrets.ROLE_ARN` |
| `none` | Always `run=false` |

If ROLE_ARN is present but pool is absent → mode `role` (not skip), unless implementer chooses skip when org only supports Cognito — **default per research**: resolve `role` and attempt role OIDC.

If both present → mode `cognito`; do **not** use OIDC-only `configure-aws-credentials` as the sole auth path.

## Auth steps

### Cognito mode (`run=true`)

```yaml
# Logical contract — pin ref at implement to match reusable workflow
- uses: weni-ai/actions-workflows/cognito-aws-auth@<same-ref-as-reusable>
  with:
    cognito-identity-pool-id-secret: ${{ secrets.COGNITO_IDENTITY_POOL_ID }}
    cognito-identity-pool-id-var: ${{ vars.COGNITO_IDENTITY_POOL_ID }}
    role-arn: ${{ secrets.ROLE_ARN }}
    aws-region: us-east-1
    role-session-name: ${{ github.run_id }}-<allow|deny>-probe
```

- **No** `continue-on-error` on auth.
- Auth failure → job failure (suite red).

### Role mode (`run=true`)

```yaml
- uses: aws-actions/configure-aws-credentials@v6
  with:
    role-to-assume: ${{ secrets.ROLE_ARN }}
    aws-region: us-east-1
    role-session-name: ${{ github.run_id }}-<allow|deny>-probe
    audience: sts.amazonaws.com
```

## Probe actions (after auth)

| Job | Must |
|-----|------|
| Allow | Non-mutating success, e.g. `aws sts get-caller-identity` |
| Deny | `aws ssm get-parameter` on documented forbidden path (default `/cloud/github/FORBIDDEN_PROBE`); pass on AccessDenied / not authorized / ParameterNotFound; fail on unexpected success or other errors |

## Hermetic markers (must remain grep-able)

Stable strings embedded in workflows:

| Marker | Where |
|--------|--------|
| `cognito-aws-auth` | Probe Cognito auth `uses:` |
| `probe-auth: ROLE_ARN+pool required for cognito` | Gate script / comments |
| `ssm need-gate` | Reusable setup secret resolution |
| `SSM soft-fail` | Soft-fail helper / warnings |
| `password-gated-on-username` | Registry password need-gate |

- Comments document deny target parameter name

## Permissions

- `contents: read`
- `id-token: write` when probing (required for Cognito and role OIDC)
