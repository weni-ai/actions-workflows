# Research: Skip Hub Logout When Registry Is Docker Hub

## Decision 1: Conditional Hub clear (skip when target is Docker Hub)

**Decision**: Keep the "Clear Docker Hub credentials" step before each Buildx setup, but run it only when the resolved push registry is not Docker Hub.

**Rationale**: Job `154625224929` (weni-engine run 50119441531) shows:
1. `image_registry_url: docker.io`
2. Username/password Hub login succeeded
3. `docker logout` removed `https://index.docker.io/v1/` credentials
4. Build/push failed with `insufficient_scope: authorization failed`

When Hub is the push target, the same login is required after Buildx. When the target is ECR (or other non-Hub), Hub logout remains the correct Buildx Hub-auth mitigation from 004.

**Alternatives considered**:
- Re-login to Hub after Buildx: more steps, duplicates credentials, easy to miss merge/lambda sites.
- Always remove Hub clear: regresses 004 Buildx failures on ECR paths.
- Move registry login after Buildx: larger reorder; merge already differs in lambda; riskier than a gate.

## Decision 2: Docker Hub host matching set

**Decision**: Treat these resolved registry values as Docker Hub for skip purposes: `docker.io`, `index.docker.io`, `registry-1.docker.io`. Empty / other hostnames still clear Hub credentials.

**Rationale**: Consumer failure uses literal `docker.io`. Common Hub aliases map to the same credential store entry as `docker logout` (index.docker.io). Empty registry on ECR-oriented paths should still clear stale Hub creds.

**Alternatives considered**:
- Match only `docker.io`: simpler but misses alias consumers.
- Treat empty as Hub: would skip clear when URL unset even for non-Hub jobs that still need stale-Hub cleanup.

## Decision 3: Registry expression source per workflow

**Decision**:
- `reusable-workflow.yaml`: condition on `steps.decode.outputs.REGISTRY_URL` (already available at Hub-clear sites in build_and_push and merge).
- `build-lambda.yaml`: condition on `secrets.REGISTRY_ECR` (workflow registry secret used for login/image).

**Rationale**: Matches where each workflow already reads the registry for login; no new outputs.

## Decision 4: Regression risk for ECR / Buildx

**Decision**: No expected regression for ECR consumers; Hub clear continues to run when registry is not in the Hub host set. Hub consumers keep credentials through Buildx; valid Hub push credentials are assumed adequate for BuildKit Hub pulls.

**Rationale**: 004 failure mode was stale/invalid Hub credentials while pushing elsewhere. Keeping a valid Hub login when pushing to Hub avoids both push denial and Hub BuildKit auth failures for that path.
