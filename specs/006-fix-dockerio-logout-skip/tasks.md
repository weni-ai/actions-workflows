# Tasks: Skip Hub Logout When Registry Is Docker Hub

**Input**: Design documents from `/specs/006-fix-dockerio-logout-skip/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Hermetic greps in test-reusable-workflow.yaml (required by constitution VII / plan)

**Organization**: Tasks grouped by user story

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)

## Phase 1: Setup

**Purpose**: Confirm call sites and Hub host set

- [x] T001 Confirm four Hub-clear sites (reusable build_and_push + merge; lambda build_and_push + merge) and Hub host set `docker.io|index.docker.io|registry-1.docker.io`

---

## Phase 2: Foundational

**Purpose**: Shared condition contract

- [x] T002 Define skip `if:` expressions: reusable uses `steps.decode.outputs.REGISTRY_URL`; lambda uses `secrets.REGISTRY_ECR`; skip when value is in Hub host set

**Checkpoint**: Condition contract ready

---

## Phase 3: User Story 1 - Docker Hub push keeps credentials (Priority: P1) 🎯 MVP

**Goal**: reusable `build_and_push` skips Hub clear when registry is Docker Hub

**Independent Test**: Step has Hub skip `if:`; adjacency to Buildx retained

- [x] T003 [US1] Gate Hub-clear step in `build_and_push` of `.github/workflows/reusable-workflow.yaml` with non-Hub REGISTRY_URL condition
- [x] T004 [US1] Update hermetic asserts in `.github/workflows/test-reusable-workflow.yaml` to require Hub skip condition on clear steps

**Checkpoint**: US1 done

---

## Phase 4: User Story 2 - Non-Hub still clears + merge parity (Priority: P1)

**Goal**: reusable `merge` uses same condition; non-Hub still clears

**Independent Test**: merge Hub-clear gated identically; ECR path condition evaluates true

- [x] T005 [US2] Gate Hub-clear step in `merge` of `.github/workflows/reusable-workflow.yaml` with the same REGISTRY_URL condition

**Checkpoint**: US2 done

---

## Phase 5: User Story 3 - Lambda workflow (Priority: P2)

**Goal**: lambda Buildx Hub-clear sites share conditional skip

**Independent Test**: Both lambda Hub-clear steps gated on REGISTRY_ECR Hub set

- [x] T006 [P] [US3] Gate both Hub-clear steps in `.github/workflows/build-lambda.yaml` with non-Hub REGISTRY_ECR condition
- [x] T007 [US3] Extend hermetic greps for lambda conditional Hub-clear markers in `.github/workflows/test-reusable-workflow.yaml`

**Checkpoint**: US3 done

---

## Phase 6: Polish

- [x] T008 Verify all four sites gated; run local hermetic grep subset; mark all tasks complete

## Dependencies

- T001 → T002 → T003/T005/T006
- T004 after T003; T007 after T006
- US1 and US2 same file sequential; US3 parallelizable after T002

## Parallel opportunities

- T006 can run in parallel with T003–T005 after T002
