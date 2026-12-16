# Design

## Context

`prek.toml` holds the hook configuration and `.pre-commit-config.yaml` is gone. The `pre-commit.ci` app was removed from GitHub, so no check reports under that name. The existing Gradle workflows in `.github/workflows/` use `actions/checkout@v7` and `jdx/mise-action@v5`. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- Run the hooks in `prek.toml` on every pull request and on every push to `main`.
- Produce the check `prek / prek` so that `workflows` can require it.

**Non-Goals:**
- Migrating other repositories.
- Running `prek autoupdate`. Hook revisions are still updated by hand or by Renovate, as before.

## Decisions

- **Workflow file `prek.yml`, job `prek`.** The check name is `prek / prek` both when the file runs here and when another repository calls it from a job named `prek`. Alternative: a `build.yml`-style caller, which would name the check `build / prek` and differ between repositories.
- **Triggers `pull_request`, `push` to `main` and `workflow_call`.** The first two cover this repository. `workflow_call` lets the other repositories reuse the job later without a second file.
- **mise before prek.** `jdx/mise-action@v5` installs the repository's other tools first. It is gated on `prek.toml` like the rest of the job.
- **prek from the action, `prek-version: latest`.** The action installs prek itself. Alternative: install prek through mise. Rejected because the user chose the action's version, and a pinned mise version would need its own updates.
- **Action pinned to a commit SHA.** `j178/prek-action@ffc18817213fd6a7359ef0c4a8f3bcbc1590bee2 # v3.1.2`, as the action's README recommends for supply-chain safety. Its tag is listed in a comment so the pin can be read.
- **Gate with `hashFiles('prek.toml')` at step level.** Job-level `if:` cannot call `hashFiles`, and a skipped job still satisfies the required check, so a repository without hooks is not blocked.
- **Required check `prek / prek`.** Replaces `pre-commit.ci - pr` in `workflows.yaml` only. The other `terraform/repos/*.yaml` files keep the old name until their migration change.

## Risks / Trade-offs

- **Other repositories have no hook gate.** Their required checks no longer include `pre-commit.ci - pr`, and they do not yet run prek. → Accepted for now; a later change adds a prek job and a `prek / prek` required check to each.
- **`latest` prek can change hook behavior between runs.** → Accepted by the user; the action installs the newest release each run. Hook revisions in `prek.toml` remain pinned.
- **Commit-msg hooks do not run in CI.** `conventional-pre-commit` is a `commit-msg` hook, and `prek run --all-files` does not run it. Commit messages are checked by the Semantic PR check, as before.
- **The `ci` table in `prek.toml` is read by prek only through pre-commit.ci-style autofix.** → It has no effect now that the app is gone. Leave it; removing it is a separate tidy-up.

## Migration Plan

1. Merge this change. The `prek / prek` check runs on the pull request that carries it, and the `workflows` ruleset requires it on the next pull request.
2. Apply Terraform for `workflows`. The required-check list changes in the same apply.
3. Roll back by reverting the commit and re-applying; the old check name must then be restored.

## Open Questions

- None that block this change. Migrating the other repositories is a separate change.
