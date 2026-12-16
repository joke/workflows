## MODIFIED Requirements

### Requirement: Required checks come from the repository's group
A repository SHALL require the status checks of its group: Gradle libraries require `Semantic PR` and `build / build`; zim modules require `Semantic PR` and `DCO`; metadata-only repositories require none. No group requires a hook check.

#### Scenario: Gradle library
- **WHEN** a Gradle library's pull request is checked
- **THEN** the merge is blocked until `Semantic PR` and `build / build` pass

#### Scenario: Metadata-only repository
- **WHEN** a metadata-only repository has no required checks declared
- **THEN** its pull requests have no required status checks
