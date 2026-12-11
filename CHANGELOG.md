# Changelog

All notable changes to this project will be documented in this file.

## [0.5.4] - 2026-12-11
### Details
#### Fixed
- Update vulnerable dependencies by @alex-karpenko in [#53](https://github.com/alex-karpenko/http-dragonfly/pull/53)

## [0.5.3] - 2026-11-26
### Details
#### Added
- Support wildcard patterns in header drop transforms by @alex-karpenko in [#51](https://github.com/alex-karpenko/http-dragonfly/pull/51)

#### Fixed
- Update dependencies to fix known vulneravilities (mostly RustSec advisories) by @alex-karpenko in [#50](https://github.com/alex-karpenko/http-dragonfly/pull/50)
- Log client header read timeouts at debug level by @alex-karpenko in [#52](https://github.com/alex-karpenko/http-dragonfly/pull/52)

## [0.5.2] - 2026-10-22
### Details
#### Fixed
- Update dependencies to fix known vulnerabilities by @alex-karpenko in [#49](https://github.com/alex-karpenko/http-dragonfly/pull/49)

## [0.5.1] - 2026-09-09
### Details
#### Changed
- Update dependencies to fix known vulnerabilities by @alex-karpenko in [#48](https://github.com/alex-karpenko/http-dragonfly/pull/48)

## [0.5.0] - 2026-08-08
### Details
#### Added
- Implement target request signing with AWS SigV4 by @alex-karpenko in [#47](https://github.com/alex-karpenko/http-dragonfly/pull/47)

## [0.4.5] - 2026-07-25
### Details
#### Fixed
- Update dependencies to fix known vulnerabilities by @alex-karpenko in [#46](https://github.com/alex-karpenko/http-dragonfly/pull/46)

## [0.4.4] - 2026-04-25
### Details
#### Fixed
- Update dependencies to fix known vulnerabilities by @alex-karpenko in [#45](https://github.com/alex-karpenko/http-dragonfly/pull/45)

## [0.4.3] - 2026-03-27
### Details
#### Fixed
- Update dependencies to fix known vulnerabilities by @alex-karpenko in [#44](https://github.com/alex-karpenko/http-dragonfly/pull/44)

## [0.4.2] - 2026-03-13
### Details
#### Fixed
- Fix typo in the documentation about log_target_status flag by @alex-karpenko in [#42](https://github.com/alex-karpenko/http-dragonfly/pull/42)
- Update vulnerable dependencies by @alex-karpenko in [#43](https://github.com/alex-karpenko/http-dragonfly/pull/43)

## [0.4.1] - 2026-02-23
### Details
#### Added
- Implement optional logging of the target response status on info level by @alex-karpenko in [#40](https://github.com/alex-karpenko/http-dragonfly/pull/40)

#### Fixed
- Use stable rust toolchain for code coverage tests by @alex-karpenko in [#41](https://github.com/alex-karpenko/http-dragonfly/pull/41)

## [0.4.0] - 2026-02-14
### Details
#### Breaking changes
- Remove leading slashes from CTX_REQUEST_PATH context variable by @alex-karpenko in [#38](https://github.com/alex-karpenko/http-dragonfly/pull/38)
- Implement extended JQ conditional expressions in target config by @alex-karpenko in [#39](https://github.com/alex-karpenko/http-dragonfly/pull/39)

#### Added

#### Changed
- Update dependencies by @alex-karpenko in [#34](https://github.com/alex-karpenko/http-dragonfly/pull/34)
- Update dependencies by @alex-karpenko in [#36](https://github.com/alex-karpenko/http-dragonfly/pull/36)

#### Fixed
- Fix typos in the documentation by @alex-karpenko in [#35](https://github.com/alex-karpenko/http-dragonfly/pull/35)
- Improve health checks handling by @alex-karpenko in [#37](https://github.com/alex-karpenko/http-dragonfly/pull/37)

#### Removed

## [0.3.9] - 2025-12-27
### Details
#### Fixed
- Maintenance release to fix outdted dependencies by @alex-karpenko in [#33](https://github.com/alex-karpenko/http-dragonfly/pull/33)

## [0.3.8] - 2025-09-10
### Details
#### Changed
- Maintenance release to update vulnarable dependencies by @alex-karpenko in [#32](https://github.com/alex-karpenko/http-dragonfly/pull/32)

#### Fixed
- Fix lint warnings by @alex-karpenko in [#30](https://github.com/alex-karpenko/http-dragonfly/pull/30)
- Fix lint warnings by @alex-karpenko in [#31](https://github.com/alex-karpenko/http-dragonfly/pull/31)

## [0.3.7] - 2025-04-12
### Details
#### Changed
- Use io::Error::other insteand of ::new in some tests by @alex-karpenko in [#28](https://github.com/alex-karpenko/http-dragonfly/pull/28)

#### Fixed
- Update dependencies to fix security findings by @alex-karpenko in [#29](https://github.com/alex-karpenko/http-dragonfly/pull/29)

## [0.3.6] - 2025-03-08
### Details
#### Fixed
- Update dependencies to fix security findings by @alex-karpenko in [#27](https://github.com/alex-karpenko/http-dragonfly/pull/27)

## [0.3.5] - 2025-02-07
### Details
#### Fixed
- Bump EmbarkStudios/cargo-deny-action to v2 by @alex-karpenko in [#24](https://github.com/alex-karpenko/http-dragonfly/pull/24)
- Update dependencies to vix security findings by @alex-karpenko in [#25](https://github.com/alex-karpenko/http-dragonfly/pull/25)

## [0.3.4] - 2025-01-24
### Details
#### Changed
- Maintenance release to update dependencies by @alex-karpenko in [#23](https://github.com/alex-karpenko/http-dragonfly/pull/23)

## [0.3.3] - 2024-11-28
### Details
#### Fixed
- Update vulnerable dependencies by @alex-karpenko in [#22](https://github.com/alex-karpenko/http-dragonfly/pull/22)

## [0.3.2] - 2024-10-22
### Details
#### Changed
- Refactor to use std::sync::OnceLock instead of once_cell::sync::OnceCell by @alex-karpenko in [#19](https://github.com/alex-karpenko/http-dragonfly/pull/19)
- Update dependencies by @alex-karpenko in [#21](https://github.com/alex-karpenko/http-dragonfly/pull/21)

#### Fixed
- Fix lint warnings by @alex-karpenko in [#20](https://github.com/alex-karpenko/http-dragonfly/pull/20)

## [0.3.1] - 2024-08-21
### Details
#### Changed
- Refactor to improve error handling by @alex-karpenko in [#18](https://github.com/alex-karpenko/http-dragonfly/pull/18)

## [0.3.0] - 2024-08-20
### Details
#### Added
- Implement TLS config with per-listener/target custom root CA bundle by @alex-karpenko in [#16](https://github.com/alex-karpenko/http-dragonfly/pull/16)

#### Changed
- Improve CI/CD workflows by @alex-karpenko in [#17](https://github.com/alex-karpenko/http-dragonfly/pull/17)

#### Fixed
- Fix errors and typos in the documentation by @alex-karpenko in [#15](https://github.com/alex-karpenko/http-dragonfly/pull/15)

## [0.2.10] - 2024-08-13
### Details
#### Fixed
- Fix broken incoming timeout option by @alex-karpenko in [#14](https://github.com/alex-karpenko/http-dragonfly/pull/14)

## [0.2.9] - 2024-08-10
### Details
#### Changed
- Update hyper to v1 by @alex-karpenko in [#13](https://github.com/alex-karpenko/http-dragonfly/pull/13)

## [0.2.8] - 2024-07-26
### Details
#### Changed
- Update dependencies to fix vulnerabilities by @alex-karpenko in [#12](https://github.com/alex-karpenko/http-dragonfly/pull/12)

## [0.2.7] - 2024-07-19
### Details
#### Fixed
- Update dependencies to fix security findings by @alex-karpenko in [#11](https://github.com/alex-karpenko/http-dragonfly/pull/11)

## [0.2.6] - 2024-07-12
### Details
#### Changed
- Update dependencies by @alex-karpenko in [#10](https://github.com/alex-karpenko/http-dragonfly/pull/10)

## [0.2.5] - 2024-05-18
### Details
#### Changed
- Update dependencies by @alex-karpenko in [#9](https://github.com/alex-karpenko/http-dragonfly/pull/9)

## [0.2.4] - 2024-05-10
### Details
#### Changed
- Update dependencies by @alex-karpenko in [#8](https://github.com/alex-karpenko/http-dragonfly/pull/8)

## [0.2.3] - 2024-04-07
### Details
#### Fixed
- Update vulnerable dependencies by @alex-karpenko in [#7](https://github.com/alex-karpenko/http-dragonfly/pull/7)

## [0.2.2] - 2024-03-30
### Details
#### Fixed
- Update dependencies by @alex-karpenko in [#5](https://github.com/alex-karpenko/http-dragonfly/pull/5)

## [0.2.1] - 2024-03-08
### Details
#### Fixed
- Update dependencies by @alex-karpenko in [#4](https://github.com/alex-karpenko/http-dragonfly/pull/4)

## [0.2.0] - 2024-01-21
### Details
#### Fixed
- Fix errors, dependencies, tests by @alex-karpenko in [#3](https://github.com/alex-karpenko/http-dragonfly/pull/3)

## [0.1.1] - 2023-12-31
### Details
#### Changed
- Improve configs and documentation by @alex-karpenko in [#2](https://github.com/alex-karpenko/http-dragonfly/pull/2)

## [0.1.0] - 2023-12-25
### Details
#### Changed
- First draft implementation by @alex-karpenko in [#1](https://github.com/alex-karpenko/http-dragonfly/pull/1)

## New Contributors
* @alex-karpenko made their first contribution in [#1](https://github.com/alex-karpenko/http-dragonfly/pull/1)

[0.5.4]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.5.3..v0.5.4
[0.5.3]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.5.2..v0.5.3
[0.5.2]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.5.1..v0.5.2
[0.5.1]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.5.0..v0.5.1
[0.5.0]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.4.5..v0.5.0
[0.4.5]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.4.4..v0.4.5
[0.4.4]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.4.3..v0.4.4
[0.4.3]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.4.2..v0.4.3
[0.4.2]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.4.1..v0.4.2
[0.4.1]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.4.0..v0.4.1
[0.4.0]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.9..v0.4.0
[0.3.9]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.8..v0.3.9
[0.3.8]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.7..v0.3.8
[0.3.7]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.6..v0.3.7
[0.3.6]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.5..v0.3.6
[0.3.5]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.4..v0.3.5
[0.3.4]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.3..v0.3.4
[0.3.3]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.2..v0.3.3
[0.3.2]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.1..v0.3.2
[0.3.1]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.3.0..v0.3.1
[0.3.0]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.10..v0.3.0
[0.2.10]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.9..v0.2.10
[0.2.9]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.8..v0.2.9
[0.2.8]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.7..v0.2.8
[0.2.7]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.6..v0.2.7
[0.2.6]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.5..v0.2.6
[0.2.5]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.4..v0.2.5
[0.2.4]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.3..v0.2.4
[0.2.3]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.2..v0.2.3
[0.2.2]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.1..v0.2.2
[0.2.1]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.2.0..v0.2.1
[0.2.0]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.1.1..v0.2.0
[0.1.1]: https://github.com/alex-karpenko/http-dragonfly/compare/v0.1.0..v0.1.1

<!-- generated by git-cliff -->
