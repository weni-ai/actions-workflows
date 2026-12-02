# Contract: Package CI workflow `test-reusable-workflow`

**Path**: `.github/workflows/test-reusable-workflow.yaml`  
**Fixtures**: `build-and-update/test/`  
**Triggers**: `push`, `pull_request`, `workflow_dispatch`

## Jobs (logical)

### 1. `hermetic-contract` (always)

**Permissions**: `contents: read` only  

**Must assert** (non-exhaustive):
- `build-and-update/README.md` exists
- Fixture files exist (`Dockerfile`, sample caller YAML, `deployment.json` or equivalent)
- Reusable workflow declares `dry_run:`
- Org-owner ternary for credential default is **absent** (`github.repository_owner == 'vtex'` must not drive empty `aws_credential_type`)
- Setup resolves / documents presence-based credential rules (grep stable step id or comment/marker agreed at implement)
- Root README links to `build-and-update/`

**Failure**: Fails the workflow (blocks merge).

### 2. `dry-run-local` (always)

**Permissions**: `contents: read` (+ whatever the reusable workflow declares for the called run). Credential resolution still requires `ROLE_ARN` (or explicit `aws_credential_type` + role); dry-run skips AWS API calls/pushes but does not invent a credential type.

**Behavior**:
- Calls `.github/workflows/reusable-workflow.yaml` with `dry_run: 'true'` against `build-and-update/test` fixtures (same repository as target)
- Prefer single-arch matrix for speed
- Expects successful local build + observable local patch (summary/artifact)
- Expects **no** registry push and **no** git push

**Failure**: Fails the workflow.

### 3. `aws-allow-probe` / `aws-deny-probe` (conditional)

**When**:
- Trusted event: same-repository `pull_request` OR push to default branch OR `workflow_dispatch`
- AND required secrets present (at least `ROLE_ARN`; deny probe target documented in workflow)
- AND **not** a fork PR

**Permissions**: `contents: read`, `id-token: write` when probing

**Allow probe**: Non-mutating success (e.g. `aws sts get-caller-identity`; optional allowed SSM get).  

**Deny probe**: Attempt known-forbidden SSM parameter/action; **must** observe AccessDenied (or equivalent). Unexpected success → job **failure**.

**When secrets absent** on trusted event: jobs **skip** (workflow still green if hermetic + dry-run passed).  

**Fork PRs**: probes must not obtain AWS credentials.

## Fixture layout contract

```text
build-and-update/test/
├── Dockerfile
├── caller.workflow.yaml      # sample consumer; not necessarily executed as workflow file
└── deploy/
    └── app/
        └── deployment.json   # patch target for kubernetes dry-run
```

Exact nested names may vary slightly at implement if documented in README/quickstart, but the three artifact kinds (Dockerfile, sample caller YAML, deployment patch file) are mandatory.

## Cross-workflow updates

`.github/workflows/test-cognito-aws-auth.yaml` hermetic job MUST be updated so it no longer requires the org-owner default expression in `reusable-workflow.yaml`.
