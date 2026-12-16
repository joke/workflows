# Tasks

## 1. Confirm the managed repositories

- [ ] 1.1 Confirm that the prek caller PR is merged in each of the 31 managed repositories, and that `prek / prek` passes on `main` there; verify with `gh pr list --repo joke/<name> --head add-prek --state open` returning nothing for each repository
- [ ] 1.2 Confirm that PR joke/workflows#49 is merged and Terraform applied; verify with `gh api repos/joke/workflows/rulesets` showing `prek / prek` in the `main` ruleset of a managed repository

## 2. Sync and archive

- [ ] 2.1 Sync the two delta specs into `openspec/specs/`; verify with `openspec validate --specs` reporting no failures
- [ ] 2.2 Archive the change; verify it appears under `openspec/changes/archive/`
