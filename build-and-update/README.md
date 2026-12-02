# Build and update (reusable workflow)

Package docs and dry-run fixtures for the shared **build → push registry → update deploy repo** reusable workflow.

## Callable path

```yaml
uses: weni-ai/actions-workflows/.github/workflows/reusable-workflow.yaml@<immutable-ref>
```

That path remains the consumer entrypoint for compatibility. A future rename/removal of `reusable-workflow.yaml` may happen later; pin an immutable ref in shared environments.

## How it works

1. Caller workflow is triggered (typically on version tags).
2. Multi-arch (or configured) Docker image is built from the given Dockerfile/context.
3. Image is pushed to ECR (or another configured registry) unless `dry_run=true`.
4. Target deploy repository (`kubernetes` or `terraform`) is updated with the new image version unless `dry_run=true`.

## Usage

### infra-weni-lambda (terraform)

```yaml
name: Build, push and deploy

on:
  push:
    tags:
      - '*.*.*-develop'
      - '*.*.*-staging'
      - '*.*.*'

jobs:
  setup:
    runs-on: ubuntu-latest
    outputs:
      repository_name: ${{ steps.setup.outputs.repository_name }}
    steps:
      - name: Setup outputs
        id: setup
        run: |
          {
            echo "repository_name=${GITHUB_REPOSITORY#$GITHUB_REPOSITORY_OWNER/}"
          } | tee -a "${GITHUB_OUTPUT}"

  call-workflow:
    uses: weni-ai/actions-workflows/.github/workflows/reusable-workflow.yaml@main
    needs:
      - setup
    with:
      deploy_type: 'terraform'
      image_repository: 'lambda'
      target_repository: 'weni-ai/infra-weni-lambda'
      target_application: "${{ needs.setup.outputs.repository_name }}"
      image_tag_prefix: "${{ needs.setup.outputs.repository_name }}-"
    secrets: inherit
```

### kubernetes-manifests-*

```yaml
name: Build, push and deploy

on:
  push:
    tags:
      - '*.*.*-develop'
      - '*.*.*-staging'
      - '*.*.*'

jobs:
  setup:
    runs-on: ubuntu-latest
    outputs:
      repository_name: ${{ steps.setup.outputs.repository_name }}
    steps:
      - name: Setup outputs
        id: setup
        run: |
          {
            echo "repository_name=${GITHUB_REPOSITORY#$GITHUB_REPOSITORY_OWNER/}"
          } | tee -a "${GITHUB_OUTPUT}"

  call-workflow:
    uses: weni-ai/actions-workflows/.github/workflows/reusable-workflow.yaml@main
    needs:
      - setup
    with:
      deploy_type: 'kubernetes'
      target_application: "${{ needs.setup.outputs.repository_name }}"
      image_repository: "${{ needs.setup.outputs.repository_name }}"
      target_repository: 'weni-ai/kubernetes-manifests'
    secrets: inherit
```

### Dry-run (local build + patch, no push)

See [`test/caller.workflow.yaml`](./test/caller.workflow.yaml) and CI workflow `.github/workflows/test-reusable-workflow.yaml`.

When `dry_run: 'true'`:

- AWS auth still runs (role/Cognito) so SSM and setup can use real secrets — same fork-PR refuse rules as normal runs.
- Image is built locally (no registry login/push).
- Target files are patched in the runner workspace.
- Changes are written to the job summary and uploaded as an artifact.
- No git commit/push is performed.

Fixtures live under [`test/`](./test/) (`Dockerfile`, sample caller, `deploy/app/production/deployment.json`).

## Inputs

| Name | Type | Description |
|------|------|-------------|
| `aws_cognito_identity_pool_id` | String | Cognito Identity Pool ID; overrides secret/vars when non-empty. Default `""`. |
| `aws_credential_type` | String | AWS auth mode: `role`, `cognito`, or empty. Empty auto-resolves in setup: ROLE_ARN + Cognito pool → `cognito`; ROLE_ARN only → `role`. Invalid values fail. Cognito uses [`cognito-aws-auth`](../cognito-aws-auth/README.md). |
| `aws_region` | String | AWS region. Default `us-east-1`. |
| `aws_role_arn` | String | IAM role ARN to assume; overrides `secrets.ROLE_ARN` when non-empty. |
| `aws_ssm_encode_secret` | String | SSM parameter for encode secret. Default `/cloud/encode-secret`. Fetched only when needed and no input/secret override; empty path disables fetch. Needed-read failure soft-fails to empty with a non-sensitive warning. |
| `aws_ssm_registry_password` | String | SSM parameter for registry password. Default `/cloud/registry/PASSWORD` (path retained). Fetched only when username/password registry login would apply (`image_registry_username`, `REGISTRY_USERNAME`, or non-empty `aws_ssm_registry_username`); skipped for role-based registry login. Soft-fail on needed-read failure. |
| `aws_ssm_registry_url` | String | SSM parameter for registry URL. Default `/cloud/registry/URL`. Fetched only when needed and no `image_registry_url` / `REGISTRY_ECR` override. Soft-fail on needed-read failure. |
| `aws_ssm_registry_username` | String | SSM parameter for registry username. Default `""` (empty = never SSM-fetch username). Soft-fail on needed-read failure. |
| `aws_ssm_vcs_token` | String | SSM parameter for VCS token. Default `/cloud/github/TOKEN`. Fetched only when needed and no `DEVOPS_GITHUB_PERMANENT_TOKEN`. Soft-fail on needed-read failure. |
| `build_args` | String | Extra Docker build-args (e.g. `--build-arg foo=bar`). |
| `build_context` | String | Docker build context directory. Default `.`. |
| `debug` | String | If `true`, enable debug messages. |
| `default_environment` | String | Environment when tag has no suffix. Default `production`. |
| `deploy_type` | String | `kubernetes` or `terraform`. Default `kubernetes`. |
| `dockerfile` | String | Dockerfile path. Default `Dockerfile`. |
| `dry_run` | String | If `true`, still authenticates to AWS (for SSM/setup) and builds/patches locally; does **not** push the image or commit/push git. Default off. Fork PRs still cannot obtain AWS credentials. |
| `image_arch` | String (JSON) | List of `{platform,runner}` build matrix entries. Default arm64+amd64. |
| `image_latest` | String | If `"true"`, also tag latest. Default `"false"`. |
| `image_registry_password` | String | Registry password override. |
| `image_registry_url` | String | Registry URL override. |
| `image_registry_username` | String | Registry username override. |
| `image_repository` | String | **Required.** Image repository name to push. |
| `image_tag_latest_by_environment` | String | If `"true"`, emit `latest-<env>` tags. Default `"false"`. |
| `image_tag_prefix` | String | Prefix for image tags. Default `""`. |
| `image_tag_prefix_onlatest` | String | If `"true"`, apply prefix on latest tags. Default `"false"`. |
| `image_tags` | String | docker/metadata tags. Default `type=ref,event=tag`. |
| `kludge_webapp_secret_enable` | Boolean | Fetch secrets from `webapp-secret` repo. Default `false`. |
| `target_application` | String | Application name(s) to update in the target repo. |
| `target_application_directory_prefix` | String | Directory prefix for the application path. |
| `target_patch_file` | String | File to patch (kubernetes). Default `deployment.json`. |
| `target_patch_key` | String | JSON patch path for image. Default `/spec/template/spec/containers/0/image`. |
| `target_repository` | String | Deploy repository to update (`owner/name`). Empty skips deploy. |
| `target_repository_branch` | String | Branch on target repository. Default `main`. |

## Secrets

| Name | Description |
|------|-------------|
| `COGNITO_IDENTITY_POOL_ID` | Optional Cognito pool id (after input, before `vars.COGNITO_IDENTITY_POOL_ID`). |
| `DEVOPS_GITHUB_PERMANENT_TOKEN` | Optional token to checkout/push `target_repository`. |
| `REGISTRY_ECR` | Registry URL. |
| `REGISTRY_TOKEN` | Optional registry password/token. |
| `REGISTRY_USERNAME` | Optional registry username. |
| `ROLE_ARN` | Preferred IAM role to assume for AWS (ECR/SSM/deploy helpers). |

## Cognito mode

Set `aws_credential_type: cognito`, or leave empty when both ROLE_ARN and a Cognito pool id (input, secret, or `vars.COGNITO_IDENTITY_POOL_ID`) are present. See [`cognito-aws-auth/README.md`](../cognito-aws-auth/README.md).

## Secret-store (SSM) fetch rules

- Defaults for SSM path inputs are unchanged (including `/cloud/registry/PASSWORD`).
- Setup fetches a parameter only when the equivalent non-dry-run path would use it and no explicit input/secret override is set (`dry_run` does not shrink that need set).
- Registry password is not retrieved when username/password registry login would not apply.
- If a needed SSM read fails, the value becomes empty, a warning logs the parameter name and reason class only (`AccessDenied` / `ParameterNotFound` / `other`), and setup continues (secret values are never logged).

## Trusted AWS probes (CI)

`.github/workflows/test-reusable-workflow.yaml` runs allow/deny probes only on trusted events (same-repo PR, default-branch push, `workflow_dispatch`), never on fork PRs:

- Credential mode mirrors this workflow: Cognito when `ROLE_ARN` and Cognito pool (secret or var) are present; otherwise role OIDC when `ROLE_ARN` only.
- Cognito mode requires both ROLE_ARN and pool; if auth fails after the gate passes, the probe job fails (no soft-skip).
- Missing required config → probes skip without failing the suite.
- Deny probe expects AccessDenied / ParameterNotFound on `/cloud/github/FORBIDDEN_PROBE`; unexpected success fails the job.

## Related

- CI: `.github/workflows/test-reusable-workflow.yaml`
- Composite: [`cognito-aws-auth`](../cognito-aws-auth/README.md), [`secret-output`](../secret-output/README.md)

[modeline]: # ( vim: set fenc=utf-8 spell spl=en: )
