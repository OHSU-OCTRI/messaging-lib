# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-15

### Added

- Exception handling for Twilio `ApiException` to provide more context in error message

## [1.0.0] - 2026-11-03

### Dependencies

- Upgrades from Java 17 to Java 21 (CIS-3899)
- Upgrades from Spring Boot 3 to Spring Boot 4 (CIS-3899)

## [0.2.5] - 2026-10-14

### Fixed

- Fix release workflow by bumping central-publishing-maven-plugin from 0.11.0 to 0.12.0 (CIS-3915)

## [0.2.4] - 2026-10-13

**Do not use this version**

> 0.2.4 Release not published due to automation error

### Dependencies

- Bumps central-publishing-maven-plugin from 0.10.0 to 0.11.0 (CIS-3889)

## [0.2.3] - 2026-07-16

### Changed

- Use shared GitHub Actions workflows (CIS-3773)
- Create a test build workflow to handle PRs (CIS-3773)
- Bumps com.twilio.sdk:twilio from 11.3.4 to 12.1.1 (CIS-3739)

## [0.2.2] - 2026-06-11

## [0.2.1] - 2025-12-08

### Changed

- Publish -SNAPSHOT releases to Maven Central. (CIS-3368)

### Fixed

- Fix `NullPointerException` when none of the `octri.messaging.email.*` properties are configured. (CIS-3455)

## [0.2.0] - 2025-10-01

### Added

- README documentation on configurable properties. (CIS-3349)
- README documentation on SMTP and Twilio delivery strategies. (AUTHLIB-162)
- Add configuration property for default email sender address. (CIS-3351)
- Add configuration property for email subject prefix. (CIS-3351)
- Prepend email subject prefix to the subject of outgoing email messages. (CIS-3351)
- **Breaking**: Add a method to the `EmailDeliveryStrategy` interface that sends email using the default sender address. (CIS-3351)

### Fixed

- Use project name to construct Maven Central deployment names. (#3)

## [0.1.0] - 2025-08-12

Initial release of code extracted from OPEN.

### Added

- Add initial implementation extracted from OPEN. (CIS-3204)
- Add Spring Boot auto-configuration. (CIS-3204)

[unreleased]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v0.2.5...v1.0.0
[0.2.5]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/OHSU-OCTRI/messaging-lib/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/OHSU-OCTRI/messaging-lib/compare/d8d68641086e30da918c0bba5926dc49bbafd4a8...v0.1.0
