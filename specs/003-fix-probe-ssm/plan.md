# Implementation Plan: Fix AWS probe auth and skip unused secret parameters

**Branch**: `003-fix-probe-ssm` | **Date**: 2026-12-02 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/003-fix-probe-ssm/spec.md`

## Summary

Repair trusted AWS allow/deny probes so they authenticate with the same credential mode the reusable workflow resolves (Cognito when ROLE_ARN + Cognito pool are present; role-based OIDC otherwise), gating Cognito probes on both ROLE_ARN and pool config and hard-failing if Cognito auth fails after a passed gate. In the reusable workflow setup job, apply a uniform need-gate so every secret-store (SSM) parameter is fetched only when the equivalent non-dry-run path would use it; keep documented defaults (including `/cloud/registry/PASSWORD`); on a needed read failure soft-fail to empty with a non-sensitive log and continue. Update hermetic asserts and package docs accordingly.

## Technical Context

**Language/Version**: GitHub Actions workflow YAML; bash in workflow steps; Markdown docs

**Primary Dependencies**: Existing `weni-ai/actions-workflows/cognito-aws-auth` composite; `aws-actions/configure-aws-credentials@v6` (role-mode probes only); AWS CLI `ssm get-parameter` / `sts get-caller-identity` already used in-repo — no new third-party Actions

**Storage**: N/A (ephemeral runner; AWS SSM Parameter Store read-only for probes/setup)

**Testing**: Extend `.github/workflows/test-reusable-workflow.yaml` hermetic-contract greps (probe Cognito path markers; need-gate / soft-fail markers in reusable setup); trusted-event allow/deny probes must succeed under Cognito when this repo’s secrets/vars are present; dry-run local remains green and must not fetch unused registry password when username/password login would not apply

**Target Platform**: GitHub-hosted `ubuntu-latest` (probe jobs + reusable setup)

**Project Type**: Reusable GitHub Actions library (`workflow_call` + CI validation workflow)

**Performance Goals**: Probe jobs authenticate and finish within normal Actions step budgets (no OIDC retry storm when Cognito is the correct path); setup secret resolution adds negligible overhead vs today’s unconditional SSM calls

**Constraints**: Callable path stays `.github/workflows/reusable-workflow.yaml`; no IAM trust-policy changes in AWS accounts beyond what Cognito probe auth already needs; no soft-skip after Cognito gate pass; soft SSM read must never log secret values; fork PRs never get probe credentials; keep PR contained (workflows + docs + changelog)

**Scale/Scope**: Two probe jobs in `test-reusable-workflow.yaml`; setup secret-resolution shell in `reusable-workflow.yaml` (and any duplicated decode/setup patterns that re-fetch the same params); docs in `build-and-update/README.md` + workflow comments; changelog entry

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Version Control and Review | PASS | Ships via PR; small diff expected |
| II. Security and Secrets | PASS | Need-gate reduces unused secret access; soft-fail logs reason class only; fork PRs still ungated from AWS |
| III. Observability | PASS | Soft-read failures logged; probe auth mode visible in docs/comments |
| IV. Code Clarity and Language | PASS | English identifiers/docs |
| V. Proportional Design | PASS | Reuse `cognito-aws-auth`; bash need-gates in existing setup step — no new abstraction layer |
| VI. Contained Changes | PASS | Probe + setup fetch behavior only; Cognito action internals untouched |
| VII. Verification Integrity | PASS | Real Cognito/role probes; hermetic greps for contract markers; no mocked deny |
| VIII. Versioned Contracts | PASS | Behavioral fix + documented soft-fail; changelog under Fixed/Security |
| IX–X. Spec Traceability | PASS | Engineering origin without product spec |
| XI–XII. Commits / Changelog | PASS (implement) | Conventional commits; Keep a Changelog |
| XIII. Spec Before Infra Automation | PASS | Plan from clarified `spec.md` |
| XIV–XVI. Source of Truth / Pipeline / Impact | PASS | Behavior in declared workflows; PR must state blast radius (probe auth + SSM need-gate) |
| XVII. Reuse and Immutable Pins | PASS | Reuses existing cognito action; no new floating deps required for this fix |
| XVIII. Small Reversible Changes | PASS | Revert workflow/docs; consumers keep defaults |
| XIX. Secrets Outside Code | PASS | Soft-fail forbids logging secret values |
| XX. Declared Environments and Metadata | PASS | Input defaults retained; docs updated |
| XXI. Validated Before Merge | PASS | Hermetic + dry-run + trusted probes |
| XXII–XXIII. Human Accountability / Break-glass | PASS | N/A for design |

**Post-design re-check**: PASS — contracts encode Cognito probe gate, need-gate matrix, and soft-fail semantics; no Complexity Tracking rows required.

## Project Structure

### Documentation (this feature)

```text
specs/003-fix-probe-ssm/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── probe-auth.md
│   └── setup-ssm-resolution.md
└── tasks.md             # /speckit-tasks (not this command)
```

### Source Code (repository root)

```text
.github/workflows/
├── reusable-workflow.yaml        # Need-gated SSM + soft-fail in setup secret resolution
└── test-reusable-workflow.yaml   # Cognito/role-aligned probes + hermetic asserts

build-and-update/
└── README.md                     # Probe/SSM docs: need-gate + soft-fail + default path retention

cognito-aws-auth/                 # Reused by probes; no internal change expected
└── action.yml

CHANGELOG.md                      # Fixed: probe auth mismatch; unused SSM fetch; soft-fail reads
```

**Structure Decision**: Keep all behavior in existing workflow files. Probes call the same `cognito-aws-auth` composite the reusable workflow already uses. Secret need-gating lives in the setup job’s existing “Set outputs” shell (single source of truth for SSM fetches). No new package directory.

## Complexity Tracking

> No constitution violations requiring justification.
