# Contract: Conditional Docker Hub Credential Clear

## Sites

Every `uses: docker/setup-buildx-action` in:

- `.github/workflows/reusable-workflow.yaml`
- `.github/workflows/build-lambda.yaml`

MUST be immediately preceded (ignoring blank lines/comments) by a step named **Clear Docker Hub credentials**.

## Behavior

That step MUST:

1. Run `docker logout` (may tolerate already-logged-out with `|| true`).
2. Include an `if:` condition that skips the step when the resolved registry is Docker Hub.

### reusable-workflow.yaml

Condition MUST skip when `steps.decode.outputs.REGISTRY_URL` is any of:

- `docker.io`
- `index.docker.io`
- `registry-1.docker.io`

### build-lambda.yaml

Condition MUST skip when `secrets.REGISTRY_ECR` is any of the same Hub host set.

## Tests

`.github/workflows/test-reusable-workflow.yaml` hermetic checks MUST assert:

1. Equal count of Hub-clear steps and Buildx setups (≥2 each file).
2. Adjacency: each Buildx setup is preceded by a Hub-clear step name.
3. Each Hub-clear site includes a non-Hub / Docker Hub skip condition referencing the Hub host set (at least `docker.io`).
