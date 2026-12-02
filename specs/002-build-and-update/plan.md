# Implementation Plan: Build and Update Workflow Package

**Branch**: `002-build-and-update` | **Date**: 2026-12-02 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-build-and-update/spec.md`

## Summary

Package the build/push/deploy reusable workflow’s docs and tests under top-level `build-and-update/` while keeping the callable entrypoint at `.github/workflows/reusable-workflow.yaml` (rename deferred). Move full contract docs from root README into `build-and-update/README.md` (sorted inputs/secrets; root becomes index + link). Change empty `aws_credential_type` resolution from repository-owner heuristics to presence of ROLE_ARN / Cognito pool configuration in the setup job. Add public `dry_run` input (default off) that builds and applies local target updates without image push or git commit/push. Add `build-and-update/test` fixtures and `.github/workflows/test-reusable-workflow.yaml` with always-on local dry-run + credential-rule checks, plus trusted-event-only non-mutating AWS allow/deny probes (never on fork PRs).

## Technical Context

**Language/Version**: GitHub Actions workflow YAML; bash in workflow steps; Markdown docs

**Primary Dependencies**: Existing reusable workflow stack (`docker/build-push-action@v6`, `aws-actions/configure-aws-credentials@v6`, `cognito-aws-auth`, `secret-output`, `actions-js/push`); no new third-party Actions required for core feature

**Storage**: N/A (ephemeral runner workspace + CI artifacts for dry-run diffs)

**Testing**: `.github/workflows/test-reusable-workflow.yaml` — hermetic credential-rule + docs/contract asserts; local `dry_run` call against `build-and-update/test` (no AWS secrets); trusted-event AWS allow + AccessDenied probes that skip when secrets absent / never on forks. Update `test-cognito-aws-auth.yaml` hermetic greps that assert org-owner defaulting.

**Target Platform**: GitHub-hosted `ubuntu-latest` / arm runners used by reusable workflow jobs

**Project Type**: Reusable GitHub Actions library (`workflow_call` + package docs/fixtures)

**Performance Goals**: Local dry-run CI path completes image build + fixture patch observability in under 15 minutes on GitHub-hosted runners under normal conditions

**Constraints**: Callable path unchanged; `dry_run` default off; no registry push / git push when `dry_run`; no AWS credentials on fork PRs for probes; backward compatible public inputs except empty-`aws_credential_type` semantics; SemVer/changelog for public contract; keep PR under 2k lines where practical (docs + workflow + fixtures + test)

**Scale/Scope**: One package directory (`build-and-update/` + `test/` fixtures); updates to one reusable workflow; one new CI workflow; root README slim-down; cognito hermetic test assertion updates; changelog entry

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Version Control and Review | PASS | Ships via PR; scope split if diff approaches 2k lines |
| II. Security and Secrets | PASS | Fork PRs get no AWS probe credentials; dry-run skips push; secrets not logged |
| III. Observability | PASS | Dry-run emits summary/artifact diffs; auth resolution logged without secrets |
| IV. Code Clarity and Language | PASS | English docs/identifiers |
| V. Proportional Design | PASS | Docs package + dry_run flags + setup resolution; no premature workflow path rename |
| VI. Contained Changes | PASS | No rename of callable YAML; Cognito action internals untouched except callers’ hermetic asserts |
| VII. Verification Integrity | PASS | Real dry-run build/patch; AWS probes non-mocked when run; hermetic rules for credential resolution |
| VIII. Versioned Contracts | PASS | Additive `dry_run`; intentional behavior change for empty `aws_credential_type` documented + changelog |
| IX–X. Spec Traceability | PASS | Engineering origin without product spec |
| XI–XII. Commits / Changelog | PASS (implement) | Conventional commits; changelog required |
| XIII. Spec Before Infra Automation | PASS | Plan derives from clarified `spec.md` |
| XIV–XVI. Source of Truth / Pipeline / Impact | PASS | Behavior stays in reusable workflow; PR must state blast radius (credential default + dry_run) |
| XVII. Reuse and Immutable Pins | PASS | No new floating third-party deps required |
| XVIII. Small Reversible Changes | PASS | Revert workflow/docs/test; consumers default dry_run off |
| XIX. Secrets Outside Code | PASS | Fixtures contain no secrets; artifacts are diffs of non-secret fixture files |
| XX. Declared Environments and Metadata | PASS | `dry_run` + credential docs with types/descriptions |
| XXI. Validated Before Merge | PASS | New test workflow + update cognito hermetic contract |
| XXII–XXIII. Human Accountability / Break-glass | PASS | N/A for design |

**Post-design re-check**: PASS — contracts document additive `dry_run` and credential auto-resolution change; AWS probe deny target left as documented implementation choice; no Complexity Tracking rows required.

## Project Structure

### Documentation (this feature)

```text
specs/002-build-and-update/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── reusable-workflow-package.md
│   └── test-reusable-workflow.md
└── tasks.md             # /speckit-tasks (not this command)
```

### Source Code (repository root)

```text
build-and-update/
├── README.md                 # Full consumer contract (moved/expanded from root)
└── test/
    ├── Dockerfile            # Minimal image for dry-run build
    ├── caller.workflow.yaml  # Sample consumer workflow referencing reusable path
    └── deploy/
        └── app/
            └── deployment.json   # Kubernetes-style patch target fixture

.github/workflows/
├── reusable-workflow.yaml           # dry_run + credential auto-resolve in setup
├── test-reusable-workflow.yaml      # NEW: hermetic + dry_run + trusted AWS probes
├── test-cognito-aws-auth.yaml       # Update hermetic asserts (remove org-owner default expectation)
├── test-secret-output.yaml
└── build-lambda.yaml

README.md                   # Index link to build-and-update/; remove inlined full contract
CHANGELOG.md                # Create/update at implement for public contract changes
```

**Structure Decision**: Keep callable workflow under `.github/workflows/reusable-workflow.yaml` (clarification Option B). Use `build-and-update/` as the documentation + test-fixture package alongside `cognito-aws-auth/` and `secret-output/`. CI validation lives as a sibling workflow under `.github/workflows/`.

## Complexity Tracking

> No constitution violations requiring justification.
