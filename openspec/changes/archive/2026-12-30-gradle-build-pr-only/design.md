# Design

## Context

`.github/workflows/gradle-build.yml` is a reusable `workflow_call` workflow. Its single job `build`
already has an `if:` that skips release-please PRs and release commits. The release jobs in
`gradle-release.yml` do not depend on this job (no `needs:`), so the build result never gates publishing.
See proposal.md - Why.

Branch protection on `main` requires strict up-to-date checks and rebase-only merges, so the tested
PR merge result is what lands on `main`.

## Goals / Non-Goals

**Goals:**
- No `./gradlew check` run on pushes to `main`.
- Pull request checks behave exactly as before.

**Non-Goals:**
- Changing `gradle-release.yml`, the branch protection, or the required check name.
- Changing `prek.yml` or `zsh-test.yml`.

## Decisions

- **Gate inside the shared workflow, not in each caller.** Add `github.event_name == 'pull_request'`
  to the job `if:`. A reusable workflow inherits the caller's event, so every repository gets the change
  when it moves its tag pin, with no edit to its `build.yml`. Alternative: change `on:` in each
  caller's `build.yml`. Rejected: it touches every Gradle repository and keeps the logic in N places.
- **Keep the job, skip it by condition.** A skipped job on push is harmless because the required check
  only applies to pull requests. Alternative: remove the push trigger from callers. Rejected for the
  same reason as above.

## Risks / Trade-offs

- [No test run on main] → Accepted: the PR check tests the merge result under strict policy, and the
  release jobs were never gated on it.
- [A caller relies on a main build for a badge or notification] → Check the callers' `build.yml`
  before release; not verifiable from this repository.
- [Consumers see the change only after moving their tag pin] → Expected; Renovate proposes the pin move.

## Migration Plan

Merge the change, cut a release through release-please, and let Renovate move the callers' tag pins.
Rollback: revert the `if:` line and release a patch.

## Open Questions

None.
