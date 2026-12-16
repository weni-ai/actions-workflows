# Tasks: Fix Buildx Docker Hub Auth Failure

**Input**: Design documents from `/specs/004-fix-buildx-hub-auth/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Hermetic greps in test-reusable-workflow.yaml (required by constitution VII / plan)

**Organization**: Tasks grouped by user story

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)

## Phase 1: Setup

**Purpose**: Confirm call sites

- [x] T001 List all `setup-buildx-action` occurrences in `.github/workflows/reusable-workflow.yaml` and `.github/workflows/build-lambda.yaml`

---

## Phase 2: Foundational

**Purpose**: Shared step contract

- [x] T002 Define the Hub-clear step text: name `Clear Docker Hub credentials`, run `docker logout || true` (tolerate no prior login)

**Checkpoint**: Step contract ready

---

## Phase 3: User Story 1 - Consumer build past Buildx (Priority: P1) 🎯 MVP

**Goal**: `build_and_push` in reusable-workflow clears Hub creds before Buildx

**Independent Test**: Hermetic grep finds Hub-clear immediately before build_and_push Buildx step

- [x] T003 [US1] Insert Hub-clear step before Buildx in `build_and_push` job of `.github/workflows/reusable-workflow.yaml`
- [x] T004 [US1] Add hermetic assert in `.github/workflows/test-reusable-workflow.yaml` for reusable build_and_push Hub-clear + Buildx pairing

**Checkpoint**: US1 done

---

## Phase 4: User Story 2 - Merge job Buildx (Priority: P2)

**Goal**: `merge` job equally protected

**Independent Test**: Hermetic grep covers merge job Buildx site

- [x] T005 [US2] Insert Hub-clear step before Buildx in `merge` job of `.github/workflows/reusable-workflow.yaml`
- [x] T006 [US2] Extend hermetic assert to require two Hub-clear / Buildx pairings in reusable-workflow.yaml

**Checkpoint**: US2 done

---

## Phase 5: User Story 3 - Lambda workflow (Priority: P3)

**Goal**: Lambda Buildx sites share protection

**Independent Test**: Both Buildx sites in build-lambda.yaml preceded by Hub-clear

- [x] T007 [P] [US3] Insert Hub-clear before both Buildx setups in `.github/workflows/build-lambda.yaml`
- [x] T008 [US3] Add hermetic greps for Hub-clear markers in build-lambda.yaml (reuse test-reusable-workflow.yaml or document in same assert block)

**Checkpoint**: US3 done

---

## Phase 6: Polish

- [x] T009 Verify all four Buildx sites have Hub-clear immediately before them; mark all tasks complete

## Dependencies

- US1 → US2 (same file sequential edits OK)
- US3 parallelizable with US1/US2 after T002

## Parallel opportunities

- T007 can run in parallel with T003–T006 after T002
