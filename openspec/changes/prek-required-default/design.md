# Design

## Context

Required checks are declared per repository in `terraform/repos/*.yaml` and passed to the shared module by `terraform/repos.tf`. Each repository calls the reusable prek workflow from a job named `prek`, so GitHub reports its check as `prek / prek`. This repository runs the workflow directly, so its check is `prek`. See proposal.md for the motivation.

## Goals / Non-Goals

**Goals:**
- State in the specs the required checks that Terraform applies.
- Keep the check names of the two kinds of repository distinct, so that neither waits on a name it never reports.

**Non-Goals:**
- Changing the required checks of any group other than the prek check.
- Changing the prek workflow itself.

## Decisions

- **`prek / prek` is added in `repos.tf`, not in each repository's YAML.** A default in one place keeps a new repository from missing the check. Alternative: list `prek / prek` in every YAML file, which would be correct today but drift as repositories are added.
- **`workflows` is excluded from the default and keeps `prek`.** Its own check is `prek`, so `prek / prek` would never report there. Alternative: a caller in `workflows`, which would create a check named `prek / prek` for the repository itself and needlessly duplicate the run.
- **The spec states the exception by name.** Naming the repository keeps the requirement testable against the Terraform.

## Risks / Trade-offs

- **A repository without a `prek` caller blocks its own merges.** → The 31 callers merge before PR #49 applies, as the proposal states.
- **Each new repository must add a caller.** → Accepted for now; the spec's requirement makes the gap visible.

## Migration Plan

1. Merge the 31 caller PRs in the managed repositories.
2. Merge PR #49, so Terraform applies the default check.
3. Roll back by reverting PR #49 and re-applying.

## Open Questions

- None.
