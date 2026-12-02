# Quickstart validation: Build and Update Workflow Package

**Feature**: `002-build-and-update`  
**Contracts**: [reusable-workflow-package.md](./contracts/reusable-workflow-package.md), [test-reusable-workflow.md](./contracts/test-reusable-workflow.md)  
**Data model**: [data-model.md](./data-model.md)

## Prerequisites

- Checkout on branch `002-build-and-update` (or PR from it)
- **Hermetic + dry-run**: no AWS secrets required
- **Trusted AWS probes** (optional): repository secrets with `ROLE_ARN` (and documented deny-target parameter); `id-token: write` on probe jobs; same-repo PR / default-branch push / `workflow_dispatch` only

## 1. Local file / docs sanity (no AWS)

```bash
test -f build-and-update/README.md
test -f build-and-update/test/Dockerfile
test -f build-and-update/test/caller.workflow.yaml
test -f build-and-update/test/deploy/app/production/deployment.json
test -f build-and-update/test/deploy/app/production/kustomization.yaml

rg -n 'build-and-update' README.md
rg -n 'dry_run:' .github/workflows/reusable-workflow.yaml
rg -n 'repository_owner == .vtex.' .github/workflows/reusable-workflow.yaml || true
# Expect: no owner-based empty aws_credential_type default remains
```

**Expected**: Package README and fixtures exist; root links to package; `dry_run` declared; org-owner credential default removed.

## 2. Hermetic + dry-run CI (always)

Push or open a PR so `.github/workflows/test-reusable-workflow.yaml` runs.

**Expected**:
- Hermetic job passes (docs, fixtures, contract greps)
- Dry-run job calls reusable workflow with `dry_run=true`, builds from fixtures, shows local deployment file changes (summary/artifact)
- No image pushed to a registry; no git commit/push to a deploy repo
- Job succeeds **without** `ROLE_ARN` when secrets are absent

## 3. Credential auto-resolution checks

Covered by hermetic asserts and/or dry-run setup logs:

| Case | Expected effective type |
|------|-------------------------|
| Empty input + ROLE_ARN only | `role` |
| Empty input + ROLE_ARN + Cognito pool | `cognito` |
| Explicit `role` / `cognito` | That value |
| Invalid explicit value | Fail with clear message |

**Expected**: No dependence on `github.repository_owner`.

## 4. Trusted AWS allow + deny probes (optional)

On a trusted event with secrets present, re-run via `workflow_dispatch` or push to default branch.

**Expected**:
- Allow probe succeeds (non-mutating)
- Deny probe observes AccessDenied; if access is granted, CI **fails**
- Fork PR never authenticates probe jobs
- Missing secrets → probes skip; hermetic + dry-run still gate the PR

## 5. Consumer regression (dry_run off)

Call reusable workflow as today without `dry_run` (or `dry_run` empty).

**Expected**: Push/deploy side effects unchanged aside from empty-`aws_credential_type` semantics documented in the package README / changelog.

## 6. Cognito hermetic suite still green

Confirm `.github/workflows/test-cognito-aws-auth.yaml` hermetic job was updated and passes after removal of org-owner default.

## Blast radius (for PR description)

- Docs move to `build-and-update/`; root README becomes index
- New `dry_run` input (default off)
- Empty `aws_credential_type` resolution change
- New CI workflow; cognito hermetic grep updates
- Callable path `.github/workflows/reusable-workflow.yaml` unchanged
