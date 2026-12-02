# Research: Build and Update Workflow Package

**Feature**: `002-build-and-update` | **Date**: 2026-12-02

## 1. Packaging layout (callable path vs docs package)

**Decision**: Keep the callable reusable workflow at `.github/workflows/reusable-workflow.yaml`. Create `build-and-update/` for README + `test/` fixtures only. Do not relocate or duplicate the workflow YAML in this feature.

**Rationale**: Clarification Option B; GitHub requires `workflow_call` files under `.github/workflows/`. Matches consumer pin stability (SC-003) and mirrors how `cognito-aws-auth/` / `secret-output/` own docs beside code while workflows stay under `.github/workflows/`.

**Alternatives considered**:
- `.github/workflows/build-and-update.yaml` + docs dir (Option A): clearer name, but forces consumer `uses:` churn now.
- YAML copy under `build-and-update/` plus sync/forward (Option C): drift risk.
- Convert to composite action under `build-and-update/` like `cognito-aws-auth`: not viable as a drop-in for multi-job `workflow_call`.

## 2. Empty `aws_credential_type` resolution

**Decision**: Remove `github.repository_owner == 'vtex'` env default. In the **setup** job, resolve effective type once and expose it via job output / `GITHUB_ENV` for later jobs:

1. If `inputs.aws_credential_type` non-empty → use it (`role`|`cognito` only; else fail).
2. Else if ROLE_ARN present **and** Cognito pool id present → `cognito`.
3. Else if ROLE_ARN present → `role`.
4. Else → fail clearly when AWS auth is required for the run (non-dry-run paths that need AWS); dry-run local path may proceed without AWS.

**Presence rules**:
- ROLE_ARN present: non-empty `inputs.aws_role_arn` OR non-empty `secrets.ROLE_ARN`.
- Cognito pool present: non-empty among `inputs.aws_cognito_identity_pool_id`, `secrets.COGNITO_IDENTITY_POOL_ID`, `vars.COGNITO_IDENTITY_POOL_ID`.

**Rationale**: Spec FR-008–FR-011; setup is the earliest shared job with access to inputs/secrets/vars.

**Alternatives considered**:
- Keep org-owner default for “neither present”: rejected (clarification).
- Resolve only in env expression at workflow top: cannot see secret emptiness patterns as clearly as setup shell; harder to unit-test.

## 3. `dry_run` input shape and side-effect gates

**Decision**: Add `workflow_call` input `dry_run` as string, default `""` / treat `"true"` as enabled (consistent with existing `debug`, `image_latest` string booleans). When enabled:

| Stage | Behavior |
|-------|----------|
| AWS auth / ECR login / SSM fetch | Skip when not needed for local build (CI dry-run must not require secrets) |
| Image build | Build still runs; **do not** push digests/tags to registry; avoid registry `cache-to` that requires push; prefer local/load-safe outputs |
| Digest merge / registry manifest | Skip or no-op under dry_run |
| Deploy checkout + patch | Still apply kubernetes/terraform file updates locally |
| Commit & Push (`actions-js/push`) | **Skip** |
| Observability | Write job summary + upload artifact with diffs / updated fixture files |

**Rationale**: FR-014–FR-015; current build uses `push=true` and explicit `docker push`, so dry_run must gate those steps—not merely “document skip”.

**Alternatives considered**:
- Separate “test-only” workflow that reimplements build/patch: duplicates logic; rejected for Verification Integrity.
- `push: false` only without skipping merge/deploy push: incomplete; still risks remote mutation paths.

## 4. Dry-run CI wiring against `build-and-update/test`

**Decision**: Fixtures live under `build-and-update/test/` (Dockerfile at test root; `deploy/app/deployment.json` for kubernetes `deploy_type`; sample `caller.workflow.yaml`). `.github/workflows/test-reusable-workflow.yaml` calls the reusable workflow with:

- `dry_run: 'true'`
- `deploy_type: 'kubernetes'`
- `dockerfile` / `build_context` pointing at `build-and-update/test`
- `target_repository: ${{ github.repository }}` (this repo)
- `target_application` / directory prefix pointing at the fixture deploy path
- `image_repository`: stable test name (e.g. `build-and-update-dry-run`)
- Single-arch `image_arch` JSON for `ubuntu-latest` only (faster CI; still proves build)
- `secrets: inherit` optional; dry-run path must succeed even when ROLE_ARN empty

**Rationale**: Spec FR-016–FR-017; same-repo target avoids external deploy-repo mutation; single arch keeps PR time bounded.

**Alternatives considered**:
- Multi-arch dry-run always: slower; not required for contract proof.
- External throwaway deploy repo: more moving parts and secrets.

## 5. Tag / environment detection on PR and branch pushes

**Decision**: Rely on existing setup tag parsing: non-semver refs (PR merge refs, branch names) fall through to `default_environment`. CI dry-run passes `default_environment: production` (or `develop`) explicitly. No new input required for environment override in v1.

**Rationale**: Current script already treats many refs as “assume default_environment” via `^.*.*` branch; documented assumption for CI.

**Alternatives considered**: New `force_environment` input — useful later, out of proportional scope if default works.

## 6. CI security model (Option D)

**Decision**: Three layers in `test-reusable-workflow.yaml`:

1. **Hermetic** (always): docs/package presence; sorted-docs/contract greps; credential-resolution rule asserts (script or inline); assert `dry_run` input exists; assert org-owner default **removed**.
2. **Local dry-run** (always): `workflow_call` with `dry_run=true` against fixtures; no AWS required; fails CI on failure.
3. **AWS probes** (trusted only): same-repo `pull_request`, push to default branch, `workflow_dispatch`; require secrets; **allow** = non-mutating success (`sts get-caller-identity` and/or allowed SSM get); **deny** = attempt known-forbidden SSM parameter (or equivalent) and **require** AccessDenied; skip both if secrets missing; **never** run credentialed probes on fork PRs.

**Deny target**: Document concrete parameter name in test workflow (e.g. a deliberately unreadable path such as `/cloud/github/FORBIDDEN_PROBE` or account root key). Prefer a parameter that does not exist **or** exists but role lacks `ssm:GetParameter`—unexpected success fails the job.

**Rationale**: Clarification Option D; aligns with Cognito fork fail-closed norms.

**Alternatives considered**:
- AWS on every PR including forks: rejected (security).
- Allow-only live check: weaker than requested AccessDenied validation.

## 7. Documentation move

**Decision**: Move full reusable-workflow contract from root `README.md` into `build-and-update/README.md`. Root keeps short blurb + links to `build-and-update/`, `cognito-aws-auth/`, `secret-output/`. Document **all** public inputs/secrets alphabetically, including `dry_run` and credential auto-resolution. Note future possible rename of `reusable-workflow.yaml`.

**Rationale**: FR-001–FR-006, FR-013.

**Alternatives considered**: Keep full contract in root and only add a stub package README — rejected (discoverability goal).

## 8. Cross-feature test churn

**Decision**: Update `.github/workflows/test-cognito-aws-auth.yaml` hermetic job to **stop** requiring `github.repository_owner == 'vtex'` in reusable-workflow, and instead assert setup-based / presence-based resolution (e.g. grep for resolution step id/name or absence of owner ternary).

**Rationale**: Contained but necessary; otherwise cognito hermetic CI fails after this feature.

**Alternatives considered**: Leave cognito test broken until separate PR — violates Validated Before Merge.

## 9. Changelog / SemVer

**Decision**: At implement, add/update `CHANGELOG.md` entries under Changed: empty `aws_credential_type` semantics; Added: `dry_run`, `build-and-update` docs package, `test-reusable-workflow`. Treat as minor SemVer bump for the Actions library contract when tagging.

**Rationale**: Constitution VIII / XII.
