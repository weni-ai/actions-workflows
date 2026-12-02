# Research: Cognito AWS Auth for Reusable Workflow

**Feature**: `001-cognito-aws-auth` | **Date**: 2026-12-02

## 1. Cognito classic (basic) auth flow for GitHub Actions

**Decision**: Implement classic flow only: GitHub OIDC (`aud=cognito-identity.amazonaws.com`) → Cognito `GetId` → Cognito `GetOpenIdToken` → STS `AssumeRoleWithWebIdentity` via official Action `web-identity-token-file`.

**Rationale**: Applied infra enables `allow_classic_flow = true`; IAM role trusts `cognito-identity.amazonaws.com` with pool `aud` and `aws:RequestTag/repository` allow-list. Classic flow lets the workflow choose the role ARN (reuse `ROLE_ARN`) and keeps session naming under our control.

**Alternatives considered**:
- Enhanced Cognito flow (`GetCredentialsForIdentity`): role selection in pool config; out of scope per spec.
- Direct GitHub OIDC → STS (`configure-aws-credentials` alone): cannot satisfy Cognito-trusting role; remains `role` mode.
- Third-party `catnekaise/cognito-idpool-auth`: correct functionally but low adoption / not AWS-verified; rejected for first-party + official Action.

## 2. Where assume-role runs

**Decision**: `cognito-aws-auth` composite performs exchange **and** invokes `aws-actions/configure-aws-credentials@v6` internally; no Cognito token action output.

**Rationale**: Clarification Option A; minimizes token exposure surface; matches FR-006/FR-008a.

**Alternatives considered**:
- Workflow calls configure-aws-credentials after action returns token file path: more flexible but risks leaking path/token across steps/outputs.
- Dual-mode flag: unnecessary complexity (Proportional Design).

## 3. Official Action pin

**Decision**: Pin both role-path and Cognito-path references to major version `aws-actions/configure-aws-credentials@v6`. Do not require commit SHA for this dependency.

**Rationale**: Official AWS/GitHub-verified Action; latest major line as of research is `v6` (latest release `v6.3.2`). Major-version pin `@v6` matches team preference for trusted official Actions. `v6` supports `web-identity-token-file` and `role-to-assume` needed for Cognito classic assume-role. Existing reusable-workflow `@v4` call sites are upgraded to `@v6` in the same change for consistency.

**Alternatives considered**:
- Commit SHA pin: stronger reproducibility; rejected by product owner preference for trusted major pin.
- Stay on `@v4` for role path only: inconsistent dual majors; rejected.
- Pin exact `@v6.3.2`: slightly tighter than `@v6`; not required for this feature.

## 4. Pool ID resolution

**Decision**: First non-empty among `inputs.aws_cognito_identity_pool_id` → `secrets.COGNITO_IDENTITY_POOL_ID` → `vars.COGNITO_IDENTITY_POOL_ID`. Fail if Cognito mode and all empty.

**Rationale**: User clarification; mirrors existing ROLE_ARN / SSM precedence patterns in the reusable workflow.

**Alternatives considered**: Hardcode production pool id — rejected (env flexibility + false sense of secrecy).

## 5. Fork fail-closed guard

**Decision**: Skip/fail AWS credential acquisition when `github.event_name == 'pull_request'` and the PR head repo is a fork (`github.event.pull_request.head.repo.fork == true` or head repo full name ≠ base). Same-repo PRs may still auth.

**Rationale**: Clarification Option A; vars/inputs can supply pool id on forks, so secret-absence alone is insufficient.

**Alternatives considered**: Block all `pull_request` events (breaks same-repo SSM setup); document-only consumer responsibility (weaker for a shared workflow).

## 6. Token file handling

**Decision**: Write Cognito OIDC token only under `$RUNNER_TEMP` with restrictive permissions; pass path to `web-identity-token-file`; delete in an `if: always()` cleanup (and shell `trap` where practical). Never upload as artifact or cache.

**Rationale**: FR-008 / SC-008; workspace is easy to artifact accidentally.

**Alternatives considered**: Keep token only in memory/env for assume-role — official Action expects file path for web-identity mode.

## 7. Account ID derivation

**Decision**: Parse 12-digit account id from role ARN (`arn:aws:iam::ACCOUNT:role/...`) when calling Cognito `GetId` (AccountId parameter). Optional explicit input only if later needed (not in v1).

**Rationale**: Spec assumption; avoids new required input; ROLE_ARN already required for Cognito mode.

## 8. Testing strategy

**Decision**: `test-cognito-aws-auth.yaml` with (1) always-on hermetic jobs (action metadata present, invalid credential type handling documentation/contract asserts, fork-guard expression unit-check via workflow logic test where feasible) and (2) optional live job using repo secrets/vars that skips when missing.

**Rationale**: Clarification Option B; SC-005.

**Alternatives considered**: Hermetic-only (weaker confidence); mandatory live (blocks contributors without AWS secrets).

## 9. Documentation layout

**Decision**: Full Cognito action docs in `cognito-aws-auth/README.md`; move detailed `secret-output` docs to `secret-output/README.md`; root README becomes index + reusable-workflow contract including new inputs/secrets and security notes.

**Rationale**: FR-009; matches existing dual-action library pattern.

## 10. Reusable workflow integration points

**Decision**: Add inputs `aws_credential_type`, `aws_cognito_identity_pool_id` and secret `COGNITO_IDENTITY_POOL_ID`. At each current AWS configure site (`setup`, `build_and_push`, `merge`, `deploy`), branch: fork guard → if `cognito` call `cognito-aws-auth` → else existing role configure steps. Keep per-job re-auth (no Cognito token across jobs). Resolve pool id once in setup for encoding/debug if useful, but each Cognito job must re-run the action.

**Rationale**: Existing workflow already re-authenticates per job; FR-008a forbids passing Cognito token via outputs.

**Alternatives considered**: Auth once in setup and pass credentials via secret-output — would require putting temporary AWS keys in encoded outputs (worse than today’s ROLE_ARN-only encoding) and was rejected.
