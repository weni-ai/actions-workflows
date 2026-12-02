# Quickstart validation: Cognito AWS Auth

**Feature**: `001-cognito-aws-auth`  
**Contracts**: [cognito-aws-auth-action.md](./contracts/cognito-aws-auth-action.md), [reusable-workflow-auth.md](./contracts/reusable-workflow-auth.md)  
**Data model**: [data-model.md](./data-model.md)

## Prerequisites

- Repo checkout on branch `001-cognito-aws-auth` (or PR from it)
- For **hermetic** checks: no AWS secrets required
- For **optional live** check: repository (or org) configured with:
  - `ROLE_ARN` → Cognito-trusting role (e.g. `github-action-build`)
  - Pool id via secret `COGNITO_IDENTITY_POOL_ID` and/or var `COGNITO_IDENTITY_POOL_ID`
  - Calling workflow permissions include `id-token: write`
  - Runner identity in allow-listed org repo (`weni-ai/*` or `vtex/*` per IAM)

## 1. Hermetic validation (always)

After implementation, push or open a PR so `.github/workflows/test-cognito-aws-auth.yaml` runs.

**Expected**:
- Hermetic job(s) pass (action present, contract checks / invalid-type handling as implemented)
- Live job **skips** when secrets/vars absent (workflow still green)

Local sanity (no AWS):

```bash
test -f cognito-aws-auth/action.yml
test -f cognito-aws-auth/README.md
test -f secret-output/README.md
rg -n 'aws_credential_type|aws_cognito_identity_pool_id|COGNITO_IDENTITY_POOL_ID' \
  .github/workflows/reusable-workflow.yaml README.md
rg -n 'cognito-aws-auth|secret-output/README' README.md
```

**Expected**: Files exist; new inputs/secrets referenced; root README links to both action READMEs.

## 2. Optional live identity check

With secrets/vars present, re-run `test-cognito-aws-auth.yaml` (workflow_dispatch or push).

**Expected**:
- Live job runs (not skipped)
- Step equivalent to `aws sts get-caller-identity` succeeds
- Assumed role matches Cognito-backed build role
- No registry push / deploy mutation
- Logs show no raw OIDC/Cognito/AWS secret material even if `debug=true`

## 3. Role-mode regression smoke

Call reusable workflow (or existing consumer) **without** `aws_credential_type` (or with `role`).

**Expected**: Prior OIDC→STS behavior unchanged; Cognito pool id not required.

## 4. Fork fail-closed (manual / labeled check)

From a fork PR (or simulated condition in test):

**Expected**: Auth steps do not export usable AWS credentials; clear skip/fail message.

## 5. Debug (non-secret)

Run Cognito path with `debug: 'true'`.

**Expected**: Diagnostics for pool source/presence, region, role ARN shape, step status; still no tokens/keys in logs.

## Done when

- [ ] Hermetic CI green without live secrets
- [ ] Live identity check green when secrets configured (or explicitly skipped)
- [ ] Default `role` path still works for a representative consumer
- [ ] Docs links and security notes present per FR-009 / FR-015
