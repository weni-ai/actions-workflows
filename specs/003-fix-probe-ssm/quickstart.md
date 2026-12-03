# Quickstart validation: Fix AWS probe auth and skip unused SSM

**Feature**: `003-fix-probe-ssm`  
**Contracts**: [probe-auth.md](./contracts/probe-auth.md), [setup-ssm-resolution.md](./contracts/setup-ssm-resolution.md)

## Prerequisites

- Branch `003-fix-probe-ssm` with plan artifacts applied in implementation
- For live probes: repository `ROLE_ARN` secret + Cognito pool (`COGNITO_IDENTITY_POOL_ID` secret or var), matching what dry-run already uses successfully
- No fork PR for credentialed probes

## 1. Hermetic contract (always)

After implementation, open or push a PR and confirm job **Hermetic build-and-update contract** passes. It must prove (via greps):

- Probe workflows reference Cognito auth path
- Gate requires ROLE_ARN + pool for Cognito mode
- Reusable setup contains need-gate and soft-fail markers

**Expected**: Job green without AWS credentials.

## 2. Local dry-run (always)

Confirm **Local dry-run against fixtures** still succeeds.

**Expected**:

- Cognito (or resolved) auth still works when secrets present
- When username/password login would **not** apply (typical dry-run: no registry username), logs/script must not call SSM for `/cloud/registry/PASSWORD`
- No registry push / no git push

## 3. Trusted Cognito allow + deny probes

On a trusted event with ROLE_ARN + Cognito pool present:

**Expected**:

- **Allow probe**: Authenticates via Cognito (not failing OIDC-only assume-role); `sts get-caller-identity` succeeds
- **Deny probe**: Same auth; forbidden SSM read yields AccessDenied / ParameterNotFound; job green
- Misconfigured Cognito after gate (simulate only in a controlled branch if needed): job **fails**, does not soft-skip

**Regression to avoid**: OIDC `Not authorized to perform sts:AssumeRoleWithWebIdentity` while dry-run Cognito on the same run is green (run 46963604635 pattern).

## 4. Skip paths

| Condition | Expected |
|-----------|----------|
| Fork PR | Probes do not authenticate |
| Trusted but ROLE_ARN missing | Probes skip; suite still green if hermetic + dry-run pass |
| Trusted, Cognito mode intended but pool missing | Probes skip (or resolve to role per research — verify implemented gate matches [probe-auth.md](./contracts/probe-auth.md)) |

## 5. Docs check

Skim `build-and-update/README.md` and probe job comments:

- Need-gated SSM + retained `/cloud/registry/PASSWORD` default
- Soft-fail empty + log on needed read failure
- Probe credential mode (Cognito vs role) documented

## Rollback

Revert changes to `.github/workflows/test-reusable-workflow.yaml`, `.github/workflows/reusable-workflow.yaml`, `build-and-update/README.md`, and `CHANGELOG.md`. Consumers pinning immutable SHAs are unaffected until they upgrade.
