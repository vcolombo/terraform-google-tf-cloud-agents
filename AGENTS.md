# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, etc.) when working with code in this repository. `CLAUDE.md` is a symlink to this file.

## What this repo is

A [Cloud Foundation Toolkit (CFT)](https://github.com/GoogleCloudPlatform/cloud-foundation-toolkit) Terraform module collection that deploys self-hosted **Terraform Cloud (TFC) agents** on Google Cloud. There is **no root module** — the repository is a set of independent submodules under `modules/`, each published separately to the Terraform Registry.

The four submodules (each self-contained with `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`):

- **`tfc-agent-gke`** — agents as a Kubernetes Deployment on GKE (with a HorizontalPodAutoscaler); agent config injected via a `kubernetes_secret`.
- **`tfc-agent-mig-vm`** — agents on a Managed Instance Group of VMs; agent config stored in Secret Manager and read by a `scripts/startup.sh` bootstrap. Uses the `google-beta` provider for Secret Manager.
- **`tfc-agent-mig-container-vm`** — agents on a MIG using Container-Optimized OS / Container VMs.
- **`tfc-oidc`** — Workload Identity Federation pool + provider for TFC [Dynamic Credentials](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/dynamic-provider-credentials/gcp-configuration) (no long-lived keys).

`examples/<name>/` are deployable reference configurations that consume the submodules. Each example has a matching integration test at `test/integration/<name>/`. Tests exercise the *examples*, which transitively validates the submodules.

## Common conventions

- **README Inputs/Outputs tables are auto-generated** from each module's `variables.tf`/`outputs.tf`. Never hand-edit them. After changing any variable or output, run `make generate_docs`.
- **Optional-resource pattern:** booleans like `create_network` / `create_service_account` gate resources via `count`, with a `locals` block selecting the created resource `[0]` or a passed-in name/email. Follow this pattern when adding optional infrastructure.
- **Provider version pins** live in each module's `versions.tf`, along with a `provider_meta "google" { module_name = "...:<module>/vX.Y.Z" }` block used for usage telemetry — bump its version on releases.
- **Conventional Commits are enforced** (commitlint in CI). Releases and `CHANGELOG.md` are automated by release-please (`bumpMinorPreMajor: true` — pre-1.0, breaking changes bump the minor).
- `CODEOWNERS`, `Makefile` header, and `.github/` workflows are generated from the CFT upstream template — prefer contributing changes upstream rather than editing them locally.

## Build, test, lint

All tooling runs inside the pinned `gcr.io/cloud-foundation-cicd/cft/developer-tools` image (version set by `DOCKER_TAG_VERSION_DEVELOPER_TOOLS` in the `Makefile`) — you generally don't run terraform/kitchen/go directly on the host.

- `make docker_test_lint` — run all linters/formatters (terraform fmt, tflint, shellcheck, hadolint, etc.). This is what CI's `lint` job runs.
- `make generate_docs` — regenerate README Inputs/Outputs tables. Required whenever a module interface changes.
- `make docker_run` — drop into an interactive shell in the dev-tools container.

Integration tests use the CFT [blueprint-test](https://github.com/GoogleCloudPlatform/cloud-foundation-toolkit/tree/master/infra/blueprint-test) Go framework. `test/integration/discover_test.go` auto-discovers every example. Tests run against a real GCP project and TFC org, so they require credentials and are normally run in CI, not locally.

Test lifecycle (set `SERVICE_ACCOUNT_JSON`, `TF_VAR_org_id`, `TF_VAR_folder_id`, `TF_VAR_billing_account` first — see `CONTRIBUTING.md`):

- `make docker_test_prepare` — create the isolated test project (`test/setup/`).
- `make docker_test_integration` — run all example tests noninteractively.
- `make docker_test_cleanup` — tear down the test project.

Run a single example's test by stage (inside `make docker_run`, or as CI does in `build/int.cloudbuild.yaml`):

```
cft test run TestTfcAgentGkeSimple --stage apply --verbose
cft test run TestTfcAgentGkeSimple --stage verify --verbose
cft test run TestTfcAgentGkeSimple --stage destroy --verbose
```

Test names map to examples in CamelCase: `TestOidcSimple`, `TestTfcAgentGkeSimple`, `TestTfcAgentGkeCustom`, `TestTfcAgentMigVmSimple`, `TestTfcAgentMigContainerVmSimple`, `TestTfcAgentMigVmPacker`.

## CI

- **`.github/workflows/lint.yaml`** — lint + commitlint on every PR.
- **`build/int.cloudbuild.yaml`** — Cloud Build integration pipeline. For each example it runs `apply` → `verify` → `destroy`. The `gke-custom` example additionally builds and pushes a custom agent image (`examples/tfc-agent-gke-custom/Dockerfile`) to Artifact Registry before applying. A TFC API token is injected as the `TFE_TOKEN` secret.
