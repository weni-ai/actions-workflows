# Contract: Reusable workflow package (`build-and-update`)

**Callable path**: `.github/workflows/reusable-workflow.yaml` (`workflow_call`)  
**Docs path**: `build-and-update/README.md`  
**Compatibility**: Callable path unchanged. Additive input `dry_run`. **Behavior change**: empty `aws_credential_type` no longer defaults by `repository_owner`; resolves from ROLE_ARN / Cognito pool presence (see below).

## Consumer `uses:`

```yaml
jobs:
  call-workflow:
    uses: weni-ai/actions-workflows/.github/workflows/reusable-workflow.yaml@<immutable-ref>
    with:
      image_repository: '…'
      # dry_run: 'true'   # optional; default off
    secrets: inherit
```

Future rename of the YAML filename is out of scope; docs MUST note that possibility.

## New / changed inputs

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `dry_run` | string | no | `""` | When `true`: build + local target update; **no** image registry push; **no** git commit/push; emit summary/artifact of local changes |
| `aws_credential_type` | string | no | `""` | `role`, `cognito`, or empty. Empty → auto-resolve (below). Invalid → fail |

All other existing `workflow_call` inputs/secrets remain. Package README MUST list **every** public input and secret alphabetically with current descriptions.

## Empty `aws_credential_type` auto-resolution

Resolved in **setup** (not via `repository_owner`):

| Condition | Effective type |
|-----------|----------------|
| Input non-empty | That value (`role`\|`cognito` only) |
| Input empty AND ROLE_ARN present AND Cognito pool id present | `cognito` |
| Input empty AND ROLE_ARN present AND no Cognito pool id | `role` |
| Input empty AND ROLE_ARN absent | Unresolved — fail (including dry-run); no placeholder type |

**ROLE_ARN present**: non-empty `aws_role_arn` input OR `secrets.ROLE_ARN`.  
**Cognito pool present**: non-empty `aws_cognito_identity_pool_id` OR `secrets.COGNITO_IDENTITY_POOL_ID` OR `vars.COGNITO_IDENTITY_POOL_ID`.

Later jobs MUST consume the setup-resolved effective type (no owner re-derivation).

## `dry_run` behavior

| Concern | Required behavior when `dry_run=true` |
|---------|----------------------------------------|
| AWS auth | May run (role/Cognito) for SSM/setup; fork PRs still refused |
| Image build | Must run (may use single-arch in CI) |
| Registry login / push / digest push / registry cache-to | Must not push (login skipped) |
| Deploy file patch | Must apply locally against configured target checkout |
| Git commit/push to target repo | Must not run |
| Observability | Job summary and/or artifact with diffs/updated files |
| Default | Off — consumer push/deploy unchanged |

## Documentation obligations

- Root `README.md`: short index + link to `build-and-update/README.md` (not the sole full contract).
- `build-and-update/README.md`: full sorted inputs/secrets; examples use `.github/workflows/reusable-workflow.yaml`; document auto-resolution and `dry_run`; note future path rename possible.
- Changelog: record Added `dry_run` / package docs; Changed empty credential-type semantics.
