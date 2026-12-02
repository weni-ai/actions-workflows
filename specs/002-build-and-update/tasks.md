---
description: "Task list for Build and Update Workflow Package feature implementation"
---

# Tasks: Build and Update Workflow Package

**Input**: Design documents from `/specs/002-build-and-update/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included — spec US5/US6 and FR-016–FR-020 require fixtures, `test-reusable-workflow.yaml` (hermetic + dry-run + trusted AWS probes), and cognito hermetic assertion updates.

**Organization**: Tasks grouped by user story for independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story label (US1–US6)
- Include exact file paths in descriptions

## Path Conventions

- Package docs/fixtures: `build-and-update/`, `build-and-update/test/`
- Reusable workflow: `.github/workflows/reusable-workflow.yaml`
- Package CI: `.github/workflows/test-reusable-workflow.yaml`
- Related hermetic: `.github/workflows/test-cognito-aws-auth.yaml`
- Root index: `README.md`
- Changelog: `CHANGELOG.md`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create package directories and changelog scaffolding

- [x] T001 Create directories `build-and-update/` and `build-and-update/test/deploy/app/` per `plan.md` structure
- [x] T002 [P] Ensure `CHANGELOG.md` exists at repo root (create Keep a Changelog stub if missing) for upcoming public contract entries

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Declare `dry_run` on the public contract and prepare setup outputs so credential resolution and dry-run gates can plug in — MUST complete before story work

**⚠️ CRITICAL**: No user story work until this phase is complete

- [x] T003 Add `workflow_call` input `dry_run` (string, default `""`, description per `contracts/reusable-workflow-package.md`) in `.github/workflows/reusable-workflow.yaml`
- [x] T004 Extend `setup` job outputs in `.github/workflows/reusable-workflow.yaml` to include an effective credential-type output (e.g. `aws_credential_type` / `EFFECTIVE_CREDENTIAL_TYPE`) for later jobs to consume (no org-owner derivation yet if deferred to US3, but output slot must exist)

**Checkpoint**: Foundation ready — `dry_run` declared; setup can publish effective credential type

---

## Phase 3: User Story 1 - Discover the build-and-update package docs (Priority: P1) 🎯 MVP

**Goal**: Full consumer contract lives under `build-and-update/README.md`; root README links to it instead of hosting the sole full contract

**Independent Test**: Root README links to `build-and-update/`; package README lists all public inputs/secrets alphabetically with examples using `.github/workflows/reusable-workflow.yaml`

### Implementation for User Story 1

- [x] T005 [US1] Create `build-and-update/README.md` with full workflow contract moved/expanded from root `README.md`: How It Works, Usage examples, Inputs table, Secrets table, Cognito notes — examples use `.github/workflows/reusable-workflow.yaml`
- [x] T006 [US1] Ensure `build-and-update/README.md` documents **every** public `workflow_call` input and secret from `.github/workflows/reusable-workflow.yaml`, sorted alphabetically by name, including `dry_run` and credential auto-resolution behavior (may stub auto-resolution text until US3 lands, then refresh in polish if needed)
- [x] T007 [US1] Slim root `README.md` to an index: short summary of the build/push/deploy workflow + link to `build-and-update/README.md`; keep links to `cognito-aws-auth/` and `secret-output/`

**Checkpoint**: Docs discoverable via root link; package README is the full contract

---

## Phase 4: User Story 2 - Keep existing consumer pins working (Priority: P1)

**Goal**: Callable path remains `.github/workflows/reusable-workflow.yaml`; docs state rename/removal is future work

**Independent Test**: Docs and examples still show the legacy/current `uses:` path; no second preferred callable path introduced

### Implementation for User Story 2

- [x] T008 [US2] Add an explicit note in `build-and-update/README.md` (and briefly in root `README.md` if useful) that `.github/workflows/reusable-workflow.yaml` remains the callable entrypoint and that a future path rename/removal may occur later (FR-006)

**Checkpoint**: Consumers need zero path changes; future-rename called out

---

## Phase 5: User Story 3 - Resolve empty aws_credential_type from provided AWS config (Priority: P1)

**Goal**: Empty `aws_credential_type` resolves in setup from ROLE_ARN / Cognito pool presence; explicit values win; org-owner heuristic removed

**Independent Test**: ROLE_ARN only → `role`; ROLE_ARN + pool → `cognito`; explicit `role`/`cognito` respected; later jobs use setup-resolved value (no `repository_owner` re-derivation)

### Implementation for User Story 3

- [x] T009 [US3] Remove `github.repository_owner == 'vtex'` (and equivalent) empty-`aws_credential_type` defaulting from `env.AWS_CREDENTIAL_TYPE` / related expressions in `.github/workflows/reusable-workflow.yaml` (FR-011)
- [x] T010 [US3] Implement presence-based resolution in the `setup` job of `.github/workflows/reusable-workflow.yaml` per `data-model.md` EffectiveCredentialType: explicit input → validate `role`|`cognito`; else ROLE_ARN∧pool → `cognito`; else ROLE_ARN → `role`; publish to setup outputs / env for later jobs (FR-007–FR-010)
- [x] T011 [US3] Update all later-job auth gates in `.github/workflows/reusable-workflow.yaml` (`build_and_push`, `merge`, `deploy`, and remaining setup auth steps) to consume the setup-resolved effective credential type instead of owner-based `env.AWS_CREDENTIAL_TYPE`
- [x] T012 [US3] Refresh credential auto-resolution wording in `build-and-update/README.md` to match implemented rules (ROLE_ARN includes `aws_role_arn` input; pool from input/secret/vars)

**Checkpoint**: Presence-based resolution works end-to-end; owner heuristic gone

---

## Phase 6: User Story 4 - Fail clearly when empty credential type cannot be resolved (Priority: P2)

**Goal**: Unresolved empty credential type fails clearly when AWS is required; invalid explicit values fail with allowed list

**Independent Test**: Empty type + no ROLE_ARN (when AWS needed) fails with actionable message; invalid type fails listing `role`, `cognito`, or empty

### Implementation for User Story 4

- [x] T013 [US4] In setup validation of `.github/workflows/reusable-workflow.yaml`, fail with a clear error when `aws_credential_type` is non-empty and not `role` or `cognito`
- [x] T014 [US4] In setup of `.github/workflows/reusable-workflow.yaml`, when effective type is unresolved and the run requires AWS auth (non-`dry_run` paths that would authenticate), fail with an actionable message naming missing ROLE_ARN / pool configuration before registry/deploy mutations

**Checkpoint**: Misconfiguration fails early with clear messages

---

## Phase 7: User Story 5 - Dry-run the workflow against package test fixtures (Priority: P1)

**Goal**: `dry_run=true` builds and patches locally without image/git push; fixtures under `build-and-update/test`; CI dry-run always runs without AWS secrets

**Independent Test**: `test-reusable-workflow.yaml` dry-run against fixtures builds image, shows local `deployment.json` changes, pushes neither image nor git

### Tests for User Story 5

- [x] T015 [P] [US5] Create minimal `build-and-update/test/Dockerfile` suitable for a fast local dry-run build
- [x] T016 [P] [US5] Create sample consumer workflow `build-and-update/test/caller.workflow.yaml` documenting `uses: weni-ai/actions-workflows/.github/workflows/reusable-workflow.yaml@…` with `dry_run: 'true'` example inputs
- [x] T017 [P] [US5] Create kubernetes patch fixture `build-and-update/test/deploy/app/deployment.json` compatible with default `target_patch_file` / `target_patch_key` behavior

### Implementation for User Story 5

- [x] T018 [US5] Gate image registry push / digest push / registry `cache-to` paths in `.github/workflows/reusable-workflow.yaml` so they do not run when `inputs.dry_run == 'true'` while still performing a local image build (research.md §3)
- [x] T019 [US5] Skip or no-op registry merge/manifest push job paths in `.github/workflows/reusable-workflow.yaml` when `dry_run` is true
- [x] T020 [US5] Keep deploy checkout + local file patch in `.github/workflows/reusable-workflow.yaml` when `dry_run` is true; skip `actions-js/push` Commit & Push step; emit `$GITHUB_STEP_SUMMARY` and/or upload an artifact with diffs/updated files (FR-014–FR-015)
- [x] T021 [US5] Ensure `dry_run` path can succeed without AWS secrets (skip ECR login / SSM / AWS auth when dry-run and secrets absent) in `.github/workflows/reusable-workflow.yaml`
- [x] T022 [US5] Create `.github/workflows/test-reusable-workflow.yaml` with always-on `hermetic-contract` job asserting package README/fixtures/`dry_run` input presence and absence of org-owner credential default per `contracts/test-reusable-workflow.md`
- [x] T023 [US5] Add always-on `dry-run-local` job in `.github/workflows/test-reusable-workflow.yaml` that calls the reusable workflow with `dry_run: 'true'`, single-arch, fixtures under `build-and-update/test`, `target_repository: ${{ github.repository }}`, and fails CI on dry-run failure without requiring AWS secrets
- [x] T024 [US5] Document `dry_run` behavior and fixture layout in `build-and-update/README.md`

**Checkpoint**: Local dry-run CI proves build + patch without remote mutations

---

## Phase 8: User Story 6 - Trusted AWS allow and deny probes (Priority: P1)

**Goal**: On trusted events with secrets, non-mutating allow + expected AccessDenied probes; never on fork PRs; skip if secrets absent

**Independent Test**: Fork PR → no AWS probe auth; trusted + secrets → allow succeeds and deny observes AccessDenied; missing secrets → probes skip, dry-run still gates

### Implementation for User Story 6

- [x] T025 [US6] Add trusted-event gate helpers/conditions in `.github/workflows/test-reusable-workflow.yaml` (same-repo PR, push to default branch, `workflow_dispatch`; exclude fork PRs) per FR-019–FR-020
- [x] T026 [US6] Add `aws-allow-probe` job in `.github/workflows/test-reusable-workflow.yaml`: skips without secrets; on trusted+secrets runs non-mutating allow check (e.g. `sts get-caller-identity`)
- [x] T027 [US6] Add `aws-deny-probe` job in `.github/workflows/test-reusable-workflow.yaml`: skips without secrets; attempts documented forbidden SSM parameter/action; requires AccessDenied; fails on unexpected allow; document deny target in the workflow comments/README
- [x] T028 [US6] Update `.github/workflows/test-cognito-aws-auth.yaml` hermetic asserts to stop requiring `github.repository_owner == 'vtex'` in reusable-workflow and assert presence-based / setup resolution markers instead

**Checkpoint**: Option D CI security model complete; cognito hermetic suite aligned

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Changelog, constitution-facing PR notes, quickstart validation

- [x] T029 [P] Add Keep a Changelog entries in `CHANGELOG.md` for Added (`dry_run`, `build-and-update` docs/fixtures, `test-reusable-workflow`) and Changed (empty `aws_credential_type` semantics)
- [x] T030 [P] Align `build-and-update/README.md` input/secret tables with final `.github/workflows/reusable-workflow.yaml` metadata (alphabetized; no missing `dry_run` / SSM / cognito fields)
- [x] T031 Run validation scenarios from `specs/002-build-and-update/quickstart.md` (local file checks + confirm test workflow shape); fix any gaps found
- [x] T032 Draft PR blast-radius notes (credential default change, `dry_run` default off, callable path unchanged, fork-safe probes) for the implement PR description

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Setup — **BLOCKS** all user stories
- **US1 (Phase 3)**: After Foundational — MVP docs
- **US2 (Phase 4)**: After US1 docs exist (note lives in package README)
- **US3 (Phase 5)**: After Foundational — can proceed in parallel with US1/US2 if staffed (touches workflow YAML heavily; coordinate with US5)
- **US4 (Phase 6)**: Depends on US3 resolution logic
- **US5 (Phase 7)**: After Foundational (`dry_run` input); coordinate with US3/US4 on same workflow file — prefer after US3/US4 to reduce merge conflict
- **US6 (Phase 8)**: Depends on US5 test workflow skeleton (T022)
- **Polish (Phase 9)**: After desired stories complete

### User Story Dependencies

- **US1 (P1)**: After Foundational — no code dependency on other stories
- **US2 (P1)**: After US1 README exists
- **US3 (P1)**: After Foundational — independent of docs stories; same file as US5
- **US4 (P2)**: After US3
- **US5 (P1)**: After Foundational; ideally after US3/US4; creates CI skeleton for US6
- **US6 (P1)**: After US5 `test-reusable-workflow.yaml` exists

### Parallel Opportunities

- T001 and T002 in Setup
- T015, T016, T017 fixture files in parallel
- T029 and T030 in Polish
- US1 docs can proceed while US3 workflow work happens if different owners (README vs YAML)
- US6 jobs T026/T027 can be drafted in parallel after T025 gate exists

---

## Parallel Example: User Story 5 fixtures

```bash
# Launch fixture file creation together:
Task: "Create build-and-update/test/Dockerfile"
Task: "Create build-and-update/test/caller.workflow.yaml"
Task: "Create build-and-update/test/deploy/app/deployment.json"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: US1 docs package + root links
4. **STOP and VALIDATE**: Root → package README discoverability
5. Demo docs MVP if needed

### Incremental Delivery

1. Setup + Foundational
2. US1 + US2 → docs complete, pins unchanged
3. US3 + US4 → credential auto-resolution + clear failures
4. US5 → dry_run + fixtures + CI dry-run gate
5. US6 → trusted AWS allow/deny probes + cognito hermetic fix
6. Polish → changelog + quickstart pass

### Parallel Team Strategy

1. Together: Setup + Foundational
2. Then:
   - Dev A: US1 → US2 (docs)
   - Dev B: US3 → US4 (credential resolution) then join US5 workflow gates
   - Dev C: US5 fixtures early, then US6 after test workflow skeleton

---

## Notes

- [P] = different files, no incomplete-task dependencies
- Spec explicitly requires CI/fixtures — test tasks are included (not optional here)
- Prefer sequential US3 → US4 → US5 on `.github/workflows/reusable-workflow.yaml` to avoid conflict
- Commit after each task or logical group (Conventional Commits)
- Stop at checkpoints to validate independently
- Suggested MVP: US1 only; full value needs US3+US5 for behavior + verification
