# Tasks

## 1. Prek workflow

- [x] 1.1 Create `.github/workflows/prek.yml` with triggers `pull_request`, `push` to `main` and `workflow_call`, job `prek`, and `contents: read` permissions; verify `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/prek.yml'))"` succeeds
- [x] 1.2 Add the checkout, the mise step and the prek action steps, each gated on `hashFiles('prek.toml') != ''`, with `prek-version: latest`; verify by reading the file that mise runs before the action and that the action is pinned to a commit SHA

## 2. Required check

- [x] 2.1 Replace `pre-commit.ci - pr` with `prek / prek` in `terraform/repos/workflows.yaml`; verify with `grep -c 'pre-commit.ci' terraform/repos/workflows.yaml` returning 0

## 3. Verification

- [x] 3.1 Run `prek run --all-files` in the repository and verify every hook passes
- [x] 3.2 Run `openspec validate switch-to-prek --strict` and verify it reports no errors
