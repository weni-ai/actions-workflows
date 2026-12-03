# Feature Specification: Fix AWS probe auth and skip unused secret parameters

**Feature Branch**: `003-fix-probe-ssm`

**Created**: 2026-12-02

**Status**: Draft

**Input**: User description: "Fix the test https://github.com/weni-ai/actions-workflows/actions/runs/46963604635/job/143758299700. View the context and point the right direction. Maybe is user cognito auth to get this parameter. A get a error when run the test. /cloud/registry/PASSWORD is get from AWS ssm, but this is not used. Fix it, if a parameter is not used, dont get it."

## Origin Without Product Spec

- Product Spec: none
- Problem: Trusted AWS allow/deny probe jobs fail to authenticate because they use a different credential path than the working build workflow (OIDC assume-role fails while Cognito auth succeeds). Separately, setup retrieves secret parameters that the run never uses (for example registry password when username/password login is not the active path), causing unnecessary secret access and failures when the role lacks permission for unused parameters.
- Acceptance criteria: Trusted AWS probes authenticate using the same credential mode the reusable workflow would resolve for this repository (Cognito when that is the configured/auto-selected mode) and complete successfully when secrets are present; secret parameters are fetched from the secret store only when the run actually needs them; unused default parameters such as registry password are not retrieved.

## Clarifications

### Session 2026-12-02

- Q: Should this change skip unused secret-store fetches for every setup secret (encode secret, VCS token, registry URL/username/password), or only for registry password? → A: All setup secret-store fetches — retrieve each parameter only when that run will use it (registry password is the first concrete case of the general rule).
- Q: On a dry-run (no registry login / image push), should setup still fetch registry login secrets if those values would be needed for a normal non-dry-run? → A: Yes — dry-run fetches the same secrets a normal run would (need assessed as for the equivalent non-dry-run path), provided existing secret-handling controls remain (masking, no plaintext secret logs, no AWS credentials on fork PRs).
- Q: When Cognito is the resolved credential mode, what configuration must be present before trusted AWS allow/deny probes attempt authentication? → A: ROLE_ARN + Cognito identity pool configuration (input, secret, or variable); skip probes without failing the suite if either is missing.
- Q: If the probe gate passes but Cognito authentication then fails, should the probe job fail the suite or skip? → A: Fail the probe job (and thus the suite check); do not soft-skip after a passed gate.
- Q: Should the registry password secret-store default stay `/cloud/registry/PASSWORD` or become empty; and what happens on a needed read failure? → A: Keep default path + need-gate; on a needed read failure set the value to empty, log the error clearly (without secret contents), and continue (do not fail the job solely for that soft read).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Trusted AWS probes authenticate like the real workflow (Priority: P1)

As a maintainer watching CI on a trusted event (same-repository pull request, push to the default branch, or manual dispatch), I need the AWS allow and deny probes to obtain credentials the same way a normal build does for this repository, so probes pass when the build can already talk to AWS and do not fail solely because the probe used a mismatched auth path.

**Why this priority**: The failing probe jobs currently break the test suite even though the local dry-run path successfully authenticates and proceeds. Green, trustworthy probes are required to keep the suite meaningful.

**Independent Test**: On a trusted event with the repository’s usual AWS configuration present, run allow and deny probes; confirm both authenticate and finish (allow succeeds; deny observes expected denial). Confirm fork pull requests still never receive probe credentials.

**Acceptance Scenarios**:

1. **Given** a trusted event and the repository’s Cognito-capable AWS configuration is present, **When** allow and deny probes run, **Then** both obtain credentials via the Cognito-aligned path (not a failing OIDC-only assume-role path) and the allow probe completes a non-mutating identity check successfully.
2. **Given** a trusted event and Cognito-capable AWS configuration is present, **When** the deny probe attempts the documented forbidden secret parameter, **Then** it observes AccessDenied (or equivalent denial/not-found) and the job passes because denial is expected.
3. **Given** a fork pull request, **When** the test suite runs, **Then** AWS probe jobs do not authenticate and do not attempt secret-store reads.
4. **Given** a trusted event but required AWS configuration is absent (for Cognito mode: missing ROLE_ARN or missing Cognito identity pool configuration; for role mode: missing ROLE_ARN), **When** probes are gated, **Then** they skip without failing the overall suite.
5. **Given** a trusted event where the Cognito-mode gate passed (ROLE_ARN and Cognito pool configuration present) but Cognito authentication fails, **When** the probe job runs, **Then** the job fails the suite check (it does not soft-skip remaining probe steps).

---

### User Story 2 - Do not fetch secret parameters that this run will not use (Priority: P1)

As a workflow consumer (or CI dry-run), I need the setup phase to retrieve only the secret parameters that the current run will actually consume, so a missing or unauthorized unused parameter (such as registry password when registry login uses the AWS role path instead of username/password) does not break the run.

**Why this priority**: Fetching unused secrets expands the blast radius of permissions, can fail the job unnecessarily, and contradicts least privilege. The reported `/cloud/registry/PASSWORD` fetch is the concrete instance of this rule.

**Independent Test**: Configure a run that authenticates to AWS and uses role-based registry login (no registry username / password login). Confirm registry password is not retrieved from the secret store. Configure a run that does use username/password registry login and confirm the password is retrieved (or taken from an explicit override) only then.

**Acceptance Scenarios**:

1. **Given** a run (including dry-run) where the equivalent non-dry-run path would not use username/password registry login (role-based registry login or no registry login needed), **When** setup resolves secrets, **Then** the default registry password secret-store parameter is not retrieved.
2. **Given** a run (including dry-run) where the equivalent non-dry-run path would use username/password registry login and no explicit password override is provided, **When** setup resolves secrets, **Then** the registry password may be retrieved from the configured secret-store parameter (or from the provided secret override), even if dry-run skips the actual login step.
3. **Given** an explicit input or secret override for a value, **When** setup resolves secrets, **Then** the corresponding secret-store parameter is not retrieved.
4. **Given** any other setup secret-store parameter (encode secret, VCS token, registry URL, registry username) that the equivalent non-dry-run path does not need, **When** setup resolves secrets, **Then** that parameter is not retrieved (same rule as registry password).
5. **Given** a needed secret-store read fails (permission denied, missing parameter, or equivalent), **When** setup resolves that value, **Then** the value is treated as empty, the failure is logged without revealing secret contents, and setup continues (the job does not fail solely because of that soft read).

---

### User Story 3 - Operators understand why probes and secret fetches behave this way (Priority: P2)

As a repository maintainer, I need the test workflow and package docs to state which auth mode probes use and that unused secret-store parameters are skipped, so the next failure is diagnosable without re-discovering the Cognito vs OIDC mismatch.

**Why this priority**: Documentation prevents the same class of false failures from returning unnoticed after future edits.

**Independent Test**: Read the test workflow comments / package README sections covering probes and SSM (or secret-store) inputs; confirm they describe Cognito-aligned probe auth when applicable and the “fetch only if used” rule for registry password and peers.

**Acceptance Scenarios**:

1. **Given** the updated docs, **When** a maintainer reads the AWS probe section, **Then** they can tell which credential mode probes use and under what conditions probes skip.
2. **Given** the updated docs, **When** a maintainer reads secret-store input descriptions, **Then** they can tell that default parameters are fetched only when the corresponding value is required for the run, that the registry password default path remains documented, and that a needed read failure soft-fails to empty with a logged error.

### Edge Cases

- Cognito is the resolved mode but ROLE_ARN or Cognito identity pool configuration is missing: probes skip without failing the suite; they must not invent credentials.
- Cognito-mode gate passed but Cognito authentication fails: probe job fails (hard fail); no soft-skip and no role-OIDC fallback in this change.
- ROLE_ARN present without Cognito pool: credential mode resolves to role-based; probes use role-based auth and must not require Cognito.
- Deny probe target still missing or forbidden: both AccessDenied and ParameterNotFound (or equivalent) remain acceptable expected outcomes; unexpected success remains a failure.
- Dry-run still authenticates when AWS config is present but must not push images or commit/push git; secret-store need is assessed as for the equivalent non-dry-run path (dry-run may fetch secrets that login/push would use even when those steps are skipped), while still skipping parameters that path would never use; existing secret-handling controls (masking, no plaintext logs, fork PR refuse) MUST remain.
- Empty default for an optional secret-store input: empty means “do not fetch,” not “fetch an empty name.”
- Needed secret-store read fails: value becomes empty; error is logged without secret contents; setup continues. A later step that truly requires the value may still fail for its own reasons; soft-read alone must not fail setup.
- Soft-read logging must never print parameter values or other secret material—only that the named parameter could not be read and a non-sensitive reason class (denied, missing, other).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Trusted-event AWS allow and deny probe jobs MUST authenticate using the same credential mode the reusable workflow would resolve for this repository’s available configuration (Cognito when Cognito is the resolved mode; role-based when that is the resolved mode).
- **FR-002**: When Cognito is the resolved credential mode, probe jobs MUST NOT depend solely on GitHub OIDC assume-role against ROLE_ARN in a way that fails while the Cognito path would succeed with the same ROLE_ARN and pool configuration.
- **FR-010**: After a Cognito-mode probe gate has passed, Cognito authentication failure MUST fail the probe job (and the suite check). Soft-skip after a passed gate is not allowed; role-based OIDC fallback after Cognito failure is out of scope for this fix.
- **FR-003**: Allow probe MUST perform a non-mutating success check after authentication (for example caller identity); deny probe MUST attempt the documented forbidden secret parameter and pass only when denial/not-found is observed, failing if access is unexpectedly granted.
- **FR-004**: Fork pull requests MUST never receive AWS credentials for probe jobs; probes MUST skip without failing the suite when required configuration is absent on a trusted event. For Cognito mode, required configuration is ROLE_ARN **and** Cognito identity pool configuration (from input, secret, or variable, same sources as the reusable workflow). For role mode, required configuration is ROLE_ARN.
- **FR-005**: Setup MUST apply a uniform “fetch only if used” rule to **every** setup secret-store parameter it may read (encode secret, VCS token, registry URL, registry username, registry password, and any peers added later under the same pattern): retrieve a parameter only when the equivalent non-dry-run path for this run would use that value; unused defaults MUST NOT be retrieved. Dry-run does not narrow that need set merely because login/push steps are skipped.
- **FR-006**: Specifically, the default registry password secret-store parameter remains documented as `/cloud/registry/PASSWORD` (default path is not cleared); it MUST NOT be retrieved when the equivalent non-dry-run path would not use username/password registry login; the same need-gated rule applies to the other setup secrets in FR-005, not only password.
- **FR-009**: Dry-run secret retrieval MUST preserve existing secret-handling controls (values masked in logs, no plaintext secret emission, no AWS credentials on fork pull requests); choosing dry-run MUST NOT weaken those controls relative to a normal run.
- **FR-007**: Explicit input or secret overrides for a value MUST take precedence and MUST suppress the corresponding secret-store fetch for that value.
- **FR-008**: Documentation for the test workflow and package inputs MUST describe probe credential mode selection, the “fetch only if used” secret-store rule for all setup secrets, retention of the registry password default path, and soft-fail (empty + logged error) on needed read failure.
- **FR-011**: When a need-gated secret-store read is attempted and fails, setup MUST set that value to empty, MUST log a clear non-sensitive error (parameter name / reason class only — never the secret value), and MUST continue without failing the job solely due to that read failure.

### Key Entities

- **Trusted AWS probe**: Non-mutating CI check (allow or deny) that runs only on trusted events with required configuration present.
- **Credential mode**: Resolved auth path for AWS access (Cognito-aligned vs role-based), shared conceptually between the reusable workflow and probes.
- **Secret-store parameter**: Named secret value (for example registry password, encode secret, VCS token) that may be read when needed; defaults exist but do not imply unconditional fetch.
- **Registry login path**: Either role-based registry login or username/password login; only the latter needs registry password.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On a trusted event with Cognito-capable configuration present and Cognito auth healthy, allow and deny probe jobs reach their probe steps successfully (authentication no longer fails with an OIDC assume-role denial while the dry-run Cognito path succeeds on the same run). When the gate passed but Cognito auth fails, the probe job fails rather than skipping.
- **SC-002**: Deny probe continues to fail closed: unexpected permission to read the forbidden parameter fails the job; expected denial/not-found passes.
- **SC-003**: In runs that do not use username/password registry login, zero retrieval attempts are made for the unused registry password secret-store parameter; likewise, any other setup secret that the run will not consume produces zero retrieval attempts.
- **SC-004**: Fork pull requests and trusted events without required AWS configuration (Cognito mode: ROLE_ARN + pool; role mode: ROLE_ARN) still skip probes without failing the overall suite.
- **SC-005**: A maintainer can determine from docs alone which auth mode probes use and when secret-store defaults are fetched, without reading workflow source.
- **SC-006**: When a needed secret-store read fails, operators see a logged non-sensitive error, the resolved value is empty, and setup does not fail solely because of that read.

## Assumptions

- The failing job in run `46963604635` (AWS deny probe) failed at credential assumption via GitHub OIDC (`sts:AssumeRoleWithWebIdentity`), while the same run’s dry-run successfully authenticated via Cognito—this is treated as the primary root cause for the probe failure.
- This repository’s normal auto-resolved credential mode when both ROLE_ARN and Cognito pool configuration are present is Cognito; probes should follow that same resolution. Probe gating in Cognito mode requires both; absence of either skips probes rather than attempting a doomed OIDC-only path.
- Registry password is required only when the equivalent non-dry-run path would use username/password registry login; role-based registry login does not need it. Dry-run uses that same need assessment even when it skips login.
- Other secret-store defaults (encode secret, VCS token, registry URL/username) are under the same need-gated rule as registry password: fetchable only when their consuming paths need them; registry password remains the concrete reported failure case. Documented default paths (including `/cloud/registry/PASSWORD`) stay; need-gating prevents unused fetches.
- Soft-fail on needed read failure (empty + log + continue) applies after the need-gate decides a fetch should happen; it does not replace the need-gate and must not leak secret values in logs.
- “No security problems” for dry-run parity means retaining current masking / fork-PR refuse / no plaintext logging — not introducing a weaker secret posture than a normal run.
- Exact forbidden deny-probe parameter path remains the already documented test-workflow target unless implementation discovers it must change for Cognito-scoped permissions (behavior contract unchanged: expect denial).
- Out of scope: renaming the reusable workflow file; changing production IAM trust policies outside what the probe auth path already needs; inventing new secret names beyond existing defaults/overrides.
