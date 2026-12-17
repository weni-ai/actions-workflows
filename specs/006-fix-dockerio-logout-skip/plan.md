# Implementation Plan: Skip Hub Logout When Registry Is Docker Hub

**Branch**: `006-fix-dockerio-logout-skip` | **Date**: 2026-12-17 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/006-fix-dockerio-logout-skip/spec.md`

## Summary

Unconditional `docker logout` before Buildx (added in 004) clears Docker Hub credentials that are still required when the push target is Docker Hub. Gate the Hub-clear step so it runs only when the resolved target registry is not Docker Hub (`docker.io` and common Hub aliases), preserving ECR/Buildx Hub-auth mitigation without breaking Hub pushes (weni-engine run 50119441531).

## Technical Context

**Language/Version**: GitHub Actions workflow YAML; bash one-liner steps

**Primary Dependencies**: Existing `docker/setup-buildx-action@v3`; Docker CLI `docker logout`; step `if:` expressions on resolved registry URL

**Storage**: N/A (ephemeral runner Docker config)

**Testing**: Update hermetic contract greps in `.github/workflows/test-reusable-workflow.yaml` to assert Hub-clear remains adjacent to Buildx and includes a Docker Hub skip condition

**Target Platform**: GitHub-hosted `ubuntu-latest` and `ubuntu-24.04-arm`

**Project Type**: Reusable GitHub Actions library (`workflow_call`)

**Performance Goals**: Negligible; skipped step when Hub, otherwise same logout cost

**Constraints**: Do not reorder registry login relative to Buildx beyond the existing clear step; do not remove Hub clear for non-Hub registries; keep merge and lambda sites consistent

**Scale/Scope**: Four Hub-clear sites across `reusable-workflow.yaml` (2) and `build-lambda.yaml` (2), plus hermetic test assertions

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Version Control and Review | PASS | Ships via PR |
| II. Security and Secrets | PASS | Keeps Hub login only when Hub is the push target; still clears Hub for non-Hub |
| III. Observability | PASS | Failures remain hard failures |
| IV. Code Clarity and Language | PASS | Comment + condition explain why |
| V. Proportional Design | PASS | `if:` on existing step; no new action |
| VI. Contained Changes | PASS | Hub-clear gating only |
| VII. Verification Integrity | PASS | Hermetic greps for condition + adjacency |
| VIII. Versioned Contracts | PASS | Behavioral fix; no input contract change |
| IX–X. Spec Traceability | PASS | Engineering origin from CI failure |
| XVIII. Small Reversible Changes | PASS | Easy revert of `if:` lines |

**Post-design re-check**: PASS — no Complexity Tracking rows.

## Project Structure

### Documentation (this feature)

```text
specs/006-fix-dockerio-logout-skip/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── hub-clear-conditional.md
└── tasks.md
```

### Source Code (repository root)

```text
.github/workflows/
├── reusable-workflow.yaml          # Gate Hub clear on non-Hub REGISTRY_URL
├── build-lambda.yaml               # Gate Hub clear on non-Hub REGISTRY_ECR
└── test-reusable-workflow.yaml     # Hermetic asserts for conditional clear
```

**Structure Decision**: Add an `if:` condition to each existing "Clear Docker Hub credentials" step; no new composite action.

## Complexity Tracking

> No constitution violations requiring justification.
