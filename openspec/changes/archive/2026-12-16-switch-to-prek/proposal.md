# Proposal

## Why

The pre-commit app has been removed from GitHub, and the hooks already run through prek (`prek.toml`). Nothing in this repository runs the hooks in CI any more, and the required check `pre-commit.ci - pr` in `terraform/repos/workflows.yaml` will never report. Pull requests to this repository would be blocked.

## What Changes

- Add a reusable and pull-request workflow, `.github/workflows/prek.yml`, that runs the hooks in `prek.toml` with mise for the other tools and `j178/prek-action` for prek. The prek version is `latest`, installed by the action and not taken from mise.
- The workflow is skipped when the repository has no `prek.toml`. A skipped job still satisfies a required check.
- Replace the required check `pre-commit.ci - pr` with `prek / prek` in `terraform/repos/workflows.yaml`.
- Update the required-check list of the repository-settings capability so that the Gradle library and zim module groups no longer require `pre-commit.ci - pr`. No group requires a hook check.

Other repositories are out of scope. Their required checks and their `build.yml` callers change in separate changes.

## Capabilities

### New Capabilities
- `prek-workflow`: the workflow that runs the repository's prek hooks in CI, with mise installing the other tools first and skipping when the repository has no `prek.toml`.

### Modified Capabilities
- `repository-settings`: the Gradle library and zim module groups stop requiring `pre-commit.ci - pr` and do not require a prek check.

## Impact

- `.github/workflows/prek.yml` (new).
- `terraform/repos/workflows.yaml`: required check changed. Takes effect when Terraform applies on merge to `main`.
- `openspec/specs/repository-settings/spec.md`: the required-check requirement changes through this change's delta.
- The other managed repositories no longer require `pre-commit.ci - pr` and do not run prek. Their pull requests are not gated on hooks until a later change adds a prek job and required check to each.
