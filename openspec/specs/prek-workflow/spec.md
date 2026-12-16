# prek-workflow Specification

## Purpose
Defines the workflow that runs the repository's prek hooks in continuous integration, so that a pull request is checked against the repository's hooks before it can merge.

## Requirements

### Requirement: Hooks run on every pull request and push to main
The prek workflow SHALL run the repository's hooks against all files on every pull request and every push to `main`. Its job SHALL be named `prek`, so the check is `prek / prek`.

#### Scenario: Pull request
- **WHEN** a pull request is opened or updated in a repository with a `prek.toml`
- **THEN** the check `prek / prek` runs the hooks against all files

#### Scenario: Push to main
- **WHEN** a commit is pushed to `main` in a repository with a `prek.toml`
- **THEN** the check `prek / prek` runs the hooks against all files

### Requirement: Every repository declares its hooks in prek.toml
Every repository SHALL declare its hooks in a `prek.toml` at its root. The workflow SHALL run prek unconditionally, so a repository without `prek.toml` SHALL fail the check.

#### Scenario: Repository with prek.toml
- **WHEN** the workflow runs in a repository with a `prek.toml`
- **THEN** prek runs the hooks it declares

#### Scenario: Repository without prek.toml
- **WHEN** the workflow runs in a repository with no `prek.toml`
- **THEN** the check `prek / prek` fails

### Requirement: mise installs the other tools before prek runs
The workflow SHALL install the repository's tools with mise before it runs prek, whether or not the repository declares any. prek SHALL be installed by the prek action at the latest release, not by mise.

#### Scenario: Tools needed by a hook
- **WHEN** a repository declares tools in its mise configuration
- **THEN** mise installs those tools before the hooks run

#### Scenario: prek version
- **WHEN** the workflow installs prek
- **THEN** it installs the latest release through the prek action
