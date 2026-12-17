# Quickstart: Conditional Hub Clear

## Change

Gate each **Clear Docker Hub credentials** step so it does not run when the push registry is Docker Hub.

## Verify locally

```bash
rg -n "Clear Docker Hub credentials|setup-buildx-action|docker\.io" \
  .github/workflows/reusable-workflow.yaml \
  .github/workflows/build-lambda.yaml

# Hermetic contract (subset)
bash -lc '
  clear_count=$(grep -c "Clear Docker Hub credentials" .github/workflows/reusable-workflow.yaml)
  buildx_count=$(grep -c "uses: docker/setup-buildx-action" .github/workflows/reusable-workflow.yaml)
  test "$clear_count" -eq "$buildx_count"
'
```

## Consumer expectation

- Hub (`docker.io`) publishes keep login through Buildx/push.
- ECR (and other non-Hub) paths still clear Hub credentials before Buildx.
