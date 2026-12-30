# Proposal

## Why

Every pull request into `main` must pass the `build / build` check, and branch protection requires
strict up-to-date checks with rebase-only merges. The commit that lands on `main` is therefore the
tree that was already built and tested. Running `./gradlew check` again on the push to `main` adds
CI time without adding a gate, because nothing waits for it: the release and snapshot jobs do not
depend on the build job.

## What Changes

- The shared build workflow runs `./gradlew check` only for pull requests. A push to `main` no longer
  runs the build job, so no test run happens on `main`.
- The release and snapshot path is unchanged: release-please, Maven Central publish, and snapshots still run on every push to `main`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `shared-gradle-workflows`: the build check requirement changes so that `./gradlew check` runs for
  pull requests only, not for pushes to `main`.

## Impact

- `.github/workflows/gradle-build.yml`: the job's `if:` condition gains a `pull_request` event check.
- `README.md`: the workflow table row for `gradle-build.yml` may need a note that the check runs on pull requests only.
- Consumers receive the change only when they move their tag pin. Repositories pin the shared workflows to a tag, so no Gradle repository changes behavior until its pin moves to the next release.
- Branch protection and the required check `build / build` are unchanged.
- Out of scope: `prek.yml` and `zsh-test.yml` also have push-to-main behavior, which this change does not touch.
