# prek-workflow Specification

## Purpose
Defines the workflow that runs the repository's prek hooks in continuous integration, so that a pull request is checked against the repository's hooks before it can merge.

## Requirements

### Requirement: Hooks run on every pull request and push to main
The prek workflow SHALL run the repository's hooks against all files on every pull request and every push to `main`. Its job SHALL be named `prek`, so the check is `prek / prek`.

#### Scenario: Pull request
- **WHEN** a pull request is opened or updated in a repository with a `prek.toml` or a `.pre-commit-config.yaml`
- **THEN** the check `prek / prek` runs the hooks against all files

#### Scenario: Push to main
- **WHEN** a commit is pushed to `main` in a repository with a `prek.toml` or a `.pre-commit-config.yaml`
- **THEN** the check `prek / prek` runs the hooks against all files

### Requirement: Repositories without prek hooks are not blocked
When the repository has neither a `prek.toml` nor a `.pre-commit-config.yaml`, the workflow SHALL skip the mise and prek steps and SHALL still complete its job successfully, so that a required check named `prek / prek` is satisfied.

#### Scenario: Repository without a prek configuration
- **WHEN** the workflow runs in a repository with neither `prek.toml` nor `.pre-commit-config.yaml`
- **THEN** the job completes without installing mise or prek and without running any hook

### Requirement: mise installs the other tools before prek runs
The workflow SHALL install the repository's tools with mise before it runs prek. prek SHALL be installed by the prek action at the latest release, not by mise.

#### Scenario: Tools needed by a hook
- **WHEN** a repository declares tools in its mise configuration and has a `prek.toml` or a `.pre-commit-config.yaml`
- **THEN** mise installs those tools before the hooks run

#### Scenario: prek version
- **WHEN** the workflow installs prek
- **THEN** it installs the latest release through the prek action
