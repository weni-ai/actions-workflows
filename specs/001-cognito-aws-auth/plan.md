# Implementation Plan: Cognito AWS Auth for Reusable Workflow

**Branch**: `001-cognito-aws-auth` | **Date**: 2026-12-02 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-cognito-aws-auth/spec.md`

## Summary

Add opt-in Cognito Identity Pool authentication to `.github/workflows/reusable-workflow.yaml` via input `aws_credential_type` (`role` default | `cognito`), resolving pool id from input → secret → vars. Implement first-party composite action `cognito-aws-auth/` that exchanges GitHub OIDC for a Cognito classic-flow token, then calls `aws-actions/configure-aws-credentials@v6` with `web-identity-token-file` so credentials land in the job environment without exposing the Cognito token. Harden fork-PR fail-closed, temp-file cleanup, and docs (`cognito-aws-auth/README.md`, move `secret-output` docs, root README links). Add hermetic test workflow plus optional live identity check.

## Technical Context

**Language/Version**: GitHub Actions workflow YAML; composite action shell (bash); existing Docker action for `secret-output` unchanged

**Primary Dependencies**: `aws-actions/configure-aws-credentials@v6` (trusted official Action; major-version pin for role and Cognito paths); GitHub OIDC (`id-token: write`); AWS Cognito Identity classic APIs (`GetId`, `GetOpenIdToken`); AWS STS via official Action

**Storage**: N/A (ephemeral runner temp token files only)

**Testing**: `.github/workflows/test-cognito-aws-auth.yaml` — hermetic contract checks always; optional live `sts get-caller-identity` skips without secrets (patterned after `test-secret-output.yaml`)

**Target Platform**: GitHub-hosted `ubuntu-latest` / arm runners used by reusable workflow jobs

**Project Type**: Reusable GitHub Actions library (workflow_call + composite/Docker actions)

**Performance Goals**: Cognito auth path completes usable identity check in under 60 seconds under normal conditions (SC-002)

**Constraints**: No Cognito token as action/job output; no tokens in logs/cache/artifacts; fork `pull_request` fail-closed; backward compatible default `role`; bump existing `configure-aws-credentials@v4` → `@v6` in reusable workflow; SemVer/changelog for public contract change

**Scale/Scope**: One composite action; updates to one reusable workflow (all auth call sites); docs for two actions + root README; one new test workflow

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Version Control and Review | PASS | Change ships via PR; keep under 2k lines by limiting to auth + docs + test |
| II. Security and Secrets | PASS | Prefer OIDC; mask tokens; no third-party Cognito Action; official Action pinned `@v6` |
| III. Observability | PASS | Opt-in `debug`; failures explicit; no secret logging |
| IV. Code Clarity and Language | PASS | English identifiers/docs |
| V. Proportional Design | PASS | Single concrete Cognito classic path; no enhanced/role-chain |
| VI. Contained Changes | PASS | Scope limited to Cognito auth, docs move, tests |
| VII. Verification Integrity | PASS | Hermetic contract tests + optional labeled live check |
| VIII. Versioned Contracts | PASS | New inputs/secrets are additive; default preserves old behavior; changelog Required at implement |
| IX–X. Spec Traceability / No Silent Divergence | PASS | Engineering origin without product spec; residual IAM risks documented |
| XI–XII. Commits / Changelog | PASS (implement phase) | Conventional commits; changelog entry for public contract |
| XIII. Spec Before Infra Automation | PASS | This plan derives from `spec.md` |
| XIV–XVI. Source of Truth / Pipeline / Impact | PASS | Auth remains in reusable workflow; PR must document blast radius |
| XVII. Reuse and Immutable Pins | PASS | First-party Cognito action; `configure-aws-credentials@v6` major pin (trusted official Action exception vs commit SHA) |
| XVIII. Small Reversible Changes | PASS | Consumers stay on `role` until opt-in; revert pin/workflow |
| XIX. Secrets Outside Code | PASS | Tokens not in outputs/artifacts; secret-output path unchanged for ROLE_ARN etc. |
| XX. Declared Environments and Metadata | PASS | New inputs documented with types |
| XXI. Validated Before Merge | PASS | New test workflow + existing gates |
| XXII–XXIII. Human Accountability / Break-glass | PASS | N/A for design |

**Post-design re-check**: PASS — contracts declare additive public inputs; residual IAM trust width accepted outside repo; no constitution violations requiring Complexity Tracking.

## Project Structure

### Documentation (this feature)

```text
specs/001-cognito-aws-auth/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── cognito-aws-auth-action.md
│   └── reusable-workflow-auth.md
└── tasks.md             # /speckit-tasks (not this command)
```

### Source Code (repository root)

```text
cognito-aws-auth/
├── action.yml           # Composite: Cognito exchange + configure-aws-credentials
└── README.md

secret-output/
├── action.yml           # Existing
├── Dockerfile
├── entrypoint.sh
└── README.md            # Moved from root README detail

.github/workflows/
├── reusable-workflow.yaml          # aws_credential_type + cognito path + fork guard
├── test-cognito-aws-auth.yaml      # Hermetic + optional live
├── test-secret-output.yaml         # Existing
└── build-lambda.yaml               # Existing

README.md                # Index links + new workflow inputs/secrets; secret-output detail removed
CHANGELOG.md             # If present / create per constitution at implement
```

**Structure Decision**: Extend the existing Actions library layout — new composite action beside `secret-output/`, wire into `reusable-workflow.yaml`, add sibling test workflow, keep Speckit artifacts under `specs/001-cognito-aws-auth/`.

## Complexity Tracking

> No constitution violations requiring justification.
