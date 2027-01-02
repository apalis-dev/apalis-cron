# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- *deps(deps)*: bump thiserror from 2.0.24 to 2.0.27 ([#104](https://github.com/apalis-dev/apalis-cron/pull/104))
## [1.6.0](https://github.com/apalis-dev/apalis-cron/releases/tag/v1.6.0)

- *deps(deps)*: bump thiserror from 2.0.21 to 2.0.22 ([#100](https://github.com/apalis-dev/apalis-cron/pull/100))
## [1.5.0](https://github.com/apalis-dev/apalis-cron/releases/tag/v1.5.0)

- *deps(deps)*: bump tracing from 0.1.44 to 0.1.45 ([#97](https://github.com/apalis-dev/apalis-cron/pull/97))
## [1.4.0](https://github.com/apalis-dev/apalis-cron/releases/tag/v1.4.0)

- *deps(deps)*: bump serde from 1.0.229 to 1.0.230 ([#94](https://github.com/apalis-dev/apalis-cron/pull/94))
## [1.3.0](https://github.com/apalis-dev/apalis-cron/releases/tag/v1.3.0)

- *deps(deps)*: bump apalis-workflow from 1.2.0 to 1.3.0 ([#90](https://github.com/apalis-dev/apalis-cron/pull/90))
- *deps(deps)*: bump apalis from 1.2.0 to 1.3.0 ([#92](https://github.com/apalis-dev/apalis-cron/pull/92))
- *deps(deps)*: bump apalis-file-storage from 1.2.0 to 1.3.0 ([#89](https://github.com/apalis-dev/apalis-cron/pull/89))

## [1.2.0](https://github.com/apalis-dev/apalis-cron/releases/tag/v1.2.0)

- *deps(deps)*: bump apalis-sqlite from 1.0.0 to 1.1.0 ([#83](https://github.com/apalis-dev/apalis-cron/pull/83))

## [1.1.0](https://github.com/apalis-dev/apalis-cron/releases/tag/v1.1.0)

- fix: workaround sqlx sqlite RUSTSEC-2026-0459 ([#79](https://github.com/apalis-dev/apalis-cron/pull/79))
- chore: add auto-release and auto-changelog scripts ([#78](https://github.com/apalis-dev/apalis-cron/pull/78))

## [1.0.0] - 2026-10-12

*bump*: to v1.0.0

## [1.0.0-rc.10] - 2026-10-07

- *bump*: to v1.0.0-rc.10 ([#72](https://github.com/apalis-dev/apalis-cron/pull/72))
- ci(deps): bump actions/stale from 10 to 11 ([#67](https://github.com/apalis-dev/apalis-cron/pull/67))

## [1.0.0-rc.9] - 2026-10-02

- _bump_: to v1.0.0-rc.9 ([#69](https://github.com/apalis-dev/apalis-cron/pull/69))

## [1.0.0-rc.8] - 2026-05-08

- _bump_: to v1.0.0-rc.8 (#51)

## [1.0.0-rc.7] - 2026-04-08

- _deps(deps)_: bump cron from 0.15.0 to 0.16.0 (#46)

## [1.0.0-rc.6] - 2026-02-21

- _bump_: to v1.0.0-rc.6 (#43)

## [1.0.0-rc.4] - 2026-02-21

- _bump_: to v1.0.0-rc.4 (#39)

## [1.0.0-rc.3] - 2026-02-02

- _bump_: to v1.0.0-rc.3 (#36)

## [1.0.0-rc.2] - 2026-01-10

- _deps(deps)_: bump serde_json from 1.0.147 to 1.0.148 (#28)

## [1.0.0-rc.1] - 2025-12-25

- _bump_: to v1.0.0-rc.1 (#62)
- _chore_: streamline workflows (#22)
- _ci(deps)_: bump actions/upload-artifact from 4 to 5 (#23)

### Added

- CI/CD pipelines with GitHub Actions
- Automated publishing to crates.io
- Documentation deployment to GitHub Pages
- Security auditing with cargo-audit
- Dependency management with Dependabot
- Code coverage reporting
- Multi-platform testing (Linux, macOS, Windows)
- Feature matrix testing
- Improve cargo vet

### Changed

### Deprecated

### Removed

### Fixed

### Security

- Added cargo audit and vet

## [1.0.0-beta.2] - 2025-11-16

### Added

- Initial release of apalis-cron
- Cron-based scheduling with standard cron expressions
- Timezone support for job scheduling
- Builder pattern for schedule creation
- English-to-cron translation support
- Serde serialization support
- Integration with apalis ecosystem
- Persistence support for distributed cron jobs
- Extensible middleware support

[Unreleased]: https://github.com/apalis-dev/apalis-cron/compare/v1.0.0-beta.2...HEAD
[1.0.0-alpha.1]: https://github.com/apalis-dev/apalis-cron/releases/tag/v1.0.0-beta.2
