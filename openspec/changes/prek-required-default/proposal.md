# Proposal

## Why

Every managed repository now requires the check `prek / prek`, so that its hooks run on each pull request. The specs still say that no group requires a hook check, and that a metadata-only repository requires no checks. Both statements are now wrong, and the specs need to match the configuration.

## What Changes

- Every managed repository requires `prek / prek`, in addition to the checks of its group. Metadata-only repositories require `prek / prek` and nothing else.
- The `workflows` repository is the exception: it runs the prek workflow itself, so its check is `prek`.
- The prek workflow's scenarios state which check name each repository reports: `prek / prek` when a repository calls the workflow, and `prek` in this repository.

## Capabilities

### New Capabilities

None.

### Modified Capabilities
- `repository-settings`: the required checks of every group include `prek / prek`, and the `workflows` repository requires `prek`.
- `prek-workflow`: the check name depends on whether the workflow runs in this repository or is called from another one.

## Impact

- `terraform/repos.tf`: adds `prek / prek` to every repository except `workflows` (PR joke/workflows#49).
- The 31 managed repositories with a `prek` caller workflow must merge before PR #49 applies, or their merges block on a check they have not yet run.
- No workflow file changes.
