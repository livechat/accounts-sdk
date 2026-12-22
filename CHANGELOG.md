# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.1.1] - 2026-12-22

### Security
- Resolve npm audit vulnerability in cross-spawn transitive dependency — argument injection on Windows via backslashes before a double quote (GHSA-m6qr-m48x-3xhh) (#155)
- Resolve npm audit vulnerability in terser transitive dependency — input sourcemap `sourcesContent` leaks input source code (GHSA-6jpm-p5cq-9q44) (#159)
- Resolve npm audit vulnerabilities in glob, minimatch, ws and semver transitive dev dependencies — glob `AbortSignal` cancellation bypass (GHSA-3g3m-2fjr-6pw4) and missing `ignore` pattern limit (GHSA-qxr8-q827-836c), minimatch globparts amplification DoS (GHSA-g3hv-75wg-m249) and `escape()` mismatch (GHSA-c859-jr93-m5j4), ws memory exhaustion DoS (GHSA-37g9-w4hg-h9qr), node-semver range parsing ReDoS (GHSA-rfgr-cjwv-66j6) (#160)

## [3.1.0] - 2026-11-18

### Added
- Add Node.js 26 (LTS) support; CI now tests against Node 22, 24 and 26 (#151)

### Security
- Resolve npm audit vulnerability in serialize-javascript transitive dependency — XSS via unescaped `</script` at the end of a serialized function body (GHSA-m5mm-p8h7-m29v) (#146)
- Resolve npm audit vulnerability in qs transitive dependency — `qs.stringify` with `arrayFormat: 'comma'` throws an uncaught TypeError (DoS) (GHSA-6pq8-jhm2-2vcw) (#147)
- Resolve npm audit vulnerability in follow-redirects transitive dependency — custom credentials can follow redirects (GHSA-mrwp-f3q8-3g9p) (#149)

## [3.0.5] - 2026-10-22

### Security
- Resolve npm audit vulnerability in handlebars transitive dependency (#135)
- Resolve npm audit vulnerability in follow-redirects transitive dependency (#140)

## [3.0.4] - 2026-10-09

### Security
- Resolve npm audit vulnerabilities in brace-expansion transitive dependency — quadratic-time expansion causing CPU denial of service (GHSA-q2hr-2g5m-vwhr) and denial of service via uncontrolled recursion (GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p) (#133)

## [3.0.3] - 2026-09-08

### Security
- Resolve npm audit vulnerabilities in qs — array-limit bypass via bracket-key comma parsing (GHSA-x5fp-wj9c-mxmx) and denial of service via attacker-controlled isBuffer (GHSA-4mjr-xmp4-gh2g) (#126)
- Resolve npm audit vulnerability in @humanfs/node transitive dependency — recursive copy follows symlinked files (GHSA-p498-v437-472g) (#127)

## [3.0.2] - 2026-08-18

### Fixed
- Remove default UTM values from tracking params — defaults looked like real UTMs and blocked real source attribution (#120)

### Security
- Resolve npm audit vulnerabilities in vendored brace-expansion transitive dependency (GHSA-3jxr-9vmj-r5cp) (#117)
- Resolve npm audit vulnerability in js-yaml transitive dependency — quadratic CPU consumption DoS (GHSA-5p4m-2wfm-xmqj) (#122)

## [3.0.1] - 2026-07-13

### Added
- Add Playwright e2e tests covering the popup and redirect authorization flows (#106)

### Security
- Resolve npm audit vulnerabilities in transitive dependencies (#107)

## [3.0.0] - 2026-04-29

### Added
- Ship TypeScript declaration files (`.d.ts`) in `dist/`; `package.json` now sets `"types": "./dist/index.d.ts"` (#77)
- Export named TypeScript types from the package entry point: `SDKOptions`, `PKCEOptions`, `TransactionOptions`, `TokenFlowResponse`, `CodeFlowResponse`, `AuthorizeResponse`, `AuthError`, `ListenerCallback`, `TransactionData`, `VerifyInput`, `RedirectUriParamsPersisterLike` (#77)

### Changed
- Migrate entire source and test suite from JavaScript to TypeScript (#77)
- Narrow `response_type` option type from `string` to `'token' | 'code'` literal union (#77)
- Replace Babel (`@rollup/plugin-babel`) with `@rollup/plugin-typescript`; replace `babel-jest` with `ts-jest` (#77)
- `pick()` now preserves falsy values (`0`, `false`, `""`, `null`) — only `undefined` properties are dropped

### Fixed
- Fix default options with nested properties being overwritten when merging
- Fix `transaction.generate` passing `undefined` state
- Omit empty string and `null` values from `authorizeURL` query parameters

### Removed
- Remove deprecated `pkce.code_challange_method` option — use `pkce.code_challenge_method` instead

## [2.3.0] - 2026-03-30

### Added
- Add `code_challenge_method` parameter and deprecate `code_challange_method` (typo fix) (#70)
- Add Node 24 support; CI now tests against both Node 22 and Node 24 (#72)

### Changed
- Comprehensive test suite overhaul (#68)
- Update development dependencies (#71)

### Security
- Bump serialize-javascript from 7.0.4 to 7.0.5 (#69)
- Bump picomatch from 2.3.1 to 2.3.2 (#67)

### Documentation
- Move internal docs to `docs/` and add badges to readme (#66)

## [2.2.3] - 2026-03-23

### Security
- Security patch

## [2.2.2] - 2026-03-11

### Changed
- Update dependencies

## [2.2.1] - 2026-03-09

### Changed
- Update dependencies
- Security update (#56)

## [2.2.0] - 2026-02-09

### Changed
- Update dependencies and build tooling (#40)

### Added
- Introduce dependabot and PR template (#30)

### Documentation
- Update release documentation (#29)

## [2.1.3] - 2026-01-26

### Security
- Bump lodash in the npm_and_yarn group across 1 directory (#27)

## [2.1.2] - 2026-01-07

### Security
- Bump qs in the npm_and_yarn group across 1 directory (#25)

## [2.1.1] - 2025-12-16

### Fixed
- Fix random string generation (#23)

### Security
- Bump the npm_and_yarn group across 1 directory with 1 update (#22)

### Documentation
- Update readme with release process description (#21)

## [2.1.0] - 2025-10-16

### Security
- Fix vulnerabilities (#19)

### Added
- Add codeowners (#18)

### Fixed
- Fix return type comments (#12)

## [2.0.10] - 2024-03-01

### Added
- Add organization id to params (#17)

## [2.0.9] - 2024-01-16

### Security
- Patching of critical dependencies (#16)

## [2.0.8] - 2023-09-08

### Fixed
- Fix for v2.0.7 with invalid property access (issue #14)

## [2.0.7] - 2023-08-24

### Fixed
- Query params are unnecessary cleared in redirect-uri when using redirect strategy

## [2.0.6] - 2022-06-22

### Documentation
- Fix typo in readme file

## [2.0.5] - 2022-03-03

### Documentation
- Update example in readme file

## [2.0.4] - 2022-03-03

### Changed
- Switch to custom sjcl build (#10)

### Added
- Support path option

## [2.0.3] - 2021-06-14

### Fixed
- Fixed typo in AccountsSDK export

## [2.0.2] - 2021-04-19

### Fixed
- Fix for variables

### Added
- Add required fields
- Add default verify state
- Post message data validation

## [2.0.0] - 2020-12-28

### Added
- Initial 2.0 release with ITP (Intelligent Tracking Prevention) support
- Request storage access functionality
- ES6 export/import support
- Comprehensive test suite
- Error descriptions

### Changed
- Restored CommonJS build
- Updated build script

### Documentation
- Updated readme with new features and usage

[Unreleased]: https://github.com/livechat/accounts-sdk/compare/v3.1.1...HEAD
[3.1.1]: https://github.com/livechat/accounts-sdk/compare/v3.1.0...v3.1.1
[3.1.0]: https://github.com/livechat/accounts-sdk/compare/v3.0.5...v3.1.0
[3.0.5]: https://github.com/livechat/accounts-sdk/compare/v3.0.4...v3.0.5
[3.0.4]: https://github.com/livechat/accounts-sdk/compare/v3.0.3...v3.0.4
[3.0.3]: https://github.com/livechat/accounts-sdk/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/livechat/accounts-sdk/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/livechat/accounts-sdk/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/livechat/accounts-sdk/compare/v2.3.0...v3.0.0
[2.3.0]: https://github.com/livechat/accounts-sdk/compare/v2.2.3...v2.3.0
[2.2.3]: https://github.com/livechat/accounts-sdk/compare/v2.2.2...v2.2.3
[2.2.2]: https://github.com/livechat/accounts-sdk/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/livechat/accounts-sdk/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/livechat/accounts-sdk/compare/v2.1.3...v2.2.0
[2.1.3]: https://github.com/livechat/accounts-sdk/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/livechat/accounts-sdk/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/livechat/accounts-sdk/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/livechat/accounts-sdk/compare/v2.0.10...v2.1.0
[2.0.10]: https://github.com/livechat/accounts-sdk/compare/v2.0.9...v2.0.10
[2.0.9]: https://github.com/livechat/accounts-sdk/compare/v2.0.8...v2.0.9
[2.0.8]: https://github.com/livechat/accounts-sdk/compare/v2.0.7...v2.0.8
[2.0.7]: https://github.com/livechat/accounts-sdk/compare/v2.0.6...v2.0.7
[2.0.6]: https://github.com/livechat/accounts-sdk/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/livechat/accounts-sdk/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/livechat/accounts-sdk/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/livechat/accounts-sdk/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/livechat/accounts-sdk/compare/2.0...v2.0.2
[2.0.0]: https://github.com/livechat/accounts-sdk/releases/tag/2.0
