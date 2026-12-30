## 1. Workflow

- [x] 1.1 Add `github.event_name == 'pull_request'` to the `if:` of the `build` job in `.github/workflows/gradle-build.yml`, keeping the release-please and release-commit conditions
- [x] 1.2 Check that the comment above the job still describes the behavior and update it if needed

## 2. Documentation

- [x] 2.1 Update the `gradle-build.yml` row in `README.md` to say the check runs on pull requests only

## 3. Verification

- [x] 3.1 Run `openspec validate gradle-build-pr-only --strict`
- [x] 3.2 Confirm the workflow YAML still parses
- [x] 3.3 Confirm no caller in this repository depends on a main build (none expected)
