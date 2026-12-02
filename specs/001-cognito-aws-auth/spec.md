# Feature Specification: Cognito AWS Auth for Reusable Workflow

**Feature Branch**: `001-cognito-aws-auth`

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "Modify reusable-workflow to support AWS login via Cognito Identity Pool (in addition to existing role OIDC auth), with `aws_credential_type` input defaulting to `role`, debug logging for Cognito, documentation, and tests. Prefer max compatibility with existing secrets/envs; stop if not possible. Prefer first-party Cognito exchange plus official `aws-actions/configure-aws-credentials` wherever possible. Harden against secret leakage in logs, cache, artifacts, and untrusted fork/PR execution."

## Origin Without Product Spec

- Product Spec: none
- Problem: The reusable workflow only authenticates to AWS via direct GitHub OIDC → STS assume-role. Infrastructure now exposes a Cognito Identity Pool path so role trust can use mapped GitHub claims (session tags). Consumers need an opt-in path without breaking existing role-based callers.
- Acceptance criteria: Callers with default settings keep current AWS auth behavior; callers selecting Cognito obtain temporary AWS credentials usable for the same downstream registry/SSM/deploy steps; Cognito path prefers the official AWS credentials Action for assume-role after a minimal first-party Cognito token exchange; credentials must not leak via logs, cache, artifacts, or untrusted fork/PR runs; Cognito path is documented and covered by a validation workflow.

## Clarifications

### Session 2026-12-02

- Q: Should `cognito-aws-auth` both exchange the Cognito token and call official `configure-aws-credentials`, or only exchange and leave assume-role to the workflow? → A: Option A — action does Cognito exchange + calls `configure-aws-credentials` internally; job gets env credentials; no Cognito token output.
- Q: Which runs must the reusable workflow treat as untrusted and refuse to obtain AWS credentials for? → A: Option A — fail closed only for `pull_request` from a fork; same-repo PRs may still authenticate when secrets/config allow.
- Q: How far should the Cognito validation workflow go in this repository’s CI? → A: Option B — hermetic contract tests always; optional live non-mutating identity check that skips when required secrets/vars are absent.
- Q: How should `aws-actions/configure-aws-credentials` be pinned on the Cognito path? → A: Major version tag of the latest trusted official release line (`@v6` as of 2026-12-02); do not require commit SHA.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Keep existing role-based AWS auth by default (Priority: P1)

A consumer repository already calling the reusable workflow with `ROLE_ARN` (and no new inputs) continues to authenticate to AWS the same way as today and completes build/push/deploy without configuration changes.

**Why this priority**: Backward compatibility is non-negotiable for a shared workflow used across many repositories.

**Independent Test**: Invoke the reusable workflow (or its auth surface) with `aws_credential_type` omitted or set to `role` and an existing `ROLE_ARN`; confirm AWS caller identity succeeds and no Cognito Identity Pool identifier is required.

**Acceptance Scenarios**:

1. **Given** a caller that only provides the existing role secret and omits `aws_credential_type`, **When** the workflow runs, **Then** authentication uses the current role-based OIDC path and succeeding steps that need AWS still work.
2. **Given** a caller that sets `aws_credential_type` to `role`, **When** the workflow runs, **Then** behavior matches the pre-feature authentication path.

---

### User Story 2 - Opt in to Cognito Identity Pool authentication (Priority: P1)

A consumer that should assume the Cognito-trusted build role sets `aws_credential_type` to `cognito` and supplies the Cognito Identity Pool identifier (plus the role to assume). The workflow exchanges the GitHub OIDC token through Cognito and assumes the role, then continues the same build/push/deploy work.

**Why this priority**: This is the new capability justified by the applied Cognito pool and Cognito-trusting IAM role.

**Independent Test**: With Cognito mode enabled and valid pool + role configuration for an allowed repository, confirm temporary AWS credentials are established and a non-mutating AWS identity check succeeds before later jobs proceed.

**Acceptance Scenarios**:

1. **Given** `aws_credential_type=cognito` and valid Cognito pool + role configuration, **When** auth runs, **Then** the job obtains temporary AWS credentials via the Cognito classic (basic) identity flow and can call AWS as the intended role.
2. **Given** Cognito mode with an invalid or missing pool identifier, **When** auth runs, **Then** the job fails clearly before performing registry or deploy mutations.
3. **Given** Cognito mode from a repository not allowed by the role trust (outside `weni-ai/*` / `vtex/*` as configured in IAM), **When** assume-role is attempted, **Then** authentication fails without leaking secrets in logs.

---

### User Story 3 - Debug Cognito authentication when enabled (Priority: P2)

An engineer troubleshooting Cognito auth enables the existing `debug` input and sees non-secret diagnostic information about the Cognito auth path (pool id presence, auth flow chosen, region, role ARN shape, identity/assume steps status) without printing tokens or credentials.

**Why this priority**: Cognito adds exchange steps that are hard to diagnose without targeted logging; debug must remain opt-in and secret-safe.

**Independent Test**: Run Cognito auth with `debug=true` and confirm useful non-secret diagnostics appear; run with `debug` off and confirm those diagnostics are absent; confirm tokens/keys are masked/not printed in either case.

**Acceptance Scenarios**:

1. **Given** Cognito mode and `debug` enabled, **When** auth runs, **Then** a debug step emits useful non-secret logs about Cognito authentication progress.
2. **Given** Cognito mode and `debug` disabled, **When** auth runs, **Then** verbose Cognito diagnostics are not printed.
3. **Given** any Cognito auth attempt, **When** logs are inspected, **Then** OIDC tokens, access keys, secret keys, and session tokens are never printed in plaintext.

---

### User Story 4 - Prevent credential leakage and untrusted execution abuse (Priority: P1)

Temporary AWS credentials and OIDC/Cognito tokens must not become available to an attacker through workflow logs, caches, uploaded artifacts, job outputs, or runs triggered from untrusted forks / pull requests. Auth that can obtain AWS credentials must not run in contexts where untrusted code can read those credentials or exfiltrate them.

**Why this priority**: A leaked session token from a shared reusable workflow can be used by an attacker against AWS until expiry; fork PR and artifact/cache paths are common CI leak vectors.

**Independent Test**: Review Cognito auth steps for masking and non-persistence; confirm auth that yields AWS credentials does not run on untrusted fork pull_request contexts (or equivalent guard); confirm no credential/token files are uploaded as artifacts or written into shared caches.

**Acceptance Scenarios**:

1. **Given** a successful Cognito auth, **When** inspecting logs, step summaries, job outputs, caches, and artifacts from that run, **Then** no GitHub OIDC token, Cognito token, access key, secret key, or session token appears in plaintext or in retrievable stored artifacts/caches.
2. **Given** a `pull_request` event from a fork, **When** the reusable workflow would otherwise perform Cognito or role AWS authentication that yields usable credentials, **Then** that authentication is skipped or fails closed so the fork run cannot obtain usable AWS credentials (same-repo pull requests may still authenticate when configuration allows).
3. **Given** temporary token material written to disk during Cognito exchange (if any), **When** the auth step finishes (success or failure), **Then** that material is removed from the runner workspace and was never published as an artifact or cache entry.

---

### User Story 5 - Document contract and provide a validation test (Priority: P2)

Maintainers and consumers can read documented inputs/secrets for Cognito mode in `cognito-aws-auth/README.md`, with a link from the root `README.md`. Existing `secret-output` documentation moves from the root README into `secret-output/README.md`, also linked from the root README. The repository includes a test workflow (patterned after `test-secret-output`) with always-on hermetic Cognito contract checks plus an optional live non-mutating AWS identity check that skips when Cognito/role configuration secrets or vars are absent.

**Why this priority**: Shared workflow contract changes must be discoverable and regression-tested; action docs belong next to each action with a clear root index.

**Independent Test**: Review `cognito-aws-auth/README.md`, `secret-output/README.md`, and root README links; run the validation workflow and confirm hermetic checks fail on contract regressions; with secrets present, confirm the optional live identity check runs and stays non-mutating; without secrets, confirm that live job skips without failing the suite.

**Acceptance Scenarios**:

1. **Given** the updated documentation layout, **When** a reader opens the root README, **Then** they find links to `cognito-aws-auth/README.md` and `secret-output/README.md`, and Cognito mode inputs/secrets/resolution order are documented in the Cognito action README.
2. **Given** the validation workflow without live Cognito secrets, **When** it runs on a push/PR, **Then** hermetic contract checks still run and fail on packaging/contract regressions, while the live identity job skips without failing CI.
3. **Given** the validation workflow with required Cognito/role configuration available, **When** the optional live job runs, **Then** it performs a non-mutating identity check only (no registry push or deploy mutation).
4. **Given** the root README after the change, **When** comparing to prior secret-output content, **Then** the detailed secret-output docs live under `secret-output/README.md` rather than inline in the root README.

---

### Edge Cases

- Invalid `aws_credential_type` value (neither `role` nor `cognito`) fails with a clear error.
- Cognito mode without a role ARN fails before AWS calls that require credentials.
- Cognito mode without a pool identifier from input, secret, or vars fails before token exchange.
- When more than one pool-id source is set, input wins over secret, and secret wins over vars.
- Role mode must not require Cognito pool configuration.
- Auth failure must not proceed to image push or deploy mutation steps.
- Debug mode must not unmask credentials even on failure.
- Jobs that currently re-authenticate (setup / build / merge / deploy) must use the same credential type consistently for a given workflow run.
- Fork `pull_request` runs must not receive AWS credentials from either auth mode; same-repo pull requests are allowed when configured.
- Credential or token files left on disk after a failed Cognito exchange must still be cleaned up (including job cancellation).
- Cognito web identity tokens must not be passed across jobs via outputs, artifacts, or caches; each job that needs AWS must perform its own Cognito exchange + assume-role.
- Token files must live under the runner temp directory (not the checked-out workspace) with restrictive permissions.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The reusable workflow MUST accept an input `aws_credential_type` with allowed values `role` and `cognito`, defaulting to `role`.
- **FR-002**: When `aws_credential_type` is `role` (or defaulted), the workflow MUST retain the existing GitHub OIDC → STS assume-role authentication behavior for callers that already work today, using the official `aws-actions/configure-aws-credentials` Action pinned to major version `@v6` (upgrade existing `@v4` references in the reusable workflow to `@v6` for consistency).
- **FR-003**: When `aws_credential_type` is `cognito`, the workflow MUST authenticate using Cognito Identity Pool classic (basic) flow: exchange the GitHub OIDC token via Cognito for a Cognito-issued web identity token, then assume the configured IAM role with that token (matching the applied pool with classic flow enabled and the Cognito-trusting role).
- **FR-004**: Cognito mode MUST reuse existing role and region configuration where possible (`ROLE_ARN` / equivalent role source, and `aws_region`) so callers do not reinvent role and region settings.
- **FR-005**: The reusable workflow MUST accept an input `aws_cognito_identity_pool_id` (default empty string). During setup, Cognito mode MUST resolve the Cognito Identity Pool ID using the first non-empty value among, in order: input `aws_cognito_identity_pool_id`, secret `COGNITO_IDENTITY_POOL_ID`, then variable `vars.COGNITO_IDENTITY_POOL_ID`. If Cognito mode is selected and all three are empty, setup MUST fail with a clear error before token exchange.
- **FR-006**: Cognito authentication MUST be packaged as a first-party reusable action under `cognito-aws-auth/` (same reuse pattern as `secret-output/`). That action MUST (1) perform the Cognito-specific exchange (GitHub OIDC → Cognito Identity Pool web identity token) and (2) immediately call official `aws-actions/configure-aws-credentials@v6`, for example via web-identity token file support, so the job environment receives temporary AWS credentials. The action MUST NOT expose the Cognito web identity token as an action output. The reusable workflow MUST invoke this action for Cognito mode rather than performing assume-role itself. Third-party Cognito marketplace actions MUST NOT be used.
- **FR-007**: When `debug` is enabled and Cognito mode is active, the workflow MUST emit a dedicated debug step with useful non-secret Cognito auth diagnostics.
- **FR-008**: All Cognito and role auth paths MUST prevent leakage of GitHub OIDC tokens, Cognito tokens, and AWS temporary credentials across: workflow logs, step summaries, plaintext job outputs, Actions caches, and uploaded artifacts. Sensitive values MUST be masked. Token/credential material MUST NOT be persisted in caches or artifacts. Any on-disk token files used during exchange MUST be written only under the runner temporary directory (never the workspace checkout), with restrictive file permissions, and MUST be removed after use including on failure or cancellation (for example via a guaranteed cleanup path).
- **FR-008a**: The Cognito web identity token MUST NOT be exposed as a reusable-workflow job output or passed between jobs. Each job that needs AWS access in Cognito mode MUST perform its own Cognito exchange and assume-role in-process. Only non-secret orchestration data (and existing secret-output–protected values such as role ARN / registry settings) may cross jobs.
- **FR-009**: Documentation MUST include: (1) `cognito-aws-auth/README.md` describing the Cognito action contract (inputs, outputs, pool-id resolution, use of official configure-aws-credentials after exchange, debug behavior, security notes including fork/PR risk); (2) a link to that README from the root `README.md`; (3) `secret-output/README.md` containing the secret-output documentation currently inline in the root README; (4) root README updated to link to `secret-output/README.md` instead of embedding that detail; (5) root README coverage of reusable-workflow inputs `aws_credential_type` and `aws_cognito_identity_pool_id`, related secrets/vars, and migration notes for Cognito mode; (6) an explicit security note that the Cognito Identity Pool ID and AWS account ID are not credentials—authorization depends on IAM role trust conditions (for example repository session tags)—and that any repository matching the trust allow-list can attempt assume-role.
- **FR-010**: The repository MUST add a CI validation workflow similar to `test-secret-output.yaml` that always runs hermetic Cognito auth packaging/contract checks. It MUST also include an optional live Cognito authentication job that performs only a non-mutating AWS identity check, is explicitly labeled as live/integration, and skips (does not fail the workflow) when required secrets/vars for Cognito mode are absent.
- **FR-011**: Cognito mode MUST use an OIDC token audience suitable for Cognito Identity (`cognito-identity.amazonaws.com` per Cognito Identity Pool Auth guidance), distinct from the existing role-mode STS audience where required.
- **FR-012**: Changing credential type MUST remain backward compatible: existing callers that do not set `aws_credential_type` MUST keep working without new Cognito configuration.
- **FR-013**: Auth that can yield usable AWS credentials MUST fail closed for `pull_request` events from forks (detectable as a forked head repository). The reusable workflow MUST NOT obtain AWS credentials in that context—even if pool id or role ARN are supplied via inputs or vars. Same-repository pull requests MAY still authenticate when secrets/config allow (preserving existing setup behavior such as SSM reads). Consumers remain responsible for not running untrusted code in the same job after credentials are present.
- **FR-014**: Role mode remains the default so Cognito adoption is explicit. Official `aws-actions/configure-aws-credentials` MUST be preferred whenever it can perform a step safely: directly for role mode, and inside `cognito-aws-auth` for Cognito mode after token exchange. First-party code outside that Action is limited to the Cognito exchange gap plus orchestration/guards. References to that Action (role and Cognito paths) MUST use the major version pin `@v6`; commit SHA pinning is not required for this trusted official Action.
- **FR-015**: Consumer documentation MUST warn that IAM trust for the Cognito-backed role (as currently applied) allows repositories matching org patterns such as `weni-ai/*` and `vtex/*`; tightening by `job_workflow_ref`, environment, or ref is an infrastructure concern outside this repository but consumers MUST understand blast radius before enabling Cognito mode.

### Key Entities

- **Credential Type**: Selector (`role` | `cognito`) controlling which AWS authentication path the reusable workflow uses for a run.
- **Role Assumption Target**: The IAM role ARN already represented by existing `ROLE_ARN` (or equivalent) — for Cognito mode this is the Cognito-trusting role (for example `github-action-build`).
- **Cognito Identity Pool**: The identity pool that maps GitHub OIDC claims to principal tags and issues a Cognito token used for assume-role (applied pool id observed: `us-east-1:7ba02472-681d-4dae-8e36-39be86337f81` in account `869898323958`).
- **Auth Debug Context**: Opt-in diagnostic view of Cognito auth progress excluding secrets.
- **Trusted AWS Credentials Action**: The official `aws-actions/configure-aws-credentials` Action used for role-mode OIDC assume-role and for Cognito-mode assume-role after the Cognito token exchange.
- **Untrusted Execution Context**: A `pull_request` run whose head repository is a fork of the base repository; AWS credential acquisition must fail closed for these runs.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of existing callers that omit `aws_credential_type` continue to authenticate successfully with no new required Cognito configuration.
- **SC-002**: A correctly configured Cognito-mode caller obtains usable temporary AWS credentials and can complete a non-mutating identity check in under 60 seconds of auth steps under normal conditions.
- **SC-003**: With `debug` enabled, engineers can diagnose Cognito auth failures from workflow logs without any credential or OIDC/Cognito token appearing in plaintext (spot-check of failing and succeeding runs).
- **SC-004**: Documentation lists every Cognito-mode required setting; a new consumer can switch from role mode to Cognito mode using only the documented contract.
- **SC-005**: Hermetic Cognito auth validation fails the change if the reusable Cognito auth contract regresses for the cases it covers; absence of live Cognito secrets does not fail CI; when live secrets are present, the optional identity check succeeds without mutating AWS resources.
- **SC-006**: Cognito authentication is delivered via the first-party `cognito-aws-auth` action for the Cognito exchange only, with official `configure-aws-credentials` used for assume-role when possible; consumers can discover this from the root README link and the action’s own README without relying on a third-party Cognito Action.
- **SC-007**: Spot-check of Cognito-mode runs shows zero credential/token material in logs, summaries, artifacts, or caches; untrusted fork PR runs do not receive usable AWS credentials from this workflow.
- **SC-008**: Cognito web identity tokens never appear as cross-job outputs; a cancelled Cognito auth job leaves no readable token file in the workspace afterward on GitHub-hosted runners.

## Assumptions

- The applied Cognito Identity Pool uses classic flow (`allow_classic_flow = true`), unauthenticated identities disabled, and principal tag mappings for `actor`, `event`←`event_name`, `ref`, `repository`, `run_id`, `sha`.
- The applied IAM role `github-action-build` trusts `cognito-identity.amazonaws.com` with audience equal to the pool id and repository tag allow-list `weni-ai/*` and `vtex/*`.
- Default credential type remains `role` to preserve fleet-wide compatibility.
- `ROLE_ARN` remains the preferred source for the role to assume in both modes when present.
- AWS account id for Cognito API calls can be derived from the role ARN when not separately provided.
- Live Cognito CI is optional and skips when secrets/vars are absent; when present it MUST remain non-mutating (identity check only).
- Enhanced Cognito auth flow and role-chaining are out of scope for this feature.
- Cognito Identity Pool ID resolution precedence is: input `aws_cognito_identity_pool_id` → secret `COGNITO_IDENTITY_POOL_ID` → `vars.COGNITO_IDENTITY_POOL_ID` (first non-empty wins).
- Documentation for composite actions lives beside each action (`cognito-aws-auth/README.md`, `secret-output/README.md`) with the root README acting as an index with links.
- Official `aws-actions/configure-aws-credentials@v6` can assume a role from a Cognito-issued web identity token (for example via `web-identity-token-file`); first-party code only fills the Cognito exchange gap.
- Existing workflow already skips some AWS/registry mutations on `pull_request`; Cognito mode must preserve and extend fail-closed behavior for untrusted contexts, not weaken it.
- Classic Cognito flow allows any caller with a valid GitHub OIDC token to obtain a Cognito token for a known pool id; AWS authorization is enforced at assume-role by IAM trust conditions, not by secrecy of the pool id.
- Same-repository pull requests that legitimately receive secrets may still authenticate today for setup (for example SSM reads); the mandatory fail-closed rule targets untrusted fork / untrusted-code contexts, not every `pull_request` event.
- GitHub-hosted runners are the primary target; self-hosted runners amplify leftover-file risk and MUST follow the same temp-dir + cleanup rules.

## Residual Risks (accepted / outside this change)

- IAM trust allow-list `weni-ai/*` and `vtex/*` means any workflow in those orgs that can obtain a GitHub OIDC token and knows pool id + role ARN can attempt to assume the Cognito-backed role. Narrowing trust (workflow ref, environment, branch) is an infrastructure change, not this repository’s scope.
- Pool id in `vars` is readable to workflows in the repo; that is acceptable because pool id is not a credential, provided IAM trust remains correct.
- Official `aws-actions/configure-aws-credentials` is treated as a trusted maintained Action; major version `@v6` is the required pin for both role and Cognito paths (no commit SHA requirement for this dependency).

## Out of Scope

- Changing IAM role trust policies or Cognito pool configuration in infrastructure repositories.
- Migrating all existing consumers from role mode to Cognito mode automatically.
- Supporting credential types other than `role` and `cognito`.
- Using Cognito User Pools (this feature is Cognito Identity Pools only).
- Commit-SHA pinning of `aws-actions/configure-aws-credentials` (explicitly not required; use `@v6`).
