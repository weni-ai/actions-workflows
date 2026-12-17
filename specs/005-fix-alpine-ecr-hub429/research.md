# Research: Fix Docker Hub 429 on Alpine / secret-output CI

## Decision 1: Local action path in test-secret-output

**Decision**: Replace `weni-ai/actions-workflows/secret-output@main` with `./secret-output` in `.github/workflows/test-secret-output.yaml`.

**Rationale**: Job step name `Build …/secret-output@main` shows CI built main’s image. PR commit `4fa9ece` already had ECR Alpine but run `49900003575` still failed — `@main` had not merged yet. Local path builds the checkout Dockerfile. After #18 merge, main secret-output CI succeeds.

**Alternatives**: Keep `@main` only — rejects validating Dockerfile changes on PRs.

## Decision 2: ECR Public for fixture Alpine

**Decision**: `FROM public.ecr.aws/docker/library/alpine:3.20` (keep 3.20 tag unless bump requested) in `build-and-update/test/Dockerfile`.

**Rationale**: Same mirror pattern as #18; unqualified `alpine:` hits Docker Hub and 429 risk.

## Decision 3: Leave reusable-workflow @main pins

**Decision**: Do not change `secret-output@main` inside `reusable-workflow.yaml`.

**Rationale**: Consumer-facing reusable workflow correctly pins the published action; in-repo unit test of the action is what must use checkout.
