# Tasks: Fix Docker Hub 429 on Alpine / secret-output CI

**Input**: `/specs/005-fix-alpine-ecr-hub429/`

## Phase 1: Setup

- [x] T001 Verify `secret-output/Dockerfile` already uses ECR Public Alpine

## Phase 2: US1 — local secret-output test

- [x] T002 [US1] Change all `secret-output@main` to `./secret-output` in `.github/workflows/test-secret-output.yaml`
- [x] T003 [US1] Add hermetic assert: test-secret-output uses `./secret-output` and not `@main`

## Phase 3: US2 — fixture Alpine

- [x] T004 [US2] Change `build-and-update/test/Dockerfile` to ECR Public Alpine
- [x] T005 [US2] Hermetic assert: no `FROM alpine:` in repo Dockerfiles

## Phase 4: Polish

- [x] T006 Mark all tasks complete after verification
