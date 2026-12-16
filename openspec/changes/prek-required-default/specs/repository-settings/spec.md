## MODIFIED Requirements

### Requirement: Required checks come from the repository's group
A repository SHALL require the check `prek / prek` and the status checks of its group: Gradle libraries require `Semantic PR` and `build / build`; zim modules require `Semantic PR` and `DCO`; metadata-only repositories require no checks beyond `prek / prek`. The `workflows` repository SHALL require `prek` in place of `prek / prek`, because it runs the prek workflow itself.

#### Scenario: Gradle library
- **WHEN** a Gradle library's pull request is checked
- **THEN** the merge is blocked until `prek / prek`, `Semantic PR` and `build / build` pass

#### Scenario: Metadata-only repository
- **WHEN** a metadata-only repository's pull request is checked
- **THEN** the merge is blocked until `prek / prek` passes, and no other check is required

#### Scenario: workflows repository
- **WHEN** a pull request to the `workflows` repository is checked
- **THEN** the merge is blocked until `prek` passes, and `prek / prek` is not required
