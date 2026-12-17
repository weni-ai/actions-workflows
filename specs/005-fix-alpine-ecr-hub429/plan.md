# Implementation Plan: Fix Docker Hub 429 on Alpine / secret-output CI

**Branch**: `005-fix-alpine-ecr-hub429` | **Date**: 2026-12-16 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/005-fix-alpine-ecr-hub429/spec.md`

## Summary

Stop Docker Hub Alpine 429s in this repo’s CI by (1) making `test-secret-output.yaml` use the local `./secret-output` action so branch Dockerfiles are built, and (2) pointing `build-and-update/test/Dockerfile` at ECR Public Alpine. `secret-output/Dockerfile` already uses ECR Public Alpine on main (#18).

## Technical Context

**Language/Version**: GitHub Actions YAML; Dockerfiles

**Primary Dependencies**: Existing `public.ecr.aws/docker/library/alpine` gallery; no new Actions

**Storage**: N/A

**Testing**: Hermetic greps in `test-reusable-workflow.yaml` / assert in secret-output test or shared hermetic job; CI green for test-secret-output and hermetic-contract

**Target Platform**: GitHub-hosted ubuntu runners

**Project Type**: Reusable Actions library

**Constraints**: Do not change consumer pins of `secret-output@main` inside `reusable-workflow.yaml`; only in-repo tests use local path

**Scale/Scope**: Two files primarily (`test-secret-output.yaml`, `build-and-update/test/Dockerfile`) plus hermetic assert + Spec Kit docs

## Constitution Check

| Principle | Status | Notes |
|-----------|--------|-------|
| V. Proportional Design | PASS | Local path + FROM line only |
| VI. Contained Changes | PASS | No BuildKit scope creep |
| VII. Verification Integrity | PASS | Hermetic greps |
| XVII. Reuse / pins | PASS | Tests use checkout; consumers keep @main |

**Post-design re-check**: PASS

## Project Structure

```text
.github/workflows/test-secret-output.yaml   # ./secret-output instead of @main
build-and-update/test/Dockerfile            # ECR Public Alpine
.github/workflows/test-reusable-workflow.yaml  # hermetic: no FROM alpine:
secret-output/Dockerfile                    # already ECR — verify only
```

## Complexity Tracking

> None
