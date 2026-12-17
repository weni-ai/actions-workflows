# Contract: Alpine via ECR Public in CI Dockerfiles

## Invariants

1. `secret-output/Dockerfile` MUST `FROM public.ecr.aws/docker/library/alpine:…`
2. `build-and-update/test/Dockerfile` MUST `FROM public.ecr.aws/docker/library/alpine:…`
3. `.github/workflows/test-secret-output.yaml` MUST use `uses: ./secret-output` (not `@main`) for action invocations under test
4. Repository CI Dockerfiles MUST NOT use unqualified `FROM alpine:`

## Hermetic markers

- grep absence of `FROM alpine:` under `**/Dockerfile*`
- grep presence of `uses: ./secret-output` in test-secret-output.yaml
- grep absence of `secret-output@main` in test-secret-output.yaml
