## MODIFIED Requirements

### Requirement: Hooks run on every pull request and push to main
The prek workflow SHALL run the repository's hooks against all files on every pull request and every push to `main`. Its job SHALL be named `prek`. When a repository calls the workflow from a job named `prek`, the check is `prek / prek`. When the workflow runs in the `workflows` repository itself, the check is `prek`.

#### Scenario: Pull request
- **WHEN** a pull request is opened or updated in a repository with a `prek.toml` that calls the workflow
- **THEN** the check `prek / prek` runs the hooks against all files

#### Scenario: Push to main
- **WHEN** a commit is pushed to `main` in a repository with a `prek.toml` that calls the workflow
- **THEN** the check `prek / prek` runs the hooks against all files

#### Scenario: Pull request in the workflows repository
- **WHEN** a pull request is opened or updated in the `workflows` repository
- **THEN** the check `prek` runs the hooks against all files
