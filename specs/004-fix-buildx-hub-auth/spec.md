# Feature Specification: Fix Buildx Docker Hub Auth Failure

**Feature Branch**: `004-fix-buildx-hub-auth`

**Created**: 2026-12-16

**Status**: Draft

**Input**: User description: "This action has a erro: https://github.com/vtex/search-concierge/actions/runs/49894763047/job/153785166125 — how i can fix it?"

## Clarifications

### Session 2026-12-16

- Q: Should the fix only clear Docker Hub credentials, or also relocate the BuildKit image to a non-Hub mirror? → A: Clear Hub credentials only for this change; mirror relocation is deferred unless Hub anonymous pulls remain unreliable.
- Q: Should registry login be reordered after Buildx setup? → A: Keep current login-before-Buildx order; insert Hub credential clearing immediately before each Buildx setup so ECR/registry login for push stays unchanged.
- Q: Which workflows are in scope? → A: Both `reusable-workflow.yaml` and `build-lambda.yaml` Buildx setup sites.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Consumer image build completes past Buildx setup (Priority: P1)

A consuming repository (for example search-concierge) triggers the reusable build/push workflow on a tag push. After AWS authentication and checkout succeed, the job must set up Docker Buildx and continue to build and push the image without failing on Docker Hub authentication when pulling the BuildKit builder image.

**Why this priority**: This is the blocking failure observed in production CI; without it, tagged releases cannot publish images or deploy.

**Independent Test**: Trigger or re-run a consumer build that previously failed at "Set up Docker Buildx"; the step succeeds and the job proceeds to build/push.

**Acceptance Scenarios**:

1. **Given** a tag push that calls the reusable workflow with Cognito/role registry login, **When** the build job reaches Docker Buildx setup, **Then** Buildx boots successfully without Docker Hub "incorrect username or password" or "too many failed login attempts" errors.
2. **Given** both amd64 and arm64 matrix runners, **When** each sets up Buildx, **Then** both platforms succeed at that step under the same credential-clearing behavior.

---

### User Story 2 - Merge job Buildx setup is equally resilient (Priority: P2)

The merge job that creates multi-arch manifests also sets up Docker Buildx. It must not fail for the same Docker Hub credential/auth issue when booting the builder.

**Why this priority**: Merge is required after successful multi-arch builds; leaving it unprotected reintroduces the same outage one stage later.

**Independent Test**: Run or inspect the merge job path after the build fix; Buildx setup succeeds with the same pre-step behavior.

**Acceptance Scenarios**:

1. **Given** digests uploaded from successful platform builds, **When** the merge job sets up Docker Buildx, **Then** the step succeeds without Docker Hub auth failures attributable to stale Hub credentials on the runner.

---

### User Story 3 - Lambda build workflow shares the same protection (Priority: P3)

The lambda build reusable workflow uses the same Buildx setup pattern and must receive the same hardening so Hub auth flakes do not only hit the main build/deploy workflow.

**Why this priority**: Same failure mode exists; fixing only one workflow leaves sibling automation exposed.

**Independent Test**: Confirm lambda Buildx setup steps include the same pre-clear behavior as the main reusable workflow.

**Acceptance Scenarios**:

1. **Given** the lambda build workflow's Buildx setup steps, **When** the fix is applied, **Then** each Buildx setup is preceded by clearing Docker Hub credentials on the runner.

---

### Edge Cases

- What happens when the runner has no Docker Hub login? Clearing credentials must be a no-op success (or non-fatal) so Buildx still proceeds.
- How does the system handle a true Docker Hub outage where even anonymous pulls fail? The fix reduces credential-related failures; a hard Hub outage may still require re-run or a later mirror-based enhancement.
- Registry login for ECR (or username/password registries) must still occur before image push; clearing Hub credentials must not remove the need or ability to authenticate to the target registry for push.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Before every Docker Buildx setup in the reusable build/push workflow (`build_and_push` and `merge` jobs), the runner MUST clear Docker Hub credentials so BuildKit image pulls do not use stale or invalid Hub logins.
- **FR-002**: Before every Docker Buildx setup in the lambda build workflow, the runner MUST apply the same Docker Hub credential-clearing behavior.
- **FR-003**: Clearing Hub credentials MUST NOT prevent subsequent login to the configured image registry (ECR role login or username/password login) used for build cache and image push.
- **FR-004**: Existing build matrix platforms (amd64 and arm64), QEMU conditional setup, and push/digest/merge behavior MUST remain unchanged aside from Buildx bootstrap resilience.
- **FR-005**: Failures after credential clear (if Buildx still cannot boot) MUST remain visible as failed steps; they MUST NOT be silently ignored.

### Key Entities

- **Buildx bootstrap**: The step that creates/boots a Buildx builder and pulls the BuildKit image (historically from Docker Hub as `moby/buildkit:buildx-stable-1`).
- **Docker Hub credentials**: Runner-local Docker config entries for `docker.io` / index.docker.io that can cause authenticated pulls to fail with incorrect password or failed-login rate limits.
- **Target registry login**: Authentication to the consumer's image registry (typically AWS ECR) required for push and registry cache.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Re-running the previously failing consumer job (or an equivalent tag build) gets past "Set up Docker Buildx" on both matrix platforms without Hub auth errors of the form "incorrect username or password" or "too many failed login attempts".
- **SC-002**: 100% of Buildx setup call sites in this repository's reusable image-build workflows include Hub credential clearing immediately beforehand.
- **SC-003**: A successful end-to-end consumer run that reaches Buildx also retains the ability to push images to the configured registry (login still works after Hub logout).
- **SC-004**: No new silent failure modes are introduced: Buildx setup still fails the job if the builder cannot boot for other reasons.

## Assumptions

- Root cause matches job annotations from run `49894763047`: Buildx fails while pulling `moby/buildkit:buildx-stable-1` from Docker Hub due to auth/rate-limit on failed logins, not due to AWS Cognito or ECR role assumption (those steps succeeded).
- Clearing Docker Hub credentials (anonymous Hub pull for BuildKit) is sufficient for GitHub-hosted runners under normal Hub availability; a full Hub outage may still require re-run or a future mirror pin.
- Scope is limited to reusable workflows in this repository (`reusable-workflow.yaml` and `build-lambda.yaml`); consumer repos that pin `@main` pick up the fix automatically; pinned SHAs/tags need a bump.
- Aligns with recent mitigation pattern of reducing Docker Hub dependency pressure (for example Alpine via ECR Public in `secret-output`), but this change focuses on Buildx bootstrap credential hygiene rather than relocating every base image.
