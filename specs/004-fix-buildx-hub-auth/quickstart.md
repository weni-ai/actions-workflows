# Quickstart: Fix Buildx Docker Hub Auth Failure

## What changed

Before each `Set up Docker Buildx` step in reusable image workflows, a step clears Docker Hub credentials (`docker logout`) so BuildKit can pull anonymously.

## Validate locally (hermetic)

```bash
# After implementation, CI job hermetic-contract should pass.
# Or grep for the marker pair:
rg -n "Clear Docker Hub credentials|setup-buildx-action" .github/workflows/
```

## Validate with a consumer

1. Merge this fix to `main` (or point the consumer at the PR ref).
2. Re-run the failed tag workflow (for example search-concierge `0.2.1` / run `49894763047`).
3. Confirm `Set up Docker Buildx` succeeds on amd64 and arm64, then build/push continues.
