# Contract: Buildx Hub credential clear

## Invariant

Every `uses: docker/setup-buildx-action@...` step in:

- `.github/workflows/reusable-workflow.yaml`
- `.github/workflows/build-lambda.yaml`

MUST be immediately preceded (ignoring blank lines/comments) by a step named **Clear Docker Hub credentials** that runs `docker logout` (may tolerate already-logged-out state).

## Non-goals

- Does not remove or reorder target registry login steps used for image push.
- Does not change Buildx action major version or driver unless separately specified.
- Does not require Docker Hub authenticated pulls for BuildKit.

## Test markers (hermetic)

Workflow tests SHOULD assert presence of the step name string `Clear Docker Hub credentials` adjacent to each `setup-buildx-action` usage in the files above.
