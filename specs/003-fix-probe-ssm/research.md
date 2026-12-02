# Research: Fix AWS probe auth and skip unused secret parameters

**Feature**: `003-fix-probe-ssm` | **Date**: 2026-12-02

## 1. Probe authentication mode

**Decision**: Mirror reusable-workflow credential resolution inside each probe job’s gate:

1. If ROLE_ARN present **and** Cognito pool present → mode `cognito`.
2. Else if ROLE_ARN present → mode `role`.
3. Else → `run=false` (skip).

**Auth steps**:
- `cognito`: `uses: weni-ai/actions-workflows/cognito-aws-auth@…` with the same pool input/secret/var wiring as setup (no `continue-on-error`). Failure after gate → job fails.
- `role`: existing `aws-actions/configure-aws-credentials@v6` with `role-to-assume: secrets.ROLE_ARN`.

**Cognito pool presence** (same as setup): non-empty among `secrets.COGNITO_IDENTITY_POOL_ID`, `vars.COGNITO_IDENTITY_POOL_ID` (probes are not `workflow_call` consumers — no `aws_cognito_identity_pool_id` input; secrets/vars only unless a future input is added).

**Gate for Cognito mode**: require both ROLE_ARN and pool; if mode would be cognito but pool empty, skip (`run=false`) rather than attempting OIDC-only assume-role.

**Rationale**: CI run 46963604635 — dry-run Cognito succeeded; probe OIDC `AssumeRoleWithWebIdentity` failed. Spec FR-001, FR-002, FR-004, FR-010; clarify session answers 3–4.

**Alternatives considered**:
- Always OIDC assume-role: rejected (current failure mode).
- Always Cognito regardless of pool: fails closed poorly when pool absent.
- Cognito then OIDC fallback: rejected (clarify Option A on auth failure — hard fail, no fallback).

## 2. Need-gate rules for setup SSM fetches

**Decision**: In setup “Set outputs”, fetch each SSM parameter only when (a) no explicit input/secret override already supplies the value, (b) the SSM path input is non-empty, (c) ROLE_ARN is present (credentials available), and (d) the **equivalent non-dry-run path** would use that value.

| Value | Needed when (equivalent non-dry-run) | SSM fetch additional gates |
|-------|--------------------------------------|----------------------------|
| Encode secret | Always for setup encode path (secret-output) | No input `encode_secret`; path `aws_ssm_encode_secret` non-empty; else fall through to `ENCODE_SECRET` secret |
| VCS token | Deploy/checkout path uses a token | No `DEVOPS_GITHUB_PERMANENT_TOKEN`; path `aws_ssm_vcs_token` non-empty |
| Registry username | Username/password registry login would run (`REGISTRY_USERNAME` ends non-empty) | No `image_registry_username` / `REGISTRY_USERNAME`; path `aws_ssm_registry_username` non-empty |
| Registry password | Username/password registry login would run (final username non-empty **or** explicit password override path already handled) | No `image_registry_password` / `REGISTRY_TOKEN`; path `aws_ssm_registry_password` non-empty; **and** username/password login would apply |
| Registry URL | Image URL construction needs a registry host | No `image_registry_url` / `REGISTRY_ECR`; path `aws_ssm_registry_url` non-empty |

**Password need detector**: Username/password login applies when any of these would yield a non-empty username before password resolution: `inputs.image_registry_username`, `secrets.REGISTRY_USERNAME`, or a non-empty `inputs.aws_ssm_registry_username` (SSM username path configured). Role-based login (`ROLE_ARN` present and username empty) → **do not** fetch password (default path `/cloud/registry/PASSWORD` may remain configured but unused).

**Dry-run**: Does **not** shrink the need set (clarify answer 2). Password still skipped when username/password login would not apply.

**Default paths**: Unchanged (`/cloud/registry/PASSWORD` etc.). Empty path input means do not fetch.

**Rationale**: Spec FR-005–FR-007, FR-009; clarify answers 1–2, 5.

**Alternatives considered**:
- Password-only need-gate: rejected (clarify Option B — all setup secrets).
- Empty default for password: rejected (clarify — keep path + need-gate).
- Skip all registry secrets on dry_run: rejected (clarify Option B for dry-run parity).

## 3. Soft-fail on needed SSM read failure

**Decision**: Wrap each need-gated `aws ssm get-parameter` so failures do not abort setup under `set -e`:

1. Capture stderr/stdout and exit code with `set +e` / restore.
2. On non-zero: set value to empty; emit `::warning::` (or equivalent) with **parameter name** and **reason class** only (`AccessDenied` / `ParameterNotFound` / `other`) — never the secret value or decrypted payload.
3. Continue resolving remaining secrets.

Later steps that truly require a missing value may still fail on their own; soft-read alone must not fail setup.

**Rationale**: Spec FR-011, SC-006; clarify answer 5.

**Alternatives considered**:
- Hard-fail on any SSM error: rejected (user asked empty + log).
- Soft-fail only for password: rejected (uniform rule with need-gate).
- Change default to empty instead of soft-fail: rejected (keep default + need-gate + soft-fail).

## 4. Hermetic contract asserts

**Decision**: Extend `hermetic-contract` in `test-reusable-workflow.yaml` to grep stable markers, e.g.:

- Probe jobs reference `cognito-aws-auth` (or a documented step name) for Cognito path.
- Gate script mentions Cognito pool / dual requirement (ROLE_ARN + pool).
- Reusable setup contains need-gate / soft-fail markers (comments or unique log strings agreed at implement, e.g. `ssm need-gate` / `SSM soft-fail`).

**Rationale**: Spec FR-008; Verification Integrity without requiring live AWS for every PR.

**Alternatives considered**: Pure docs-only — insufficient for merge gate.

## 5. Documentation and changelog

**Decision**: Update `build-and-update/README.md` (SSM input descriptions + AWS probe CI note) and inline comments on probe jobs. Changelog: **Fixed** (probe auth uses Cognito when resolved; unused SSM not fetched) and **Security**/behavior note for soft-fail empty on failed needed reads.

**Rationale**: Spec FR-008, US3; Constitution XII.

## 6. Deny probe target

**Decision**: Keep `/cloud/github/FORBIDDEN_PROBE` unless Cognito-scoped role unexpectedly allows it; behavior contract unchanged (expect AccessDenied or ParameterNotFound).

**Rationale**: Spec assumption; no evidence the deny target is wrong — only auth path was wrong.
