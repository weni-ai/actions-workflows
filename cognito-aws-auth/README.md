# cognito-aws-auth

Composite GitHub Action that authenticates to AWS using a **Cognito Identity Pool** classic (basic) flow with the GitHub Actions OIDC token, then assumes an IAM role via the official [`aws-actions/configure-aws-credentials@v6`](https://github.com/aws-actions/configure-aws-credentials) Action.

## Why Cognito

Direct GitHub OIDC → STS can only match a limited set of claims in IAM trust policies. Cognito Identity Pools map GitHub OIDC claims to session tags so roles can use conditions such as `aws:RequestTag/repository`.

## Security notes

- The Cognito Identity Pool ID and AWS account ID are **not credentials**. Authorization is enforced by the IAM role trust policy (for example repository session-tag allow-lists such as `weni-ai/*` / `vtex/*`).
- This action **refuses** to run on `pull_request` events from **forks**.
- The Cognito web identity token is **never** exposed as an action output. It is written only under `$RUNNER_TEMP` and deleted in an `if: always()` cleanup step.
- Do not print OIDC tokens or AWS temporary credentials in logs. Opt-in `debug` only prints non-secret diagnostics.
- Prefer pinning consumers of this repository to an immutable ref (release tag or commit SHA).

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `cognito-identity-pool-id` | no | `""` | Pool ID (`region:uuid`). Highest precedence. |
| `cognito-identity-pool-id-secret` | no | `""` | Fallback (pass `secrets.COGNITO_IDENTITY_POOL_ID`) |
| `cognito-identity-pool-id-var` | no | `""` | Fallback (pass `vars.COGNITO_IDENTITY_POOL_ID`) |
| `role-arn` | yes | — | IAM role ARN that trusts the pool |
| `aws-region` | no | `us-east-1` | AWS region |
| `role-session-name` | no | `github.run_id` | Session name for assume-role |
| `debug` | no | `false` | Non-secret diagnostics when `true` |

Pool ID resolution (inside this action): `cognito-identity-pool-id` → `cognito-identity-pool-id-secret` → `cognito-identity-pool-id-var` (first non-empty).

## Outputs

None for tokens or credentials. Temporary AWS credentials are exported to the job environment by `configure-aws-credentials@v6`.

## Permissions

```yaml
permissions:
  id-token: write
  contents: read
```

## Usage

```yaml
jobs:
  example:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - name: Authenticate with Cognito
        uses: weni-ai/actions-workflows/cognito-aws-auth@main
        with:
          cognito-identity-pool-id-secret: ${{ secrets.COGNITO_IDENTITY_POOL_ID }}
          cognito-identity-pool-id-var: ${{ vars.COGNITO_IDENTITY_POOL_ID }}
          role-arn: ${{ secrets.ROLE_ARN }}
          aws-region: us-east-1
          debug: 'false'

      - name: Verify identity
        run: aws sts get-caller-identity
```

## Used by the reusable workflow

`.github/workflows/reusable-workflow.yaml` selects this path when `aws_credential_type` is `cognito`.

The reusable workflow passes input / secret / vars into this action; resolution stays inside `cognito-aws-auth`.

Default `aws_credential_type` is empty: caller org `vtex` resolves to `cognito`, `weni-ai` (and other orgs) to `role` (direct OIDC assume-role via `configure-aws-credentials@v6`).

[modeline]: # ( vim: set fenc=utf-8 spell spl=en: )
