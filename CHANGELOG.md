# changelog

[![Keep a Changelog](https://img.shields.io/badge/Keep%20a%20Changelog-1.0.0-informational)](https://keepachangelog.com/en/1.0.0/)
[![Semantic Versioning](https://img.shields.io/badge/Semantic%20Versioning-2.0.0-informational)](https://semver.org/spec/v2.0.0.html)
![clq validated](https://img.shields.io/badge/clq-validated-success)

Keep the newest entry at top, format date according to ISO 8601: `YYYY-MM-DD`.

Categories, defined in [changemap.json](.github/clq/changemap.json):

- *major* release trigger:
  - `Changed` for changes in existing functionality.
  - `Removed` for now removed features.
- *minor* release trigger:
  - `Added` for new features.
  - `Deprecated` for soon-to-be removed features.
- *bugfix* release trigger:
  - `Fixed` for any bugfixes.
  - `Security` in case of vulnerabilities.

## [1.9.1] - 2026-12-04

### Fixed

- 1.9.0 accidentally reverted `Arda-cards/qualify-build-action` to v1. This reverts it to v2.

## [1.9.0] - 2026-12-04 [YANKED]

### Added

- Optional input `docker_hub_mirror` adds support for pulling images through a mirror.
  The value passes to gradle as the environment variable `DOCKER_HUB_MIRROR`
  and to TestContainers as `TESTCONTAINERS_HUB_IMAGE_NAME_PREFIX`

## [1.8.0] - 2026-12-01

### Added

- Output the `tag` if one was set.

## [1.7.0] - 2026-11-05

### Added

- Upload JUnit test reports to Codecov

### Fixed

- Bump `super-linter/super-linter` from 8 to 9

## [1.6.1] - 2026-09-13

### Fixed

- In a multi-project build where the main chart includes subcharts from published repositories,
  the check for the existence of a chart to publish was too broad.

## [1.6.0] - 2026-08-25

### Added

- `feature_marker` and `derive_feature_marker` pass through to qualify-build-action, so a
  repository whose merge queue batches several changelog entries can state the marker for
  the ref instead of having one derived from a directory that then holds more than one
  entry. Repositories that set neither are unaffected.
- `kind` is emitted as an output, reporting whether the build published or was a test.
  Callers were gating deployment on `chart_name` being non-empty, which reads an artifact
  name as though it were a decision. A feature build also reports `publish`, so the event
  and ref still distinguish a release from a feature build.

## [1.5.0] - 2026-08-24

### Added

- Optionally upload kover result to Codecov

## [1.4.1] - 2026-08-19

### Fixed

- Extract the Gradle toolchain setup into a separate action.
- Invoke publish in 2nd call to gradle to prevent failing test to leave artifacts published that aren't valid.
- Change super-linter configuration to select desired linters.

## [1.4.0] - 2026-08-07

### Added

- Pull-request upkeep follows `accounts` onto `pull-request-setup-action@v2`, dropping the
  `project_title` and `iteration_field_name` inputs. The GitHub "Product Roadmap" project they
  reference is obsolete — tracking moved to Linear — so the step failed looking for a project that no
  longer exists.
- Two inputs passed straight through to `qualify-build-action`, both with the same defaults it uses, so
  no consumer changes: `validate_against_base`, which a repository composing its changelog after merge
  sets to `false` because its pull requests introduce no new version; and `changelog_dir`, naming the
  directory whose file may carry a `feature-build:` marker. A repository reaches this action rather than
  `qualify-build-action` directly, so without the passthrough neither input is usable.

## [1.3.9] - 2026-06-29

### Fixed

- In a gradle build pipeline, `build` is required, not `validate-release`.

## [1.3.8] - 2026-06-24

### Fixed

- Bump `actions/checkout` from 6 to 7
- Use shared logic from `Arda-cards/qualify-build-action` 2.

## [1.3.7] - 2026-05-01

### Fixed

- Restore the contract: calls gradle with `TOKEN` and `USERNAME` environment variables.
- Yank 1.3.6
- Do not hardcode the registries hostname, derive them from the configured environment variables.

## [1.3.6] - 2026-04-06 [YANKED]

### Fixed

- Auto-reformatting `action.yaml` broke its syntax; fix it.
- Yank 1.3.5

## [1.3.5] - 2026-04-04 [YANKED]

### Fixed

- Bump `actions/checkout` from 5 to 6
- Bump `azure/setup-helm` from 4 to 5
- Bump `gradle/actions` from 5 to 6
- Bump `actions/upload-artifact` from 5 to 7
- `pull_request_upkeep.yml` uses GitHub variable to identify the project.
- Protected branches allow only release versions.
- Inline the `gradle-build-action` to avoid the overhead of an extra checkout and of maintaining a separate repository for it.
- Support Docker images built with Jib and those built with a Dockerfile.

## [1.3.4] - 2025-11-19

### Fixed

- Rely on the branch protection rules for the project build.
- Action considers `main` and `main_*` as release branches.
- Bump `actions/upload-artifact` from 4 to 5
- `make lint` calls `clq` and `super-linter` to get better error reporting.

## [1.3.3] - 2025-10-24

### Fixed

- Bump `actions/checkout` from 4 to 5
- Bump `actions/setup-java` from 4 to 5
- Bump `gradle/actions` from 4 to 5
- Bump `super-linter/super-linter` from 7 to 8
- Protected branches allow both release and prerelease versions.

## [1.3.2] - 2025-10-01

### Fixed

- Failed to read the helm version
- Automatically annotate new pull-requests with the *assignee*, the *project*, the *iteration* and the *status*.
  It is an asynchronous event-based process that might take a minute or two to complete.
- Best to set up gradle before using it to read the module name

## [1.3.1] - 2025-05-09

### Fixed

- Release *only* when pushing to the default branch

## [1.3.0] - 2025-05-08

### Added

- When publishing from a feature branch, appends the job/run/attempt identifiers to the version to ensure unique artifacts.
- Create a release after tagging.

## [1.2.1] - 2025-05-06

### Fixed

- Fail pull-request build when its changelog's version has been published already.

## [1.2.0] - 2025-04-18

### Added

- When the gradle build fails, attach all the reports to the
  [workflow artifacts](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow)

## [1.1.0] - 2025-03-31

### Added

- Reads the JVM version and vendor from the gradle daemon configuration, defaulting to `corretto 21`.
- Emits the module name. By convention, the module name of a gradle module is the name of the root project, which should also be the repository name

## [1.0.3] - 2025-03-04

### Fixed

- The untag script was not closing the if statement
- Use the tag comment to map a tag to a workflow run

## [1.0.2] - 2025-03-04

### Fixed

- Previous refactoring lost a space

## [1.0.1] - 2025-03-04

### Fixed

- Git requires a message when tagging
- Bad multi-line test in Bash

## [1.0.0] - 2025-03-04

### Added

- Extracted from common-module
