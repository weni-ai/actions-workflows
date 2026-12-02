# Feature Specification: Build and Update Workflow Package

**Feature Branch**: `002-build-and-update`

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "Create a dir named build-and-update (you can suggest another better name). Copy the action .github/workflows/reusable-workflow.yaml to this dir and modify this action to work using this directory. Move and adjust the documentation of .github/workflows/reusable-workflow.yaml in the README.md to build-and-update/README.md. On README.md, add the links to this new dir. Ensure the new docs has all inputs documented and sorted. Update the docs to reflect the new paths. In the future, i will remove the .github/workflows/reusable-workflow.yaml, but for compatibility he will continue here. Change the new action in build-and-update/ to If aws_credential_type = "", if ROLE_ARN is define, use aws_credential_type = "role". If aws_credential_type = "", if ROLE_ARN and COGNITO_IDENTITY_POOL_ID is define, use aws_credential_type = "cognito". Do this tests and sets in setup step if possible."

## Origin Without Product Spec

- Product Spec: none
- Problem: The primary build/push/deploy reusable workflow and its docs live only under `.github/workflows/reusable-workflow.yaml` and the root README, which makes the package hard to discover alongside other top-level actions and couples documentation to a path that will eventually be removed. Empty `aws_credential_type` currently defaults by caller organization owner rather than by which AWS secrets the caller actually provided.
- Acceptance criteria: A discoverable `build-and-update` package directory exists with complete, sorted input/secret documentation; the root README links to it; the callable workflow remains at `.github/workflows/reusable-workflow.yaml` (rename deferred); empty `aws_credential_type` resolves from presence of ROLE_ARN / Cognito Identity Pool configuration (preferring Cognito when both are present), ideally during the setup job; existing callers keep working; a public `dry_run` input enables non-mutating end-to-end exercise (build + local target update, no image push, no git commit/push); test boilerplate under `build-and-update/test` plus a CI test workflow validate the contract; AWS allow/deny probes run only on trusted events and never on fork PRs.

## Clarifications

### Session 2026-12-02

- Q: Where should the preferred callable build/push/deploy workflow file live so consumers can invoke it while docs live under `build-and-update/`? → A: Option B — keep the callable file at `.github/workflows/reusable-workflow.yaml`; add `build-and-update/` for docs (and tests); root README links to the package. Also add test files under `build-and-update/` and a CI workflow like `.github/workflows/test-reusable-workflow.yaml` to exercise this workflow.
- Q: How far should the new CI test workflow go when validating the build/push/deploy reusable workflow? → A: Add a public `dry_run` input used for testing. In dry run the workflow still checks out the target, builds the image, and applies the version/update locally, but does not push the image and does not commit or push repository changes. Changes are surfaced in the test environment (fixtures under `build-and-update/test`, e.g. Dockerfile, sample workflow YAML, `deployment.json`) via outputs/diffs/artifacts only. Create that test boilerplate under `build-and-update/test` (or equivalent) and drive it from `.github/workflows/test-reusable-workflow.yaml`.
- Q: How should CI balance PR security with AWS permission checks? → A: Option D — Always run local dry-run + credential-rule tests without AWS; on trusted events only (same-repo PR, push to default branch, or manual), run non-mutating AWS probes for both allowed access and expected AccessDenied; never use AWS secrets on fork PRs; skip AWS probes when secrets/vars are absent without failing the suite.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Discover the build-and-update package docs (Priority: P1)

A consumer engineer looking for the build/push/deploy automation finds a top-level `build-and-update` package with its own README (usage examples, sorted inputs/secrets). The root README links to that package instead of hosting the full contract. The callable `uses:` path remains `.github/workflows/reusable-workflow.yaml` in this feature (rename deferred).

**Why this priority**: Documentation relocation and discoverability are the primary packaging outcome for this iteration.

**Independent Test**: Open root README → follow link to `build-and-update/README.md` → confirm every public input and secret is documented and sorted; confirm examples still use `.github/workflows/reusable-workflow.yaml`.

**Acceptance Scenarios**:

1. **Given** the repository root README, **When** a reader looks for the build/push/deploy workflow, **Then** they see a link to `build-and-update/` (or its README) and no longer depend on the root README as the sole full contract.
2. **Given** `build-and-update/README.md`, **When** a reader reviews Inputs and Secrets, **Then** every public input and secret is listed, descriptions match current behavior (including credential auto-resolution), entries are sorted alphabetically by name, and examples use `.github/workflows/reusable-workflow.yaml`.
3. **Given** a consumer workflow using that documented path, **When** the workflow is triggered with valid configuration, **Then** build/push/deploy behavior matches the prior contract aside from intentional credential-default changes in this feature.

---

### User Story 2 - Keep existing consumer pins working (Priority: P1)

A consumer that already references `.github/workflows/reusable-workflow.yaml` continues to work without required path changes. Docs note that a future rename/removal of that path may happen later; this feature does not introduce a second preferred callable path.

**Why this priority**: Shared automation must not break existing pins while docs move.

**Independent Test**: Confirm documented and existing `uses:` paths both point at `.github/workflows/reusable-workflow.yaml` and that a representative caller configuration still runs.

**Acceptance Scenarios**:

1. **Given** an existing consumer pinned to `.github/workflows/reusable-workflow.yaml`, **When** this feature ships, **Then** that consumer continues to run successfully without changing its workflow file path.
2. **Given** root and package docs, **When** a reader checks the callable path, **Then** they see `.github/workflows/reusable-workflow.yaml` as the current entrypoint and a note that relocation/removal of that filename is future work.

---

### User Story 3 - Resolve empty aws_credential_type from provided AWS config (Priority: P1)

When a caller leaves `aws_credential_type` empty, the packaged workflow decides the auth mode from whether ROLE_ARN and Cognito Identity Pool configuration are present: ROLE_ARN alone → `role`; ROLE_ARN and Cognito Identity Pool ID both present → `cognito`. Explicit `role` or `cognito` always wins. Resolution happens in the setup job when possible so later jobs reuse one decided mode.

**Why this priority**: Replaces organization-owner heuristics with configuration-based defaults that match how callers actually provision secrets.

**Independent Test**: Run or simulate setup with (a) only ROLE_ARN, (b) ROLE_ARN + Cognito pool id sources, (c) explicit `aws_credential_type`; assert the effective mode matches the rules without relying on repository owner name.

**Acceptance Scenarios**:

1. **Given** `aws_credential_type` empty and ROLE_ARN present (secret and/or role input) without a Cognito Identity Pool id from input/secret/vars, **When** setup runs, **Then** effective credential type is `role`.
2. **Given** `aws_credential_type` empty and both ROLE_ARN and a Cognito Identity Pool id are present, **When** setup runs, **Then** effective credential type is `cognito`.
3. **Given** `aws_credential_type` set to `role` or `cognito`, **When** setup runs, **Then** that explicit value is used regardless of which secrets are present.
4. **Given** resolution completed in setup, **When** later jobs authenticate, **Then** they use the same effective credential type decided in setup (no re-derivation from repository owner).

---

### User Story 4 - Fail clearly when empty credential type cannot be resolved (Priority: P2)

If `aws_credential_type` is empty and the workflow cannot decide a mode from ROLE_ARN / Cognito pool presence (for example neither ROLE_ARN nor a usable Cognito pool configuration is available when AWS auth is required), setup fails with a clear message instead of silently assuming an organization default.

**Why this priority**: Removes ambiguous org-based fallbacks; unclear misconfiguration should fail early.

**Independent Test**: Run setup with empty `aws_credential_type` and without ROLE_ARN / Cognito pool sources when AWS auth would be needed; confirm a clear failure message naming the missing configuration.

**Acceptance Scenarios**:

1. **Given** empty `aws_credential_type` and no ROLE_ARN (and no Cognito pool id that would select Cognito with a role), **When** setup attempts to resolve auth mode for a path that needs AWS, **Then** the job fails with an actionable error before registry/deploy mutations.
2. **Given** an invalid explicit `aws_credential_type` value, **When** setup validates it, **Then** the job fails listing allowed values (`role`, `cognito`, or empty).

---

### User Story 5 - Dry-run the workflow against package test fixtures (Priority: P1)

Maintainers (and CI) call the reusable workflow with `dry_run` enabled against boilerplate under `build-and-update/test` (minimal Dockerfile, sample caller/workflow YAML, and a `deployment.json` or equivalent target patch file). The run checks out / uses that test environment, builds the image, and applies the deploy-repo update locally so reviewers can see the resulting file changes, but it never pushes the image and never commits or pushes git changes.

**Why this priority**: Gives an end-to-end, non-mutating proof of build + target-update behavior required by the constitution’s verification rules without touching shared registries or deploy repos.

**Independent Test**: Run `.github/workflows/test-reusable-workflow.yaml` (or equivalent) with `dry_run` against `build-and-update/test`; confirm image build occurs, local patch/diff is produced, and no registry push or git push/commit happens.

**Acceptance Scenarios**:

1. **Given** `dry_run` enabled and test fixtures under `build-and-update/test`, **When** the reusable workflow runs, **Then** it builds the image from the test Dockerfile and applies the target update locally so the changed files (e.g. updated `deployment.json`) are visible as outputs/diffs/artifacts.
2. **Given** the same dry-run execution, **When** the job finishes, **Then** no image was pushed to a registry and no commit or push was made to any repository.
3. **Given** `dry_run` disabled (default), **When** a normal consumer run succeeds, **Then** push and deploy-commit behavior remain as today.
4. **Given** the CI test workflow on push/PR, **When** it runs, **Then** it invokes the reusable workflow in dry-run mode against the package test boilerplate and fails the PR if that dry run fails.

---

### User Story 6 - Trusted AWS allow and deny probes without exposing fork PRs (Priority: P1)

On trusted events only (same-repository pull request, push to the default branch, or manual dispatch), CI may use AWS credentials to run non-mutating probes: one path that confirms allowed access still works, and one path that expects permission denied (e.g. forbidden parameter/action) so overly broad roles are caught. Fork pull requests never receive AWS credentials for these probes. If required secrets/vars are absent on a trusted event, the AWS probe jobs skip without failing the overall suite; local dry-run and credential-rule checks still run everywhere.

**Why this priority**: Satisfies the need to validate real AWS permission boundaries without weakening fork-PR security.

**Independent Test**: On a fork PR, confirm AWS probe jobs do not authenticate; on a trusted event with secrets, confirm allow probe succeeds and deny probe fails closed with AccessDenied (test passes because denial is expected); with secrets absent, confirm probes skip and dry-run still gates the PR.

**Acceptance Scenarios**:

1. **Given** a fork pull request, **When** the package CI test workflow runs, **Then** AWS credentialed probe jobs do not run (or refuse credentials) while local dry-run / credential-rule checks still execute.
2. **Given** a trusted event with required AWS configuration present, **When** probes run, **Then** an allow check succeeds with a non-mutating call and a deny check observes AccessDenied (or equivalent) for a known-forbidden action/parameter.
3. **Given** a trusted event without required AWS secrets/vars, **When** the workflow runs, **Then** AWS probe jobs skip without failing CI, and local dry-run results still determine pass/fail for the non-AWS path.

---

### Edge Cases

- Explicit `aws_credential_type=cognito` with ROLE_ARN but missing pool id → fail clearly (existing Cognito contract), not silent fall back to role.
- Explicit `aws_credential_type=role` even when Cognito pool id is also present → stay on role path.
- Cognito pool id present only via input, only via secret, or only via repository variable → all count as “defined” for auto-resolution when ROLE_ARN is also present.
- ROLE_ARN present only via `aws_role_arn` input (secret empty) → counts as ROLE_ARN defined for auto-resolution.
- Pull-request / fork trust rules from the Cognito auth feature remain in force; auto-resolution must not bypass them.
- Because the callable path is unchanged in this feature, there is no dual-path drift risk; future rename of `reusable-workflow.yaml` is out of scope.
- `dry_run=true` MUST NOT push images, MUST NOT commit, and MUST NOT push git changes even if credentials for those operations are present.
- `dry_run` local updates operate on the test environment / checkout (fixtures under `build-and-update/test` for CI); resulting changes are reported (summary, diff, and/or artifact) and MUST NOT be committed back to this repository by the test workflow.
- Default `dry_run` is off so production consumer pipelines are unchanged unless they opt in.
- Fork PRs MUST NOT obtain AWS credentials for package AWS probes; same-repo PRs / default-branch pushes / manual dispatch are the trusted set for those probes.
- AWS probes MUST be non-mutating (no registry push, no deploy-repo commit); the deny probe MUST treat unexpected success (permission granted) as a failure.
- Missing AWS secrets on trusted events skip probes; they MUST NOT skip or waive the local dry-run gate.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The repository MUST provide a top-level package directory named `build-and-update` as the documented home (and test home) for the build/push/deploy automation.
- **FR-002**: The callable build/push/deploy workflow MUST remain at `.github/workflows/reusable-workflow.yaml` in this feature. Renaming or moving that file to a `build-and-update`-named path is out of scope (future work). `build-and-update/` holds documentation and test materials for that workflow.
- **FR-003**: Root `README.md` MUST stop being the sole full contract for this workflow: it MUST link to `build-and-update/` (README) and MAY keep a short summary only.
- **FR-004**: `build-and-update/README.md` MUST document all public inputs and secrets of the workflow, sorted alphabetically by name, with descriptions updated for credential auto-resolution behavior and the current callable path.
- **FR-005**: Usage examples in `build-and-update/README.md` MUST use `.github/workflows/reusable-workflow.yaml` as the `uses:` path.
- **FR-006**: Docs MUST note that `.github/workflows/reusable-workflow.yaml` remains the callable entrypoint today and that a future path rename/removal may occur later.
- **FR-007**: When `aws_credential_type` is non-empty, the workflow MUST use that value (`role` or `cognito`) and MUST reject other values with a clear error.
- **FR-008**: When `aws_credential_type` is empty and ROLE_ARN is defined and a Cognito Identity Pool id is defined (input, secret, or vars), the workflow MUST set effective credential type to `cognito`.
- **FR-009**: When `aws_credential_type` is empty and ROLE_ARN is defined but no Cognito Identity Pool id is defined, the workflow MUST set effective credential type to `role`.
- **FR-010**: Credential-type resolution and validation SHOULD run in the setup job (preferred) and expose the effective mode to later jobs so they do not re-apply organization-owner heuristics.
- **FR-011**: Organization-owner-based defaulting (`vtex` → cognito, otherwise role) MUST NOT remain the resolution rule for empty `aws_credential_type`.
- **FR-012**: Public inputs, secrets, and deploy side effects MUST remain backward compatible except for the intentional empty-`aws_credential_type` resolution change.
- **FR-013**: Documentation and workflow metadata MUST stay aligned (every public input/secret appears in both places), including the new `dry_run` input.
- **FR-014**: The workflow MUST expose a public `dry_run` input (default off). When `dry_run` is enabled, the workflow MUST still perform checkout of the configured target, build the image, and apply the target version/update locally, and MUST NOT push the image to a registry and MUST NOT commit or push git changes.
- **FR-015**: When `dry_run` is enabled, the workflow MUST make the local resulting changes observable to the caller (job summary and/or uploaded artifact containing diffs or updated files) without persisting them via git push.
- **FR-016**: The repository MUST add test boilerplate under `build-and-update/test` (or equivalent) including at least a minimal Dockerfile, a sample caller/workflow YAML, and a target patch file such as `deployment.json` suitable for a dry-run exercise.
- **FR-017**: The repository MUST add a CI workflow under `.github/workflows/` (e.g. `test-reusable-workflow.yaml`) that calls the reusable workflow with `dry_run` enabled against the `build-and-update/test` boilerplate on push/PR so dry-run failures fail CI. This local dry-run path MUST NOT require AWS secrets.
- **FR-018**: Package/CI verification MUST also cover credential auto-resolution cases (ROLE_ARN-only → `role`, ROLE_ARN+Cognito pool → `cognito`, explicit values) so that change does not rely solely on manual review.
- **FR-019**: On trusted events only (same-repository pull request, push to the default branch, or manual dispatch), the CI workflow MUST offer non-mutating AWS probes when required secrets/vars are present: (1) an allow probe confirming permitted access still works, and (2) a deny probe that expects AccessDenied (or equivalent) for a known-forbidden parameter/action and fails if access is unexpectedly granted.
- **FR-020**: Fork pull requests MUST NOT receive AWS credentials for these probes. When secrets/vars are absent on a trusted event, AWS probe jobs MUST skip without failing the suite.

### Key Entities

- **Build-and-update package**: Top-level directory that owns consumer-facing documentation and test materials for the build image → push registry → update target deploy repo automation whose callable entrypoint remains `.github/workflows/reusable-workflow.yaml` in this feature.
- **Callable reusable workflow path**: `.github/workflows/reusable-workflow.yaml` — current and preferred consumer `uses:` path until a future rename.
- **Dry run**: Opt-in mode that builds and applies local target updates for verification without registry push or git commit/push.
- **Test boilerplate (`build-and-update/test`)**: Minimal fixture environment (Dockerfile, sample YAML, `deployment.json` or equivalent) used as the dry-run test target.
- **Package CI test workflow**: Repository workflow (e.g. `test-reusable-workflow.yaml`) that invokes the reusable workflow in dry-run mode against the test boilerplate.
- **Effective AWS credential type**: Resolved mode (`role` or `cognito`) after applying explicit input or auto-resolution rules; consumed by auth steps across jobs.
- **ROLE_ARN presence**: True when `secrets.ROLE_ARN` and/or non-empty `aws_role_arn` input is available to the workflow.
- **Cognito Identity Pool presence**: True when a non-empty pool id is available from `aws_cognito_identity_pool_id` input, `COGNITO_IDENTITY_POOL_ID` secret, or `COGNITO_IDENTITY_POOL_ID` repository variable.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A new consumer can locate the workflow docs from the root README in under one minute via a direct link to `build-and-update/`.
- **SC-002**: `build-and-update/README.md` lists 100% of public inputs and secrets, sorted alphabetically, with `uses:` examples pointing at `.github/workflows/reusable-workflow.yaml`.
- **SC-003**: Existing consumers using `.github/workflows/reusable-workflow.yaml` require zero path changes to keep running after this feature merges.
- **SC-004**: Automated verification covers empty `aws_credential_type` → `role` (ROLE_ARN only), → `cognito` (ROLE_ARN + Cognito pool id), plus explicit `role` and `cognito` cases.
- **SC-005**: Empty `aws_credential_type` no longer depends on repository owner name for resolution (verifiable without owner heuristics).
- **SC-006**: Reviewers can confirm blast radius: docs + `build-and-update/test` fixtures, callable path unchanged, `dry_run` input added (default off), CI test workflow added, credential default rule change only for empty `aws_credential_type`.
- **SC-007**: A CI dry-run against `build-and-update/test` completes with a successful local image build and observable local target-file changes, with zero registry pushes and zero git commits/pushes, and without requiring AWS secrets.
- **SC-008**: With `dry_run` left at default, consumer pipelines retain previous push/deploy side effects (aside from credential auto-resolution when `aws_credential_type` is empty).
- **SC-009**: On a fork PR, package CI never establishes AWS credentials for probe jobs; local dry-run still runs.
- **SC-010**: On a trusted event with secrets present, allow probe succeeds and deny probe observes expected AccessDenied; if the deny target is unexpectedly allowed, CI fails.

## Assumptions

- Directory name stays `build-and-update` (no rename to `build-push-deploy` in this feature).
- “ROLE_ARN is defined” includes non-empty `aws_role_arn` input as well as `secrets.ROLE_ARN`.
- “COGNITO_IDENTITY_POOL_ID is defined” includes non-empty values from input, secret, or repository variable (same precedence sources already used by Cognito auth).
- When both ROLE_ARN and Cognito pool id are present, Cognito wins for empty `aws_credential_type` (more specific of the two user rules).
- Cognito pool id alone without ROLE_ARN does not select a successful Cognito auth path; resolution fails clearly when AWS auth is required.
- Renaming/moving `.github/workflows/reusable-workflow.yaml` is out of scope for this feature (future work).
- Security constraints from the Cognito AWS auth feature (no secret leakage; refuse untrusted fork PRs) remain in force and are not reopened here.
- Changelog / SemVer bump for public contract changes (`dry_run`, credential default behavior) will be handled when implementing, per constitution.
- `dry_run` defaults to off/false; only CI/test callers and explicit opt-in consumers enable it.
- CI dry-run uses in-repo fixtures under `build-and-update/test` as the build context and as the target update environment (not a production deploy repository).
- Observability of dry-run changes means job summary and/or CI artifacts (diffs or updated files); the test workflow does not open PRs or commit those results back.
- Trusted events for AWS probes: same-repository pull request, push to the default branch, and `workflow_dispatch` (manual). Exact forbidden SSM parameter/action for the deny probe is chosen at implementation time and documented in the test workflow.
