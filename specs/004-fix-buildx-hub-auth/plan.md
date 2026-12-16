# Implementation Plan: Fix Buildx Docker Hub Auth Failure

**Branch**: `004-fix-buildx-hub-auth` | **Date**: 2026-12-16 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/004-fix-buildx-hub-auth/spec.md`

## Summary

Consumer builds (for example search-concierge tag `0.2.1`) fail at "Set up Docker Buildx" while pulling `moby/buildkit:buildx-stable-1` from Docker Hub with `incorrect username or password` / `too many failed login attempts`. Insert a Hub credential-clearing step immediately before every `docker/setup-buildx-action` in the reusable image workflows so BuildKit boots via anonymous Hub pull, without changing registry login used for push.

## Technical Context

**Language/Version**: GitHub Actions workflow YAML; bash one-liner steps

**Primary Dependencies**: Existing `docker/setup-buildx-action@v3`; Docker CLI `docker logout` on the runner — no new third-party Actions

**Storage**: N/A (ephemeral runner Docker config)

**Testing**: Hermetic contract greps in `.github/workflows/test-reusable-workflow.yaml` (and lambda test workflow if present) asserting Hub-clear step markers immediately before each Buildx setup; consumer re-run validates end-to-end

**Target Platform**: GitHub-hosted `ubuntu-latest` and `ubuntu-24.04-arm`

**Project Type**: Reusable GitHub Actions library (`workflow_call`)

**Performance Goals**: Credential clear adds negligible latency (<1s) before Buildx bootstrap

**Constraints**: Keep registry login order unchanged; do not swallow Buildx failures; do not introduce third-party BuildKit mirrors in this change; stay within existing workflow files

**Scale/Scope**: Four Buildx setup sites across `reusable-workflow.yaml` (2) and `build-lambda.yaml` (2)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Version Control and Review | PASS | Ships via PR |
| II. Security and Secrets | PASS | Clears Hub creds only; ECR/registry login for push retained |
| III. Observability | PASS | Buildx failures remain hard failures |
| IV. Code Clarity and Language | PASS | English step name explaining why |
| V. Proportional Design | PASS | One shell step per Buildx site; no new abstraction |
| VI. Contained Changes | PASS | Buildx bootstrap only |
| VII. Verification Integrity | PASS | Hermetic greps for step ordering/markers |
| VIII. Versioned Contracts | PASS | Behavioral resilience; changelog Fixed |
| IX–X. Spec Traceability | PASS | Engineering origin from CI failure |
| XVIII. Small Reversible Changes | PASS | Easy revert of inserted steps |

**Post-design re-check**: PASS — no Complexity Tracking rows.

## Project Structure

### Documentation (this feature)

```text
specs/004-fix-buildx-hub-auth/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── buildx-hub-clear.md
└── tasks.md
```

### Source Code (repository root)

```text
.github/workflows/
├── reusable-workflow.yaml          # Clear Hub creds before Buildx (build_and_push + merge)
├── build-lambda.yaml               # Same before both Buildx setups
└── test-reusable-workflow.yaml     # Hermetic asserts for markers

CHANGELOG.md                        # Fixed: Buildx Hub auth flake
```

**Structure Decision**: Inline `run: docker logout` (tolerant of no prior login) immediately before each `docker/setup-buildx-action@v3`. No new composite action.

## Complexity Tracking

> No constitution violations requiring justification.
