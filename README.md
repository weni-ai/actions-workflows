# Actions Workflows

Central repository for GitHub Actions workflows and scripts.

# Public Actions Available

## Build and update

Reusable workflow that builds Docker images, pushes them to a registry(ECR or other) and upgrades image versions in target deploy repositories (`kubernetes` or `terraform`).

- **Docs & dry-run fixtures:** [`build-and-update/`](./build-and-update/README.md)
- **Callable path (current):** `.github/workflows/reusable-workflow.yaml`  

```yaml
uses: weni-ai/actions-workflows/.github/workflows/reusable-workflow.yaml@main
```

## Composite actions

- [`cognito-aws-auth`](./cognito-aws-auth/README.md) — Cognito Identity Pool auth for GitHub Actions OIDC
- [`secret-output`](./secret-output/README.md) — encrypt/decode sensitive cross-job outputs

[modeline]: # ( vim: set fenc=utf-8 spell spl=en: )
