# Spec Delta

## MODIFIED Requirements

### Requirement: The build check is named build / build
The shared build workflow SHALL run `./gradlew check` with the repository's mise toolchain only for pull requests, and its job SHALL be named `build`, so the required check is `build / build`. A push to `main` SHALL NOT run the build job.

#### Scenario: Pull request build
- **WHEN** a pull request is opened against a Gradle library
- **THEN** the check `build / build` runs `./gradlew check`

#### Scenario: Push to main
- **WHEN** a commit is pushed to `main` of a Gradle library
- **THEN** the build job does not run and no `./gradlew check` runs on `main`
