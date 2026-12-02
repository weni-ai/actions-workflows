<!--
Sync Impact Report:
- Version change: none → 1.0.0 (first generation from Speckit placeholder scaffold)
- Modified principles: replaced all template placeholders with engineering + cloud synthesis
- Added sections: Project Stack and Layout; Governance (operational rules)
- Removed sections: none (placeholder sections replaced in place)
- Follow-up TODOs:
  - TODO(CONSUMER_PINNING): README examples still reference reusable workflows/actions at @main; align docs and consumer guidance with immutable ref pinning (tag or SHA) for shared environments
  - TODO(CI_GATES): confirm or add formatting/validation/security-scanner jobs for workflow YAML and composite actions before merge
  - TODO(NAMING_TAGS): document the project naming/tag convention for image repositories, target applications, and environment suffixes if not already captured outside README

Provenance:
- Source: weni-ai/vtex-cx-engineering-constitutions (main)
- Domains: cloud
- Project: weni-ai/actions-workflows (reusable GitHub Actions workflows and composite actions for image build, ECR push, and deploy-repo version bumps)
-->

# Actions Workflows Constitution

## Core Principles

### I. Version Control and Review

All code MUST enter the main branch through a pull request. A merge MUST require at least one approved review and a green CI run. Direct pushes to the main branch MUST be blocked via platform branch protection. Pull requests MUST stay below 2,000 changed lines (additions plus deletions), excluding machine-generated artifacts; larger changes MUST be split into smaller, reviewable pull requests (stacked or sequential), each leaving the main branch in a working state.

**Rationale:** Peer review and a protected main branch keep history auditable. Keeping pull requests under 2,000 changed lines preserves review quality and makes regressions easier to isolate and revert.

### II. Security and Secrets

Secrets MUST never be committed to the repository. Secrets MUST be provided by GitHub Actions secrets (or an external secrets manager) and injected at runtime — including `ROLE_ARN`, registry credentials, and `DEVOPS_GITHUB_PERMANENT_TOKEN`. Access MUST follow least privilege by default (prefer OIDC/`id-token` assume-role over long-lived keys). Dependencies and third-party Actions MUST come only from trusted sources and MUST be checked for known vulnerabilities. Workflow logs and step summaries MUST NOT print secret values; when job outputs need to carry sensitive data, callers MUST use the `secret-output` composite action (encode/decode/cleanup) rather than plaintext outputs.

**Rationale:** Leaked credentials and untrusted dependencies are among the most damaging breaches; CI logs and cross-job outputs are common leak paths in Actions repositories.

### III. Observability

Logs MUST be structured where the workflow or action controls formatting, and MUST never contain secrets or sensitive personal data. Failures in reusable workflows and composite actions MUST surface clearly (failed step, non-zero exit, or explicit error message) and MUST NOT be silently swallowed. Debug modes (`debug` / `log_level` inputs) MUST remain opt-in and MUST still redact secrets.

**Rationale:** Structured, privacy-safe telemetry makes pipeline incidents diagnosable without creating new data-exposure risks.

### IV. Code Clarity and Language

All code, identifiers, comments, and technical documentation MUST be written in English; domain-specific terms or acronyms that only carry meaning in their original language MAY remain untranslated. Workflow YAML, shell, Dockerfiles, and action metadata MUST prioritize clarity over brevity or cleverness. Comments MUST explain *why* a non-obvious decision was made and MUST NOT restate *what* the code already expresses. Dead branches and commented-out code MUST NOT be committed.

**Rationale:** A shared language and self-explanatory automation let any engineer across teams read, review, and maintain this repository without hidden context.

### V. Proportional Design

Every change MUST use the simplest design that satisfies the current specification within this repository's established architecture (reusable `workflow_call` workflows under `.github/workflows/`, composite/Docker actions such as `secret-output/`). Abstractions, indirection, or extra inputs/flags MUST NOT be introduced for hypothetical future needs when only a single concrete use case exists. Every encoded decision — default environment, image tag strategy, deploy_type behavior, target patch key — MUST have a single source of truth within this repository.

**Rationale:** Speculative inputs and pass-through wrappers add maintenance cost for every consuming repository without solving a real problem today.

### VI. Contained Changes

A change MUST be limited to the context it was asked to address. Refactoring, renaming, reformatting, or behavior adjustments outside that context MUST NOT ride along; each belongs to its own change. A change that stays within scope MAY still span several atomic commits.

**Rationale:** Out-of-scope edits hide the intended fix, make the diff expensive to read, and turn a revert into a choice between losing the fix and keeping an unrelated regression.

### VII. Verification Integrity

Automated checks and tests MUST verify real behavior and MUST fail when the behavior, contract, or guard they cover regresses. A test MUST NOT mock or bypass the subject it claims to prove. Per-change suites MUST be deterministic and hermetic; suites that intentionally exercise real dependencies MAY reach them only when labeled as such, run in a dedicated stage, and never target production resources. Failing checks MUST NOT be silenced or skipped without an explicit justification recorded in the engineering spec. Workflow and action changes that alter public inputs, outputs, or deploy side effects MUST be covered by the repository's existing validation workflows (for example `test-secret-output.yaml`) or an equivalent check added in the same change.

**Rationale:** A green suite that mocks away the mechanism under test creates false confidence where defects hide — especially dangerous when automation pushes images and mutates deploy repositories.

### VIII. Versioned Contracts

Any change to a public interface of this repository MUST be versioned following SemVer. Public interfaces include reusable workflow `workflow_call` inputs/secrets/outputs, composite action inputs/outputs, and documented consumer contracts in the README. Changes MUST be backward compatible or ship with an announced deprecation path. Silent breaking changes MUST NOT be introduced. Consumers of this repository's workflows and actions MUST pin to an immutable reference (release tag or commit SHA) for shared environments; floating refs such as `@main` MUST NOT be treated as a production contract.

**Rationale:** Downstream application and infrastructure repositories depend on stable automation contracts; explicit versioning and pinning prevent two runs of the "same" workflow from resolving different code.

### IX. Specification Traceability

An engineering spec either derives from a product spec or originates in engineering. Both are regular paths; neither requires a justification, and either may follow the full or the lite cycle.

When the change has a product spec, the engineering spec MUST derive from exactly one approved product spec and MUST reference it through an immutable, pinned version (commit or tag) — a mutable URL or ID alone MUST NOT be used. The product spec MUST exist and be tagged before its engineering spec is created. An engineering spec MUST NOT redefine the "what" it inherits. A technical architecture document SHOULD be produced for non-trivial features; when it exists it MUST be linked from the engineering spec, also pinned by commit/tag, but its absence MUST NOT block the engineering spec.

An engineering spec derived from a product spec MUST open with:

```
## Inheritance from Product Spec
- Product Spec: <title> — <URL>
- Pinned version: <commit/tag>
- Architecture doc: <none | URL + commit/tag>
- Inherited binding decisions: <short list>
- Scope of this spec: <slice implemented by this repo>
- Divergences: <none | link to amendment>
```

An engineering spec without a product spec MUST open with:

```
## Origin Without Product Spec
- Product Spec: none
- Problem: <what is wrong or missing, in one or two sentences>
- Acceptance criteria: <observable outcomes that prove the change is done>
```

**Rationale:** Traceability from intent to automation keeps decisions auditable and lets any change be traced back to the need that justified it.

### X. No Silent Divergence

When a technical need contradicts something inherited from the product spec — scope, success criteria, or a binding decision — the divergence MUST NOT be implemented silently in code. It MUST be raised as an amendment in the product repository and recorded in the `Divergences` field of the engineering spec's inheritance section, linking to that amendment. Once the amendment is approved and produces a new tag, the engineering spec's `Pinned version` MUST be updated to it. A technical difference that contradicts nothing inherited is an implementation decision and MUST live in the engineering spec. This principle applies only to engineering specs derived from a product spec.

**Rationale:** Silent deviation makes intent and implementation drift apart with no audit trail.

### XI. Commit Messages

Commits MUST follow Conventional Commits format: `<type>: <description>`. Allowed types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`. The description MUST be imperative, specific, and no longer than 50 characters. Commits MUST be atomic: one logical change per commit.

**Rationale:** Conventional commits enable automated changelog generation and semantic versioning; atomic commits simplify bisecting, reverting, and reviewing.

### XII. Changelog Maintenance

Public Actions and reusable workflows published from this repository MUST maintain a changelog following Keep a Changelog format. Every user-facing change to workflow/action contracts MUST appear under the appropriate category (Added, Changed, Deprecated, Removed, Fixed, Security). Version bumps MUST follow SemVer.

**Rationale:** A well-maintained changelog communicates impact to consuming repositories and serves as release documentation.

### XIII. Spec Before Infrastructure Automation

No change that alters build, push, registry, or deploy behavior MUST begin without an engineering spec that follows the root specification-traceability rules, or without a golden-path agent run that takes that spec and this constitution as context. Hand-written changes to reusable workflows or deploy-affecting composite actions submitted without a linked spec MUST NOT be accepted in a pull request. Manual edits after an agent generates code are allowed and MUST be called out in the pull request.

**Rationale:** Pipeline changes are hard to reverse across many consuming repositories. Forcing a spec (or a traced agent run) before code keeps every deploy-affecting change auditable from intent to side effects.

### XIV. Repository as Source of Truth

Declared workflows and actions in this repository are the only source of truth for how images are built, tagged, pushed, and how version bumps are applied to target repositories (`infra-weni-lambda`, `kubernetes-manifests*`, and equivalents). A change made only in the cloud console, a one-off local script against shared registries, or an out-of-band edit to a target deploy repository MUST be treated as drift: it MUST be reverted or imported into the declared automation. What is not represented in this repository or its declared target repositories MUST NOT be considered intentional pipeline state.

**Rationale:** Console and ad-hoc edits create deployment paths nobody can reproduce, review, or roll back.

### XV. Pipeline-Only Shared Mutations

Operations that mutate shared environments — pushing images to ECR (or other shared registries), assuming deployment roles, and committing version bumps to target infrastructure or manifests repositories — MUST run only through this project's approved GitHub Actions workflows. Engineers MUST NOT perform those mutations from a personal machine against staging or production. Flags or paths that bypass review or safety outside the pipeline or a declared break-glass path MUST NOT be used.

**Rationale:** Local or ad-hoc applies skip the audit trail and the same credentials and policies every other change uses. Pipeline-only mutation is what makes review of automation changes meaningful.

### XVI. Reviewed Impact Before Merge

Every pull request that changes reusable workflow or action behavior MUST document the expected blast radius (which inputs, environments, image tags, and target repositories are affected). The reviewer MUST confirm that the described impact matches the linked spec. An unexpected destructive or broad side effect (for example unconditional overwrite of production tags, removal of multi-arch builds, or silent change of `deploy_type` semantics) MUST block merge until the spec is updated or the change is corrected. Merging without that review, or with impact that no longer matches the spec, MUST NOT occur.

**Rationale:** The YAML diff is not the change that will hit production — the behavior of consuming pipelines is. Reviewing impact against the spec is the last chance to catch destructive or out-of-scope automation before it executes across the fleet.

### XVII. Reuse and Immutable Pins

Shared reusable workflows and composite actions from this repository MUST be preferred over copy-pasted job definitions in consuming repos. Introducing a one-off duplicate of build/push/deploy logic MUST be justified in the engineering spec. References from consumers, and third-party Actions used inside this repository, MUST be pinned to an immutable version (release tag or commit SHA). References to a mutable branch such as `main` MUST NOT be used as the production contract. Action and workflow dependency pins MUST be kept current through deliberate upgrades, not silent floating resolution.

**Rationale:** Versioned reusable automation concentrates reviewed defaults for build, registry, and deploy. Unpinned Actions make two runs of the same commit able to pull different code, which destroys reproducibility.

### XVIII. Small Reversible Changes

Each pull request MUST keep its blast radius small and reversible, and the engineering spec MUST describe how to roll the change back (revert the workflow/action release pin in consumers, restore previous image tags, or revert the target-repository version bump).

**Rationale:** Pipeline changes affect live deploy state that cannot always be undone by reverting this repository alone. Keeping units small and reversible makes incident response a controlled rollback.

### XIX. Secrets Outside Code, Logs, and State

Secrets MUST NOT appear in workflow YAML, action source, committed variable files, step outputs, or caches in plaintext beyond the controlled encode/decode flow of `secret-output`. Sensitive values MUST be marked and handled as secrets in Actions. State that this automation writes into target repositories MUST be limited to declared version pointers and metadata (for example image tag updates in `deployment.json` or Terraform-driven application directories) — never credentials. This repository MUST NOT store Terraform state; remote state with locking and encryption remains the responsibility of the target infrastructure repositories. Resource adoption and refactoring in those targets MUST use codified `import`/`moved` (or manifest equivalents) rather than undocumented manual edits driven from this pipeline.

**Rationale:** CI definitions, job outputs, and deploy patches are common leak and drift paths. Keeping secrets out of them, and limiting this repo to declared version mutations, keeps collaboration on shared pipelines safe.

### XX. Declared Environments and Metadata

Environments MUST be separated so that they differ by inputs, tags, and target configuration — not by duplicated workflow logic. Image and application naming MUST follow the project's documented conventions (repository name, optional `image_tag_prefix`, environment derived from tag suffixes such as `develop` / `staging` / default `production`). Every public workflow/action input MUST declare type/description in its metadata, and documentation MUST stay aligned with those contracts. Outputs MUST NOT expose secrets. Changes that can destroy or replace production deploy pointers MUST require explicit, reviewed intent.

**Rationale:** Identical logic across environments prevents "works in staging only" drift. Consistent naming and explicit inputs make ownership, cost, and incident response queryable without reading every consumer.

### XXI. Validated Before Merge

Before merge, every change MUST pass the repository's formatting, configuration validation, linting, and security scanning gates in CI that apply to workflow YAML, shell, and Docker-based actions. Findings MUST NOT be silenced without a justification recorded in the engineering spec. Local pre-checks of the same gates SHOULD be run before opening the pull request.

**Rationale:** Validation failures are cheap in CI and expensive after every consumer rebuilds and deploys through a broken reusable workflow.

### XXII. Human Accountability for Agents

An agent MAY draft workflow/action code and pull request text. An agent MUST NOT merge a pull request or trigger a shared-environment mutation without explicit human approval. Final responsibility for merge and for approving production-impacting automation MUST rest with a named engineer.

**Rationale:** Agents accelerate drafting; they do not absorb operational accountability.

### XXIII. Break-Glass with Retroactive Codification

During an active incident, the mandatory change flow MAY be shortened to restore service. The break-glass action MUST be declared in the incident channel with who is acting and what will change. The minimum change required MAY run through an emergency pipeline or, when that is impossible, a controlled out-of-band path. Within 24 hours the actor MUST open a retroactive engineering spec and a pull request that reflects the live change in this repository (and target repos if needed), confirm that no undeclared drift remains, and record the break-glass in the incident post-mortem.

**Rationale:** Incidents need speed, but undocumented emergency pipeline changes become permanent mystery automation. The 24-hour codification window restores the repository as source of truth without blocking the restore itself.

## Project Stack and Layout

This repository is the central GitHub Actions library for Weni/VTEX CX cloud delivery:

- **Reusable workflow:** `.github/workflows/reusable-workflow.yaml` — `workflow_call` entrypoint that builds multi-arch images, pushes to ECR (or configured registry) via OIDC/`ROLE_ARN`, and upgrades image versions in target repositories for `deploy_type` `kubernetes` or `terraform`.
- **Composite/Docker action:** `secret-output/` — encode/decode/cleanup of sensitive cross-job outputs.
- **Validation workflows:** `.github/workflows/test-secret-output.yaml`, `.github/workflows/build-lambda.yaml` (and successors) exercise or support the public contracts.
- **Consumer contract surface:** documented in `README.md`; public inputs include `deploy_type`, `image_*`, `target_*`, `dockerfile` / `build_context` / `build_args`, and secrets such as `ROLE_ARN`, `REGISTRY_ECR`, and optional registry/VCS tokens.

Project-layer rules:

1. New deploy-affecting automation MUST extend the reusable workflow or a versioned composite action rather than adding an undocumented side path.
2. Default AWS region and registry behavior MUST remain explicit via inputs/secrets (`aws_region` defaulting to `us-east-1`, `REGISTRY_ECR`, etc.) with a single source of truth in the workflow definition.
3. Target patch behavior (`target_patch_file`, `target_patch_key`, application directory prefixes) MUST remain backward compatible or versioned when changed.
4. Speckit artifacts live under `.specify/`; features under `specs/`. This constitution MUST NOT be duplicated as a root-level `constitution.md`.

## Governance

This constitution supersedes informal practice for this repository. Amendments MUST be made through a pull request that updates `.specify/memory/constitution.md`, includes a Sync Impact Report (version bump, modified principles, follow-up TODOs), and receives the same review bar as other changes. Semantic versioning of this document: MAJOR for removed or redefined principles, MINOR for new principles or sections, PATCH for clarifications.

All pull requests and reviews MUST verify compliance with applicable principles. Complexity and new workflow inputs MUST be justified against Proportional Design. Plans and implementations under Speckit MUST run a Constitution Check; `/speckit.analyze` treats conflicts with `MUST` rules as CRITICAL.

Use this document as the binding runtime guidance for agents and humans working in `weni-ai/actions-workflows`.

**Version**: 1.0.0 | **Ratified**: 2026-12-02 | **Last Amended**: 2026-12-02
