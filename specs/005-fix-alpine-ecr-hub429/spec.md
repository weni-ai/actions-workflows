# Feature Specification: Fix Docker Hub 429 on Alpine / secret-output CI

**Feature Branch**: `005-fix-alpine-ecr-hub429`

**Created**: 2026-12-16

**Status**: Draft

**Input**: User description: "On the repo, i get the error of `429 Too Many Requests`. https://github.com/weni-ai/actions-workflows/actions/runs/49899983674/job/153783936903 — Fix it, maybe change the docker.io/library/alpine:3.22 to a ECR public image"

## Clarifications

### Session 2026-12-16

- Q: Is secret-output Dockerfile still on Docker Hub Alpine? → A: No — main already uses `public.ecr.aws/docker/library/alpine:3.22` (#18). Linked failure ran while CI still built `secret-output@main` (Hub) or before that merge.
- Q: Primary remaining fix? → A: Point in-repo secret-output tests at the local action so PR Dockerfiles are built; move remaining fixture Alpine (`build-and-update/test`) off Docker Hub to ECR Public.
- Q: Scope BuildKit ECR mirror? → A: Out of scope for this change (handled separately via Hub logout / future mirror work).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - secret-output CI builds the checkout image (Priority: P1)

Engineers changing `secret-output/Dockerfile` on a PR need CI to build that Dockerfile, not a floating `@main` ref, so Hub→ECR (or other base) changes are validated before merge and do not keep pulling a Hub base from main.

**Why this priority**: The linked 429 happened while building secret-output; the Alpine ECR PR still failed CI because the workflow pinned `@main`.

**Independent Test**: On a branch that only changes the secret-output Dockerfile base, the test workflow builds the local image successfully without requiring the change to already be on main.

**Acceptance Scenarios**:

1. **Given** `.github/workflows/test-secret-output.yaml`, **When** it invokes the secret-output action, **Then** it uses the repository checkout path (local action), not `weni-ai/actions-workflows/secret-output@main`.
2. **Given** main already has ECR Alpine for secret-output, **When** secret-output CI runs on main, **Then** the action image build does not pull Alpine from Docker Hub.

---

### User Story 2 - Dry-run fixture image avoids Docker Hub Alpine (Priority: P2)

The build-and-update dry-run fixture Dockerfile must not pull Alpine from Docker Hub, so reusable-workflow dry-run CI is not exposed to Hub 429/rate limits on that base.

**Why this priority**: Remaining in-repo `FROM alpine:…` still resolves to Docker Hub.

**Independent Test**: Fixture Dockerfile references ECR Public Alpine; hermetic or grep checks catch Hub Alpine in that file.

**Acceptance Scenarios**:

1. **Given** `build-and-update/test/Dockerfile`, **When** an image is built from it, **Then** the base image is pulled from ECR Public (`public.ecr.aws/docker/library/alpine`), not Docker Hub.

---

### Edge Cases

- What if ECR Public is also rate-limited? Pulls may still fail; this change removes Docker Hub as the Alpine source for these paths only.
- Reusable workflow production calls that pin `secret-output@main` remain on `@main` by design for consumers; this change targets in-repo test workflows that must exercise the checkout.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: In-repo workflow(s) that test the secret-output Docker action MUST reference the local action path from the checkout so the Dockerfile under test is the one on the branch.
- **FR-002**: `secret-output/Dockerfile` MUST continue to use ECR Public Alpine (already on main); this change MUST NOT revert it to Docker Hub.
- **FR-003**: `build-and-update/test/Dockerfile` MUST use ECR Public Alpine instead of unqualified `alpine:…` (Docker Hub).
- **FR-004**: Hermetic or equivalent checks SHOULD fail if the fixture Dockerfile regresses to Docker Hub Alpine.

### Key Entities

- **secret-output action image**: Docker-based composite built from `secret-output/Dockerfile`.
- **ECR Public Alpine**: `public.ecr.aws/docker/library/alpine:<tag>` mirror of Docker Hub library Alpine.
- **Dry-run fixture image**: Minimal image used by reusable-workflow dry-run tests.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: secret-output test workflow no longer references `secret-output@main` for action builds under test.
- **SC-002**: Zero unqualified `FROM alpine:` bases remain in repository Dockerfiles used by CI.
- **SC-003**: A push that only changes secret-output base image is validated by CI building that local Dockerfile (not pre-merge main).

## Assumptions

- Linked run `49899983674` failed building secret-output under Docker Hub pressure; `#18` already moved secret-output to ECR Public on main and later runs succeeded.
- User intent is durable avoidance of Hub Alpine 429s for this repo’s CI paths, including fixing the test pin that masked the Alpine PR.
- BuildKit image source remains out of scope here.
