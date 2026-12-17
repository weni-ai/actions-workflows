# Data Model: Hub Clear Conditional

## Entities

### Resolved target registry

- **Meaning**: Hostname/URL used for image login and push for the job.
- **Sources**:
  - reusable workflow: `steps.decode.outputs.REGISTRY_URL`
  - lambda workflow: `secrets.REGISTRY_ECR`
- **Hub set (skip clear)**: `docker.io`, `index.docker.io`, `registry-1.docker.io`
- **Non-Hub (run clear)**: any other value, including empty and ECR hostnames

### Hub credential clear step

- **Name**: `Clear Docker Hub credentials`
- **Action when run**: `docker logout || true`
- **Placement**: Immediately before each `docker/setup-buildx-action`
- **Lifecycle**: Skipped for Hub set; executed for non-Hub

### Registry login

- **Hub path**: username/password login to Docker Hub before Buildx; must survive when clear is skipped
- **Non-Hub path**: ECR/role or username/password to target registry; Hub logout must not remove that login
