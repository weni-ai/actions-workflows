# Feature Specification: Skip Hub Logout When Registry Is Docker Hub

**Feature Branch**: `006-fix-dockerio-logout-skip`

**Created**: 2026-12-17

**Status**: Draft

**Input**: User description: "On the action .github/workflows/reusable-workflow.yaml, there is a logout step to clear the credentials. This cause this error on the action: https://github.com/weni-ai/weni-engine/actions/runs/50119441531/job/154625224929 — As i understand, make a conditional step to not logout when the registry is docker.io. Verify if this will work to fix the action error and if not more will break."

## Clarifications

### Session 2026-12-17

- Q: Root cause of weni-engine failure? → A: Confirmed from job `154625224929`: `image_registry_url: docker.io`; username/password login succeeded; "Clear Docker Hub credentials" ran `docker logout` and removed Hub credentials; "Build and Push Image" failed with `push access denied` / `insufficient_scope: authorization failed`.
- Q: Is conditional skip of Hub logout when target registry is Docker Hub sufficient? → A: Yes for this failure mode. When the push target is Docker Hub, the same login is required for push (and is also valid for BuildKit Hub pulls), so clearing Hub credentials must not run. When the target is a non-Hub registry (e.g. ECR), Hub logout remains required to avoid Buildx Hub auth flakes from unrelated Hub credentials.
- Q: Scope of workflows? → A: All Buildx Hub-clear call sites that share this pattern: `reusable-workflow.yaml` and `build-lambda.yaml` (same unconditional logout before Buildx).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Docker Hub push keeps credentials through Buildx (Priority: P1)

A consuming repository (for example weni-engine) calls the reusable workflow with `image_registry_url` set to Docker Hub (`docker.io`) and valid Hub username/password. After registry login, the job must set up Buildx and push the image without clearing the Hub login that was just established.

**Why this priority**: This is the blocking production failure; Hub-targeted publishes currently lose auth between login and push.

**Independent Test**: Re-run or simulate a consumer build with registry `docker.io`; Hub-clear step is skipped; Build and Push succeeds past authorization for push.

**Acceptance Scenarios**:

1. **Given** a non-PR build with resolved registry URL equal to Docker Hub (`docker.io` or equivalent Hub host aliases in scope), **When** the job reaches the step that would clear Hub credentials before Buildx, **Then** that clear step is skipped and existing Hub login remains available for push.
2. **Given** Hub login succeeded earlier in the same job, **When** Build and Push runs for a Docker Hub image repository, **Then** the push is not rejected solely because Hub credentials were cleared on the runner.

---

### User Story 2 - Non-Hub registries still clear Hub credentials before Buildx (Priority: P1)

Consumers that push to a non-Docker-Hub registry (typically AWS ECR) must keep the existing Hub credential-clearing behavior so Buildx can pull the BuildKit image anonymously and avoid Hub "incorrect username or password" / failed-login rate-limit failures.

**Why this priority**: Equal priority to not regress the prior Hub-auth Buildx fix for the majority ECR path.

**Independent Test**: Inspect or run an ECR-targeted build path; Hub-clear still runs immediately before each Buildx setup; ECR login remains intact for push.

**Acceptance Scenarios**:

1. **Given** a build whose resolved registry URL is not Docker Hub (for example an ECR hostname), **When** the job reaches Buildx setup, **Then** Hub credentials are still cleared beforehand and Buildx setup remains protected from stale Hub logins.
2. **Given** ECR (or other non-Hub) registry login already performed, **When** Hub logout runs, **Then** push authentication to that non-Hub registry remains available.

---

### User Story 3 - Lambda build workflow shares the same conditional behavior (Priority: P2)

The lambda build reusable workflow uses the same unconditional Hub logout before Buildx and must apply the same Docker Hub skip so Hub-targeted lambda image publishes do not lose credentials, while non-Hub paths keep clearing Hub credentials.

**Why this priority**: Same failure mode exists in the sibling workflow; fixing only `reusable-workflow.yaml` leaves asymmetry.

**Independent Test**: Confirm each Hub-clear site in the lambda workflow is gated the same way as the main reusable workflow.

**Acceptance Scenarios**:

1. **Given** Buildx setup sites in the lambda build workflow, **When** the fix is applied, **Then** Hub credential clearing is skipped only when the target registry is Docker Hub and still runs for non-Hub registries.

---

### Edge Cases

- What if the registry URL is a Docker Hub alias (`index.docker.io`, `registry-1.docker.io`, empty/default Hub host)? Treat those as Docker Hub for skip purposes when they are in the recognized Hub host set used by this change.
- What if the runner has no Hub login and registry is non-Hub? Clearing remains non-fatal / skipped-safe as today.
- What if Buildx still cannot anonymously pull BuildKit when Hub is the push target and credentials are intentionally kept? Valid Hub push credentials are assumed sufficient for Hub pulls of BuildKit; a hard Hub outage remains out of scope.
- Merge job Hub-clear sites must use the same registry-based condition as build jobs so multi-arch merge to Docker Hub does not clear Hub auth either.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Before every Docker Buildx setup in `reusable-workflow.yaml` (`build_and_push` and `merge`), Hub credential clearing MUST run only when the resolved target registry is not Docker Hub.
- **FR-002**: Before every Docker Buildx setup in `build-lambda.yaml`, Hub credential clearing MUST use the same Docker Hub skip condition as the main reusable workflow.
- **FR-003**: When the resolved target registry is Docker Hub (`docker.io` and recognized Hub host aliases covered by this change), Hub credential clearing MUST be skipped so a prior Hub login remains available for image push and registry cache.
- **FR-004**: When the resolved target registry is not Docker Hub, Hub credential clearing MUST continue to run immediately before Buildx setup (preserving the prior Buildx Hub-auth mitigation).
- **FR-005**: Clearing or skipping Hub credentials MUST NOT remove or replace non-Hub registry login behavior (ECR role login or username/password login for other registries).
- **FR-006**: Existing build matrix platforms, QEMU conditional setup, push/digest/merge, and dry-run behavior MUST remain unchanged aside from the Hub-clear condition.
- **FR-007**: Repository workflow tests that assert Hub-clear adjacency to Buildx MUST be updated so they still validate presence of the clear step and that it is conditionally gated for Docker Hub rather than always unconditional.

### Key Entities

- **Hub credential clear step**: The runner step that removes Docker Hub login so BuildKit can pull anonymously when the push target is not Hub.
- **Resolved target registry**: The registry URL used for image login/push for the job (from workflow inputs/secrets/SSM decode path).
- **Docker Hub host set**: Registry values treated as Docker Hub for skip purposes (at minimum `docker.io`; include common Hub aliases if recognized in implementation).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Re-running (or equivalently reproducing) the previously failing Docker Hub consumer job no longer fails Build and Push solely due to Hub credentials being cleared after Hub login.
- **SC-002**: 100% of Hub-clear call sites before Buildx in `reusable-workflow.yaml` and `build-lambda.yaml` skip clearing when the target registry is Docker Hub and still clear when it is not.
- **SC-003**: An ECR-targeted (or other non-Hub) consumer path retains Hub credential clearing before Buildx and retains ability to push to the configured non-Hub registry.
- **SC-004**: In-repo workflow hermetic checks that guard Buildx Hub-clear behavior pass with the conditional semantics (not requiring unconditional always-run logout).

## Assumptions

- Root cause matches weni-engine run `50119441531` / job `154625224929`: Hub logout after Hub login caused push `insufficient_scope` / access denied; not an AWS role or Cognito failure (those steps succeeded).
- Conditional skip when registry is Docker Hub fixes this without breaking the ECR/Buildx Hub-auth mitigation, because that mitigation only needs Hub logout when Hub is not the authenticated push target.
- Scope is limited to reusable workflows in this repository that already have the Hub-clear step; consumer repos that pin `@main` pick up the fix automatically; pinned SHAs/tags need a bump.
- Recognized Docker Hub identifiers for the skip condition include at least the literal `docker.io` used by consumers today; additional Hub aliases may be included when they are known equivalents without expanding scope to unrelated registries.
