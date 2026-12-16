# Data Model: Fix Buildx Docker Hub Auth Failure

No persistent data store. Ephemeral runner state only:

## Entities

### Docker Hub session (ephemeral)

- **Identity**: Docker config entry for Docker Hub (`docker.io` / `https://index.docker.io/v1/`)
- **Lifecycle**: May exist on GitHub-hosted runners or from prior steps; cleared by `docker logout` before Buildx; not required for ECR push auth
- **Relationships**: Independent of target registry credentials (ECR / username-password registry)

### Buildx builder bootstrap

- **Identity**: Builder created by `docker/setup-buildx-action@v3`
- **Dependency**: Pulls BuildKit image (default `moby/buildkit:buildx-stable-1` from Docker Hub)
- **Invariant**: Bootstrap must not use invalid Hub credentials; failures remain hard job failures
