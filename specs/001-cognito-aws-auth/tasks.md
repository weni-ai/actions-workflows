---
description: "Task list for Cognito AWS Auth feature implementation"
---

# Tasks: Cognito AWS Auth for Reusable Workflow

**Input**: Design documents from `/specs/001-cognito-aws-auth/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included — spec FR-010 / User Story 5 require hermetic + optional live validation workflow.

**Organization**: Tasks grouped by user story for independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story label (US1–US5)
- Include exact file paths in descriptions

## Path Conventions

- Composite action: `cognito-aws-auth/`
- Reusable workflow: `.github/workflows/reusable-workflow.yaml`
- Tests: `.github/workflows/test-cognito-aws-auth.yaml`
- Docs: `cognito-aws-auth/README.md`, `secret-output/README.md`, `README.md`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create action directory and changelog scaffolding

- [x] T001 Create directory `cognito-aws-auth/` for the composite action per `plan.md` structure
- [x] T002 [P] Ensure `CHANGELOG.md` exists at repo root (create Keep a Changelog stub if missing) for the upcoming public contract entry

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Public workflow contract surface, action skeleton, `@v6` bump, and fork-PR fail-closed — MUST complete before story work

**⚠️ CRITICAL**: No user story work until this phase is complete

- [x] T003 Add `workflow_call` inputs `aws_credential_type` (string, default `role`) and `aws_cognito_identity_pool_id` (string, default `""`) plus secret `COGNITO_IDENTITY_POOL_ID` (optional) in `.github/workflows/reusable-workflow.yaml` per `contracts/reusable-workflow-auth.md`
- [x] T004 Create `cognito-aws-auth/action.yml` composite skeleton with inputs from `contracts/cognito-aws-auth-action.md` (`cognito-identity-pool-id` required; `role-arn` required; `aws-region` default `us-east-1`; `role-session-name` default run id; `debug` default false) and **no Cognito token outputs**
- [x] T005 Replace all `aws-actions/configure-aws-credentials@v4` references with `@v6` in `.github/workflows/reusable-workflow.yaml` (role-mode sites)
- [x] T006 Implement fork `pull_request` fail-closed guard (skip/fail AWS credential acquisition when head repo is a fork) at every auth site in `.github/workflows/reusable-workflow.yaml` per FR-013 / clarification A

**Checkpoint**: Foundation ready — inputs declared, action skeleton present, `@v6` pin, fork guard in place

---

## Phase 3: User Story 1 - Keep existing role-based AWS auth by default (Priority: P1) 🎯 MVP

**Goal**: Callers omitting `aws_credential_type` (or setting `role`) keep current OIDC→STS behavior with `@v6`

**Independent Test**: Invoke reusable workflow with default/`role` and `ROLE_ARN`; AWS auth works; Cognito pool id not required; invalid credential type fails clearly

### Implementation for User Story 1

- [x] T007 [US1] Gate existing role-mode `configure-aws-credentials@v6` steps in `.github/workflows/reusable-workflow.yaml` so they run only when `aws_credential_type` is empty or `role` (and fork guard allows)
- [x] T008 [US1] Add validation in setup of `.github/workflows/reusable-workflow.yaml` that rejects `aws_credential_type` values other than `role` or `cognito` with a clear error before AWS mutations
- [x] T009 [US1] Confirm role-mode path still reads `ROLE_ARN` / region as today across `setup`, `build_and_push`, `merge`, and `deploy` jobs in `.github/workflows/reusable-workflow.yaml`

**Checkpoint**: Default role mode works; invalid types fail; Cognito not required

---

## Phase 4: User Story 2 - Opt in to Cognito Identity Pool authentication (Priority: P1)

**Goal**: `aws_credential_type=cognito` exchanges GitHub OIDC via Cognito classic flow and assumes role through `cognito-aws-auth` (which calls `configure-aws-credentials@v6`)

**Independent Test**: With pool id + role ARN for an allow-listed repo, Cognito mode obtains credentials and `sts get-caller-identity` succeeds; missing pool id fails before mutations

### Implementation for User Story 2

- [x] T010 [US2] Implement Cognito classic exchange in `cognito-aws-auth/action.yml`: request GitHub OIDC with audience `cognito-identity.amazonaws.com`; call `GetId` / `GetOpenIdToken`; derive account id from `role-arn`; write token only under `$RUNNER_TEMP` with restrictive permissions (CredentialType/CognitoPoolRef/AuthSession rules in `data-model.md`)
- [x] T011 [US2] After exchange, call `aws-actions/configure-aws-credentials@v6` with `role-to-assume`, `web-identity-token-file`, `aws-region`, and `role-session-name` inside `cognito-aws-auth/action.yml`; do not expose Cognito token as an action output
- [x] T012 [US2] Add token-file cleanup (`if: always()` and/or shell `trap`) in `cognito-aws-auth/action.yml` so `$RUNNER_TEMP` token is removed on success, failure, and cancellation
- [x] T013 [US2] Add defense-in-depth fork `pull_request` refusal inside `cognito-aws-auth/action.yml` per action contract
- [x] T014 [US2] Resolve Cognito pool id inside `cognito-aws-auth` with precedence input → secret → vars; reusable workflow passes the three sources; fail if Cognito mode and all empty
- [x] T015 [US2] Wire Cognito mode in `setup`, `build_and_push`, `merge`, and `deploy` jobs of `.github/workflows/reusable-workflow.yaml` to call `cognito-aws-auth` with pool sources, role ARN, region, and debug; re-auth per job (no Cognito token in job outputs)

**Checkpoint**: Cognito mode authenticates end-to-end; role mode unchanged

---

## Phase 5: User Story 4 - Prevent credential leakage and untrusted execution abuse (Priority: P1)

**Goal**: No token/credential leakage via logs, outputs, caches, artifacts; fork PRs cannot mint credentials

**Independent Test**: Inspect Cognito/role auth paths for masking and non-persistence; fork PR does not get AWS credentials; token files not in workspace/artifacts

### Implementation for User Story 4

- [x] T016 [US4] Audit `cognito-aws-auth/action.yml` and Cognito/role steps in `.github/workflows/reusable-workflow.yaml` to ensure OIDC/Cognito/AWS secrets are masked and never written to logs, step summaries, plaintext job outputs, caches, or artifacts (FR-008 / FR-008a)
- [x] T017 [US4] Verify Cognito web identity token is never passed via `secret-output` / job outputs in `.github/workflows/reusable-workflow.yaml`; only existing non-token secrets (ROLE_ARN, registry, VCS) remain encoded
- [x] T018 [US4] Confirm fork-PR guard from T006/T013 blocks both credential types when `aws_cognito_identity_pool_id` or role ARN would otherwise come from inputs/vars

**Checkpoint**: Leakage and fork-abuse controls verified

---

## Phase 6: User Story 3 - Debug Cognito authentication when enabled (Priority: P2)

**Goal**: Opt-in `debug` prints useful non-secret Cognito diagnostics

**Independent Test**: `debug=true` shows pool source/presence, region, role ARN shape, step status; tokens/keys never printed; `debug` off stays quiet

### Implementation for User Story 3

- [x] T019 [US3] Add debug diagnostics step/path in `cognito-aws-auth/action.yml` gated on `debug` input (non-secret fields only per User Story 3)
- [x] T020 [US3] Pass workflow `inputs.debug` into `cognito-aws-auth` invocations in `.github/workflows/reusable-workflow.yaml` and optionally emit a workflow-level Cognito debug summary step when Cognito mode + debug enabled

**Checkpoint**: Debug is opt-in and secret-safe

---

## Phase 7: User Story 5 - Document contract and provide a validation test (Priority: P2)

**Goal**: Action READMEs + root index links; hermetic test workflow always; optional live identity check skips without secrets

**Independent Test**: Docs links present; `test-cognito-aws-auth.yaml` hermetic green without secrets; live job skips or runs non-mutating identity check when secrets exist

### Tests for User Story 5

- [x] T021 [P] [US5] Create hermetic jobs in `.github/workflows/test-cognito-aws-auth.yaml` asserting `cognito-aws-auth/action.yml` exists, required inputs are declared, and no Cognito token output is defined
- [x] T022 [P] [US5] Add optional live Cognito auth + `aws sts get-caller-identity` job in `.github/workflows/test-cognito-aws-auth.yaml` that is explicitly labeled live/integration and skips when `ROLE_ARN` / pool id secrets-or-vars are absent (non-mutating only)

### Implementation for User Story 5

- [x] T023 [P] [US5] Write `cognito-aws-auth/README.md` covering inputs, pool-id resolution when used from reusable workflow, `@v6` usage, debug behavior, fork/PR risk, and note that pool id/account id are not credentials (FR-009 / FR-015)
- [x] T024 [P] [US5] Create `secret-output/README.md` by moving detailed secret-output documentation out of root `README.md`
- [x] T025 [US5] Update root `README.md` to document reusable-workflow `aws_credential_type` / `aws_cognito_identity_pool_id` / `COGNITO_IDENTITY_POOL_ID`, link to `cognito-aws-auth/README.md` and `secret-output/README.md`, and remove inlined secret-output detail
- [x] T026 [US5] Add Keep a Changelog entry under Added/Changed/Security in `CHANGELOG.md` for the new auth inputs and `cognito-aws-auth` action

**Checkpoint**: Docs + hermetic/optional-live tests complete

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Final validation against quickstart and consistency

- [x] T027 Run local checks from `specs/001-cognito-aws-auth/quickstart.md` section 1 (file presence and `rg` contract greps)
- [x] T028 [P] Review `.github/workflows/reusable-workflow.yaml` for consistent Cognito vs role branching and English-only comments/messages
- [x] T029 Document PR blast radius (inputs, auth modes, `@v6` bump, consumers defaulting to `role`) in the pull request description when opening the PR

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Start immediately
- **Foundational (Phase 2)**: Depends on Setup — **BLOCKS** all user stories
- **US1 (Phase 3)**: After Foundational — MVP
- **US2 (Phase 4)**: After US1 (shares reusable-workflow auth sites; needs working default path)
- **US4 (Phase 5)**: After US2 (audits Cognito + role paths together); fork guard itself landed in Foundational
- **US3 (Phase 6)**: After US2 (debug builds on Cognito action)
- **US5 (Phase 7)**: After US2+US3 action/workflow behavior exists; docs/tests can parallelize internally
- **Polish (Phase 8)**: After desired stories complete

### User Story Dependencies

- **US1 (P1)**: After Foundational — no dependency on Cognito implementation
- **US2 (P1)**: After US1 — implements Cognito path
- **US4 (P1)**: After US2 — leakage audit of full auth surface (fork guard already in Foundational)
- **US3 (P2)**: After US2
- **US5 (P2)**: After US2 (and preferably US3 for debug docs accuracy)

### Parallel Opportunities

- T001 / T002 in Setup
- Within US5: T021 ‖ T022; T023 ‖ T024 before T025
- T028 can parallel with T027 after implementation

---

## Parallel Example: User Story 5

```bash
# Hermetic + live test workflow jobs (different concerns, same file sequentially if needed):
Task: "Hermetic jobs in .github/workflows/test-cognito-aws-auth.yaml"
Task: "Optional live identity job in .github/workflows/test-cognito-aws-auth.yaml"

# Docs in parallel (different files):
Task: "Write cognito-aws-auth/README.md"
Task: "Create secret-output/README.md from root README content"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 Setup
2. Phase 2 Foundational (inputs, skeleton, `@v6`, fork guard)
3. Phase 3 US1 — default role path validated
4. **STOP and VALIDATE** before Cognito wiring

### Incremental Delivery

1. Setup + Foundational → contract surface ready
2. US1 → role-mode MVP
3. US2 → Cognito auth
4. US4 → leakage audit
5. US3 → debug
6. US5 → docs + tests
7. Polish → quickstart greps + PR blast radius

### Suggested MVP scope

**US1 only** (with Foundational): reusable workflow still defaults to role auth on `@v6`, fork-safe, new inputs declared but Cognito path not required for MVP demo.

---

## Notes

- [P] = different files / no incomplete-task dependency
- Spec validation workflow is mandatory (include test tasks)
- Do not pass Cognito tokens via job outputs
- Pin `aws-actions/configure-aws-credentials@v6` only (no SHA)
- Commit after each task or logical group (Conventional Commits)
