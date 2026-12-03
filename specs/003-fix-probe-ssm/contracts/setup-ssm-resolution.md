# Contract: Setup secret-store resolution (need-gate + soft-fail)

**Path**: `.github/workflows/reusable-workflow.yaml` — setup job “Set outputs” (and any sibling resolution that still calls SSM for the same bindings)  
**Docs**: `build-and-update/README.md`  
**Related**: [data-model.md](../data-model.md) `SecretStoreBinding`, `RegistryLoginPath`

## SSM call-site inventory (implement)

| Site | Job / step | Binding |
|------|------------|---------|
| Setup “Set outputs” | `setup` | encode_secret, vcs_token, registry_username, registry_password, registry_url (via `ssm_get_soft`) |
| Encode-only “Set outputs” | `build_and_push`, `merge`, `deploy` | encode_secret only (via `ssm_get_soft`) |

## Precedence (per value)

1. Explicit workflow input (when applicable)
2. Explicit GitHub Actions secret override
3. Need-gated SSM `get-parameter --with-decryption` using the corresponding `aws_ssm_*` path input
4. Empty (after soft-fail or no source)

Explicit override **suppresses** SSM fetch for that value.

## Need-gate (equivalent non-dry-run)

SSM fetch is allowed only when **all** are true:

- Value is **needed** for the equivalent non-dry-run path
- Override (input/secret) is empty
- `aws_ssm_*` path input is non-empty
- `ROLE_ARN` is available for AWS API calls

| Binding | Needed when |
|---------|-------------|
| Encode secret | Setup encode path runs (current setup always encodes sensitive outputs when producing them) |
| VCS token | Deploy/checkout would need a token |
| Registry username | Username/password registry login would apply |
| Registry password | Username/password registry login would apply |
| Registry URL | Image URL needs a registry host and no `image_registry_url` / `REGISTRY_ECR` |

**Username/password login applies when** any of the following would produce a non-empty username: `image_registry_username`, `secrets.REGISTRY_USERNAME`, or non-empty `aws_ssm_registry_username`.

**Role-based registry login** (ROLE_ARN present, username empty): registry password is **not** needed → **zero** SSM calls to `aws_ssm_registry_password` (including default `/cloud/registry/PASSWORD`).

**Dry-run**: Need assessment identical to non-dry-run; skipping login/push steps does not by itself clear needs.

## Defaults (unchanged)

| Input | Default |
|-------|---------|
| `aws_ssm_registry_password` | `/cloud/registry/PASSWORD` |
| `aws_ssm_registry_url` | `/cloud/registry/URL` |
| `aws_ssm_registry_username` | `""` (empty = never SSM-fetch username) |
| `aws_ssm_vcs_token` | `/cloud/github/TOKEN` |
| `aws_ssm_encode_secret` | `/cloud/encode-secret` |

Empty path ⇒ do not fetch (not “fetch empty name”).

## Soft-fail semantics

When a need-gated SSM read is attempted and fails:

| Behavior | Required |
|----------|----------|
| `resolved_value` | Empty string |
| Job result from setup step | Must not fail solely due to this read |
| Log | Warning (or equivalent) with parameter **name** + reason class only |
| Reason classes | `AccessDenied`, `ParameterNotFound`, `other` |
| Forbidden in logs | Secret values, decrypted payloads, full credential material |

## Hermetic markers

`test-reusable-workflow.yaml` `hermetic-contract` MUST assert stable markers in `reusable-workflow.yaml`, for example:

- Need-gate comment or unique string (e.g. `ssm need-gate`)
- Soft-fail comment or unique string (e.g. `SSM soft-fail`)
- Password fetch gated on username/password login applicability (grepable condition or comment)

## Public docs

`build-and-update/README.md` MUST state:

- Defaults retained for SSM path inputs
- Fetch only when needed (with password tied to username/password login)
- Needed-read failure → empty + logged error + continue
- Cross-link or short note that CI AWS probes follow reusable credential mode (Cognito vs role)
