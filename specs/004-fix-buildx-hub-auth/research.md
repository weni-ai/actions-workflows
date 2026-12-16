# Research: Fix Buildx Docker Hub Auth Failure

## Decision 1: Clear Docker Hub credentials before Buildx

**Decision**: Add a step `docker logout` (non-fatal if already logged out) immediately before each `docker/setup-buildx-action@v3`.

**Rationale**: Job annotations for [search-concierge run 49894763047](https://github.com/vtex/search-concierge/actions/runs/49894763047) show Buildx failing while resolving `moby/buildkit:buildx-stable-1` on Docker Hub with `authentication required - incorrect username or password` and `toomanyrequests: too many failed login attempts`. Community workaround for `docker/setup-buildx-action` issues #509 / #360 is `docker logout` so the BuildKit pull is anonymous. AWS Cognito and ECR login steps in the failing run succeeded; the failure is Hub-side auth for the builder image, not registry push auth.

**Alternatives considered**:
- Pin BuildKit via `driver-opts: image=public.ecr.aws/vend/moby/buildkit:...` — works for some teams but depends on a third-party `vend` gallery; deferred per clarify session.
- Reorder registry login after Buildx — reduces interaction risk but larger behavioral reorder; clarify chose keep login order + logout before Buildx.
- Wait/re-run only — may work during transient Hub outages but does not harden shared workflows for consumers on `@main`.

## Decision 2: Scope both reusable image workflows

**Decision**: Apply the same pre-step in `reusable-workflow.yaml` and `build-lambda.yaml` at every Buildx setup site.

**Rationale**: Same action, same failure mode; proportional and contained (YAML only).

## Decision 3: Verification via hermetic markers

**Decision**: Extend hermetic workflow tests to assert a Hub-clear step exists before each Buildx setup marker.

**Rationale**: Matches existing contract-test style in this repo; full Hub pull cannot be hermetically simulated without network.
