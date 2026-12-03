---
description: "Task list for Fix AWS probe auth and skip unused secret parameters"
---

# Tasks: Fix AWS probe auth and skip unused secret parameters

**Input**: Design documents from `/specs/003-fix-probe-ssm/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Hermetic contract greps are required by the plan/contracts (not optional TDD). Live Cognito probe validation is via CI on trusted events (quickstart).

**Organization**: Tasks grouped by user story for independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story label (US1–US3)
- Include exact file paths in descriptions

## Path Conventions

- Probe CI: `.github/workflows/test-reusable-workflow.yaml`
- Reusable workflow: `.github/workflows/reusable-workflow.yaml`
- Package docs: `build-and-update/README.md`
- Cognito action (reuse only): `cognito-aws-auth/`
- Changelog: `CHANGELOG.md`
- Contracts: `specs/003-fix-probe-ssm/contracts/probe-auth.md`, `specs/003-fix-probe-ssm/contracts/setup-ssm-resolution.md`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm working tree and changelog scaffolding for the public behavior fix

- [x] T001 Confirm feature artifacts exist under `specs/003-fix-probe-ssm/` (`plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`) and note blast radius (probe auth + SSM need-gate) for the eventual PR
- [x] T002 [P] Ensure `CHANGELOG.md` exists at repo root (Keep a Changelog) ready for Fixed/Security entries from this feature

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Agree stable hermetic marker strings and map all SSM call sites before story edits — MUST complete before US work

**⚠️ CRITICAL**: No user story work until this phase is complete

- [x] T003 Document chosen grep-stable marker strings (e.g. `ssm need-gate`, `SSM soft-fail`, Cognito probe step naming) in a short comment block at the top of the `hermetic-contract` assert step plan inside `.github/workflows/test-reusable-workflow.yaml` OR as an implementer note in `specs/003-fix-probe-ssm/contracts/` — markers must match what US1/US2 will embed in workflow YAML
- [x] T004 Inventory every `aws ssm get-parameter` site in `.github/workflows/reusable-workflow.yaml` (setup full secret resolution ~L278–324; encode-only Set outputs in `build_and_push` / `merge` / `deploy` ~L519, ~L781, ~L967) and record which SecretStoreBinding each serves so US2 can update all of them

**Checkpoint**: Markers chosen; all SSM sites listed — US1 and US2 can proceed (preferably US1 first for MVP)

---

## Phase 3: User Story 1 - Trusted AWS probes authenticate like the real workflow (Priority: P1) 🎯 MVP

**Goal**: Allow/deny probes resolve Cognito vs role like the reusable workflow, gate Cognito on ROLE_ARN + pool, hard-fail Cognito auth after a passed gate, keep fork/skip behavior

**Independent Test**: On a trusted event with ROLE_ARN + Cognito pool, probes authenticate via Cognito and complete (allow identity OK; deny expects AccessDenied/ParameterNotFound). Fork PRs / missing config skip. Gate-pass + Cognito auth failure fails the job. Hermetic greps for Cognito probe path pass.

### Implementation for User Story 1

- [x] T005 [US1] Refactor shared gate logic in `.github/workflows/test-reusable-workflow.yaml` for `aws-allow-probe` and `aws-deny-probe` per `contracts/probe-auth.md` / `data-model.md` CredentialMode: resolve `cognito` when ROLE_ARN ∧ Cognito pool (`secrets.COGNITO_IDENTITY_POOL_ID` or `vars.COGNITO_IDENTITY_POOL_ID`); else `role` when ROLE_ARN; else skip (`run=false`); fork and untrusted events still skip (FR-004)
- [x] T006 [US1] For Cognito mode in `aws-allow-probe` within `.github/workflows/test-reusable-workflow.yaml`, replace OIDC-only `aws-actions/configure-aws-credentials@v6` with `weni-ai/actions-workflows/cognito-aws-auth` (same pool secret/var + ROLE_ARN wiring as reusable setup; pin ref consistent with reusable workflow); **no** `continue-on-error` (FR-001, FR-002, FR-010)
- [x] T007 [US1] For Cognito mode in `aws-deny-probe` within `.github/workflows/test-reusable-workflow.yaml`, apply the same Cognito auth step as T006 (deny target `/cloud/github/FORBIDDEN_PROBE` behavior unchanged per research)
- [x] T008 [US1] Keep role-mode path in both probe jobs in `.github/workflows/test-reusable-workflow.yaml` using `aws-actions/configure-aws-credentials@v6` with `role-to-assume: ${{ secrets.ROLE_ARN }}` when CredentialMode is `role`
- [x] T009 [US1] Add/update workflow comments on probe jobs in `.github/workflows/test-reusable-workflow.yaml` documenting credential mode selection, Cognito gate requirements, and hard-fail-after-gate (FR-008 partial for probes)
- [x] T010 [US1] Extend `hermetic-contract` asserts in `.github/workflows/test-reusable-workflow.yaml` to grep Cognito probe markers (`cognito-aws-auth`) and gate dual-requirement (ROLE_ARN + pool) markers from T003

**Checkpoint**: Probes use Cognito when appropriate; hermetic asserts lock the contract; MVP unblocks green trusted CI for auth

---

## Phase 4: User Story 2 - Do not fetch unused secret-store parameters (Priority: P1)

**Goal**: Need-gate every setup (and sibling) SSM fetch; keep `/cloud/registry/PASSWORD` default; soft-fail needed reads to empty + non-sensitive log; dry-run uses equivalent non-dry-run need set

**Independent Test**: Role-based / no-username path makes zero SSM calls for registry password. Username/password path may fetch password. Needed-read failure yields empty + warning, setup continues. Hermetic greps for need-gate / soft-fail markers pass.

### Implementation for User Story 2

- [x] T011 [US2] In setup “Set outputs” of `.github/workflows/reusable-workflow.yaml`, introduce a reusable bash helper (inline function) for soft-fail SSM reads: on failure set empty, emit `::warning::` with parameter name + reason class only (`AccessDenied` \| `ParameterNotFound` \| `other`), never secret values (FR-011; `data-model.md` SoftFailEvent)
- [x] T012 [US2] Apply need-gate + soft-fail helper to **encode secret**, **VCS token**, **registry username**, **registry URL** resolution in setup “Set outputs” of `.github/workflows/reusable-workflow.yaml` per `contracts/setup-ssm-resolution.md` need table; retain existing path defaults; empty path means do not fetch (FR-005, FR-007)
- [x] T013 [US2] Apply need-gate for **registry password** in setup “Set outputs” of `.github/workflows/reusable-workflow.yaml`: fetch default `/cloud/registry/PASSWORD` only when username/password RegistryLoginPath would apply (`image_registry_username` or `REGISTRY_USERNAME` or non-empty `aws_ssm_registry_username`); skip when role-based login (username empty); dry-run does not clear this need set (FR-006, FR-009; clarify dry-run parity)
- [x] T014 [US2] Apply the same soft-fail helper to encode-secret SSM fetches in sibling “Set outputs” steps of `build_and_push`, `merge`, and `deploy` jobs in `.github/workflows/reusable-workflow.yaml` (~L519, ~L781, ~L967) so needed-read failures do not abort those steps solely due to SSM errors
- [x] T015 [US2] Embed T003 markers (`ssm need-gate`, `SSM soft-fail`) as comments or unique log strings in `.github/workflows/reusable-workflow.yaml` at the gated fetch sites
- [x] T016 [US2] Extend `hermetic-contract` asserts in `.github/workflows/test-reusable-workflow.yaml` to require need-gate and soft-fail markers and a grepable password-gated-on-username condition/comment

**Checkpoint**: Unused `/cloud/registry/PASSWORD` not fetched on role-login paths; soft-fail works; hermetic locked

---

## Phase 5: User Story 3 - Operators understand probe auth and secret fetches (Priority: P2)

**Goal**: Package README and related notes explain probe credential mode, need-gate, retained defaults, and soft-fail

**Independent Test**: Maintainer can answer from docs alone which auth mode probes use, when SSM defaults are fetched, and what happens on needed-read failure

### Implementation for User Story 3

- [x] T017 [P] [US3] Update SSM / registry credential sections in `build-and-update/README.md` for need-gate, retained `/cloud/registry/PASSWORD` default, and soft-fail (empty + logged error + continue) per FR-008 and `contracts/setup-ssm-resolution.md`
- [x] T018 [P] [US3] Document trusted AWS probe credential mode (Cognito vs role), gate requirements, and skip/fail rules in `build-and-update/README.md` (and/or cross-link from test workflow comments already added in T009) per `contracts/probe-auth.md`
- [x] T019 [US3] Add Keep a Changelog entries in `CHANGELOG.md` under Fixed (probe Cognito auth; skip unused SSM) and note soft-fail behavior (Security or Fixed as appropriate)

**Checkpoint**: Docs + changelog match implemented behavior

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: End-to-end validation against quickstart; PR impact note

- [x] T020 Run through `specs/003-fix-probe-ssm/quickstart.md` validation checklist (hermetic, dry-run no unused password fetch, trusted Cognito probes when secrets present, skip paths)
- [x] T021 [P] Final pass: ensure soft-fail warnings never print secret values anywhere in `.github/workflows/reusable-workflow.yaml`; confirm deny probe still fails closed on unexpected allow
- [x] T022 Draft PR blast-radius summary (probe auth path change; SSM need-gate + soft-fail) matching Constitution XVI for the implement PR

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS US1–US3
- **US1 (Phase 3)**: After Foundational — MVP; unblocks green Cognito probes
- **US2 (Phase 4)**: After Foundational — can start in parallel with US1 if staffed (different primary files: probes vs reusable setup), but both touch `test-reusable-workflow.yaml` hermetic asserts → serialize hermetic edits or combine carefully
- **US3 (Phase 5)**: After US1+US2 behavior exists (docs should match reality); README tasks [P] relative to each other
- **Polish (Phase 6)**: After desired stories complete

### User Story Dependencies

- **US1 (P1)**: Independent after Foundational — primary file `test-reusable-workflow.yaml`
- **US2 (P1)**: Independent after Foundational — primary file `reusable-workflow.yaml`; hermetic asserts share test workflow with US1
- **US3 (P2)**: Depends on US1/US2 decisions being implemented so docs are accurate

### Parallel Opportunities

- T001 / T002 in Setup
- After Foundational: US1 probe auth (T005–T010) vs US2 need-gate core (T011–T014) on different files until hermetic assert tasks (T010 / T016)
- T017 / T018 docs in parallel; T019 changelog after or with docs
- T021 parallel with T020 if careful

---

## Parallel Example: User Story 1

```bash
# After Foundational, single-owner sequence recommended for probes:
Task: "T005 gate refactor in test-reusable-workflow.yaml"
Task: "T006 allow-probe Cognito auth"
Task: "T007 deny-probe Cognito auth"
Task: "T008 role-mode path retained"
# Then comments + hermetic:
Task: "T009 comments"
Task: "T010 hermetic greps"
```

## Parallel Example: User Story 2

```bash
# Helper first, then bindings (same file — sequential):
Task: "T011 soft-fail helper in reusable-workflow.yaml setup"
Task: "T012 need-gate encode/vcs/username/url"
Task: "T013 need-gate registry password"
Task: "T014 soft-fail encode in build_and_push/merge/deploy"
Task: "T015 markers + T016 hermetic"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 Setup → Phase 2 Foundational
2. Phase 3 US1 (Cognito probes)
3. **STOP**: Validate trusted allow/deny probes green (fixes run 46963604635 class failure)
4. Proceed to US2 for unused SSM / soft-fail

### Incremental Delivery

1. US1 → green Cognito probes
2. US2 → need-gate + soft-fail (stops unused `/cloud/registry/PASSWORD` fetch)
3. US3 → docs/changelog
4. Polish → quickstart sign-off + PR blast radius

### Parallel Team Strategy

1. Together: Setup + Foundational (markers + SSM inventory)
2. Dev A: US1 probes; Dev B: US2 setup need-gate — merge hermetic asserts last
3. Either: US3 docs + changelog
4. Together: quickstart validation on trusted push/PR

---

## Notes

- [P] = different files / no incomplete-task dependency
- Do not change `cognito-aws-auth` internals unless a probe wiring bug forces it (out of default scope)
- Default SSM paths stay; need-gate skips unused fetches
- Soft-fail does not replace the need-gate
- Suggested MVP: **US1 only**; full fix for the reported unused PASSWORD issue needs **US1 + US2**
