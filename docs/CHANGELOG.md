# Changelog

This project uses a curated changelog to highlight notable changes by release.
Detailed commit history remains available in GitHub.

The format is based on the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) guidelines,
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---
(relnotes-unreleased)=
## [Unreleased]

(unreleased-added)=
### Added

No unreleased additions at this time.

(unreleased-changed)=
### Changed

No unreleased changes at this time.

---
(relnotes-2.1.1)=
## [2.1.1] - 2026-12-03

This patch release raises the minimum `certifi` version to remove compromised root CAs, remediates security
advisories in development dependencies, and adds full support for Python 3.15. There are no public API or behavior
changes.

(relnotes-2.1.1-added)=
### Added

- Added full support for Python 3.15: the `3.15` trove classifier and a widened `requires-python` range
  (`>=3.12,<3.16`) in `pyproject.toml`, a `3.15` runner in the CI test matrix, and updated documentation
  ([#11](https://github.com/jeffshurtliff/pydplus/issues/11)).

(relnotes-2.1.1-changed)=
### Changed

- Updated the minimum `certifi` version to `2026.10.18` (locked at `2026.10.23`) in `pyproject.toml` and
  `requirements.txt` to remediate critical Dependabot alert
  [#41](https://github.com/jeffshurtliff/pydplus/security/dependabot/41) (GHSA-6q48-6c7w-9gw2), which removes emSign
  root CAs whose intermediate CA keys were compromised.
- Added an explicit `setuptools>=84.1.0` floor to the development dependency group (locked at `84.2.1`) to remediate
  low-severity Dependabot alert [#40](https://github.com/jeffshurtliff/pydplus/security/dependabot/40)
  (GHSA-xmj3-9gf7-h52w), a Windows path escape during legacy wheel installation. `setuptools` is pulled in
  transitively by `pbr` (via `bandit`) and is not a runtime dependency.
- Added an explicit `soupsieve>=4.0.0` floor to the development dependency group and `docs/requirements.txt`
  (locked at `4.1.4`, previously `2.9.2`) to remediate Dependabot alerts
  [#42](https://github.com/jeffshurtliff/pydplus/security/dependabot/42)–[#45](https://github.com/jeffshurtliff/pydplus/security/dependabot/45):
  two high-severity issues, a polynomial-time denial of service in the descendant combinator (CVE-2026-126190) and
  an exponential ReDoS in selector compilation (CVE-2026-126191), and two moderate-severity issues, quadratic-time
  matching of the general sibling combinator inside `:has()` (CVE-2026-126192) and uncontrolled recursion in the CSS
  parser via nested pseudo-class selectors (CVE-2026-126193). `soupsieve` is pulled in transitively by
  `beautifulsoup4` (via the Sphinx docs theme) and is not a runtime dependency.
- Refreshed locked transitive dependencies in `poetry.lock` so that prebuilt Python 3.15 wheels are available:
  `cffi` `2.1.1`, `charset-normalizer` `3.5.2`, `coverage` `7.17.2`, and `MarkupSafe` `3.0.4`
  ([#11](https://github.com/jeffshurtliff/pydplus/issues/11)).
- Updated the locked `bandit` development dependency from `1.8.6` to `1.9.4`, which fixes scan errors on Python 3.14
  and newer caused by the removal of the deprecated `ast.Constant.s` attribute
  ([#11](https://github.com/jeffshurtliff/pydplus/issues/11)).
- Raised the `bandit` development dependency constraint from `^1.7.8` to `^1.9.4` in `pyproject.toml` so that
  versions which cannot scan code on Python 3.14 and newer can no longer be resolved
  ([#10](https://github.com/jeffshurtliff/pydplus/issues/10)).
- Added a step to the CI test matrix that runs Bandit on every supported Python version (3.12 through 3.15) and fails
  if Bandit reports analyzer errors, since Bandit exits `0` even when it could not scan any files
  ([#10](https://github.com/jeffshurtliff/pydplus/issues/10)).

---
(relnotes-2.1.0)=
## [2.1.0] - 2026-10-04

This minor release adds full support for Python 3.14 and raises the minimum `PyJWT` and `urllib3` versions to
remediate security advisories. There are no public API or behavior changes.

(relnotes-2.1.0-added)=
### Added

- Added full support for Python 3.14: the `3.14` trove classifier and a widened `requires-python` range
  (`>=3.12,<3.15`) in `pyproject.toml`, a `3.14` runner in the CI test matrix, and updated documentation
  ([#7](https://github.com/jeffshurtliff/pydplus/issues/7)).

(relnotes-2.1.0-changed)=
### Changed

- Updated the minimum `PyJWT` version to `2.15.0` (locked at `2.15.1`) to remediate Dependabot alerts
  [#23](https://github.com/jeffshurtliff/pydplus/security/dependabot/23)–[#33](https://github.com/jeffshurtliff/pydplus/security/dependabot/33),
  [#37](https://github.com/jeffshurtliff/pydplus/security/dependabot/37), and
  [#38](https://github.com/jeffshurtliff/pydplus/security/dependabot/38), including a critical asymmetric-PEM detection
  bypass of the HS/asymmetric key-confusion guard (CVE-2026-102268), and several high-severity issues involving
  HMAC-key validation and `PyJWKClient` redirect handling.
- Updated the minimum `urllib3` version to `2.8.0` (locked at `2.8.0`) to remediate Dependabot alerts
  [#34](https://github.com/jeffshurtliff/pydplus/security/dependabot/34),
  [#35](https://github.com/jeffshurtliff/pydplus/security/dependabot/35), and
  [#36](https://github.com/jeffshurtliff/pydplus/security/dependabot/36) (CVE-2026-97687, CVE-2026-97689, and
  CVE-2026-97688: HTTPS proxy TLS configuration being ignored, unbounded chunk-size line buffering, and an infinite
  loop in chunked deflate streaming).
- Aligned `requirements.txt` with the new `PyJWT` and `urllib3` runtime floors defined in `pyproject.toml`.

---
(relnotes-2.0.1)=
## [2.0.1] - 2026-09-12

This patch release adds agent-assisted release tooling and documentation, and updates
security-sensitive development dependencies. There are no public API or behavior changes.

(relnotes-2.0.1-added)=
### Added

- Added the repository-owned `pydplus-stable-release-prep` skill, an artifact inspector with regression tests,
  maintainer release and skill usage guides, and a dedicated Maintainer Release issue template.
- Added Claude Code support for the `pydplus-stable-release-prep` skill via a `.claude/skills/pydplus-stable-release-prep`
  symlink to the canonical `.agents/skills/pydplus-stable-release-prep/` directory, so both agent families share one
  `SKILL.md` instead of two skills that could drift out of sync.

(relnotes-2.0.1-changed)=
### Changed

- Made pre-release integration validation recommended when an authorized ID Plus test environment is available,
  but optional when access is not feasible; retained integration tests and their opt-in execution.
- Replaced the placeholder `CLAUDE.md` with Claude Code-specific guidance that complements `AGENTS.md` (header-block
  attribution format, secrets handling, git/branch conventions, and a pre-submit checklist reminder).
- Updated `AGENTS.md` to correct the documented Python support baseline to 3.12/3.13 (matching `pyproject.toml` and
  the CI matrix), and added sections covering files not to edit by hand, secrets and local-only files, module
  layout, opt-in integration testing (`--run-integration`), branch/PR hygiene, security expectations, and a
  pre-submit checklist.
- Updated `CONTRIBUTING.md` to correct the documented Python support baseline to 3.12+ in the Code Standards
  section, corrected the test-module location guidance to reference `tests/unit/` and `tests/integration/`, added
  a "Markdown and MyST Formatting" policy section, and expanded the Version Directives Policy with concrete
  `versionadded`/`versionchanged` docstring guidance (stable-version derivation and placement rules).
- Softened the `CONTRIBUTING.md` Testing Requirements wording so it no longer claims CI enforces a hard 50%
  coverage gate, since coverage is currently reported (via `pytest-cov`/Codecov) but not enforced as a CI failure
  condition.
- Updated the minimum `cryptography` version to `50.0.0` to remediate CVE-2026-69247 (a Bleichenbacher oracle in
  PKCS#7 `EnvelopedData` decryption via distinguishable errors and timing).
- Updated the locked `setuptools` development dependency to `84.0.0` to remediate CVE-2026-59890 (a `MANIFEST.in`
  exclusion bypass in sdist builds via Unicode NFC/NFD normalization collisions on macOS APFS/HFS+).
- Updated the locked `soupsieve` development dependency (a transitive dependency of `beautifulsoup4`, used by the
  Sphinx docs theme) to `2.9.2` to remediate CVE-2026-49477 (a ReDoS in the CSS selector parser) and
  CVE-2026-49476 (unbounded memory allocation via large comma-separated selector lists).
- Migrated packaging metadata to the PEP 639 SPDX license expression (`license = "MIT"` with
  `license-files = ["LICENSE"]`) and removed the now-deprecated `License ::` classifiers, resolving
  `poetry check --lock --strict` license-metadata deprecation warnings.

---
(relnotes-2.0.0)=
## [2.0.0] - 2026-06-30

This major release begins the PyDPlus 2.x release line and updates the supported
runtime baseline to Python 3.12 or newer.

### Changed

- Updated the package version to `2.0.0` in `pyproject.toml`.
- Dropped Python 3.9, 3.10, and 3.11 support; PyDPlus 2.x now requires Python 3.12 or newer.
- Simplified security-sensitive dependency constraints after dropping older Python support, including the `urllib3>=2.7.0,<3` runtime floor and removal of the `tomli` backport.
- Updated the minimum `PyJWT` version to `2.13.0` to remediate CVE-2026-48522, CVE-2026-48523, CVE-2026-48524, CVE-2026-48525, and CVE-2026-48526.
- Updated the minimum `cryptography` version to `48.0.1` to remediate the OpenSSL security advisory affecting `cryptography` wheels before `48.0.1`.
- Updated the minimum `idna` version to `3.15` to remediate CVE-2026-45409.
- Aligned `requirements.txt` with the runtime dependency floors defined in `pyproject.toml`.
- Hardened logging and related exception messages so sensitive authentication, credential, URL, token, scope, and private-key
  configuration values are not written to diagnostic output.
- Updated CI, Read the Docs, and testing documentation to use the Python 3.12+ support matrix.
- Retained documentation that PyDPlus `1.0.1` is the final release line supporting Python 3.9.

---
(relnotes-1.0.1)=
## [1.0.1] - 2026-05-16

This patch release updates security-sensitive runtime and development dependencies to remediate
Dependabot-reported vulnerabilities. 

```{warning}
It is the **final PyDPlus release line that supports Python 3.9**.

PyDPlus `2.0.0` and newer **require Python 3.12 or newer**.
```

### Changed

- Updated the package version to `1.0.1` in `pyproject.toml`.
- Updated the minimum `urllib3` version to `2.7.0` on Python 3.10 and newer to remediate CVE-2026-44431 and CVE-2026-44432.
- Retained a Python 3.9-specific `urllib3` constraint below `2.7.0` because `urllib3 2.7.0` requires Python 3.10 or newer.
- Updated the minimum `cryptography` version to `46.0.7` to remediate CVE-2026-39892.
- Updated the minimum `pytest` development dependency version to `9.0.3` on Python 3.10 and newer to remediate CVE-2025-71176.
- Updated CI and testing documentation to reflect that the pytest suite now runs on Python 3.10 and newer while runtime packaging support remains Python 3.9+.

---
(relnotes-1.0.0)=
## [1.0.0] - 2026-04-02

This was the first release of the `pydplus` package on PyPI with its original 
features and functionality.

### Added

- Added shared pytest fixtures and integration-test controls in `tests/conftest.py`.
- Added unit tests in `tests/unit/test_logging.py` for `pydplus.utils.log_utils`.
- Added secure RSA ID Plus legacy credential parsing and explicit PEM persistence helpers in `src/pydplus/credentials.py`.
- Added `IDPlusCredentialError` in `src/pydplus/errors/exceptions.py` for credential parsing and key-material handling failures.
- Added OAuth Private Key JWT support for Administration API connections in `src/pydplus/auth.py`.
- Added OAuth token caching and one-time 401 refresh/retry handling in `src/pydplus/api.py`.
- Added OAuth unit coverage in `tests/unit/test_auth.py` and `tests/unit/test_api_oauth.py`.
- Added OAuth scope normalization helpers and strict scope-validation coverage in `tests/unit/test_core_utils.py`.

### Changed

- Refactored tests into `tests/unit/` and `tests/integration/` with updated testing documentation and default coverage reporting.
- Adopted Ruff for linting, import sorting, and formatting; added Ruff configuration in `pyproject.toml`; replaced the CI flake8 step with Ruff check/format validation; set the line-length standard to 130 characters; and documented targeted `E501` override guidance for comment/special-case lines.
- Documented the Requests `extract_zipped_paths()` advisory triage: PyDPlus does not call the affected utility, maintainers should dismiss the related Dependabot alert as not affected, and runtime environments should set `TMPDIR` to a restricted-write directory where applicable.
- Updated `pygments` from `2.19.1` to `2.19.2` (latest available) and documented risk-limiting guidance for the low-severity ReDoS advisory affecting lexer behavior in documentation tooling paths.
- Updated `cryptography` minimum version to `46.0.6` to remediate the name-constraint enforcement advisory affecting peer-name validation.
- Updated `pydplus.utils.log_utils` with comprehensive type hints/docstrings and improved handler/level configuration behavior.
- Updated `pydplus.core.PyDPlus` to accept legacy key material (parsed object or `.key` path) and wire it into legacy connection initialization.
- Updated legacy auth private-key loading to support in-memory PEM data from connection info in addition to file paths.
- Refactored package-module logging to use `logging.getLogger(__name__)` without import-time self-configuration and updated development logging guidance/helpers accordingly.
- Updated `pydplus.core.PyDPlus` and `compile_connection_info()` to support OAuth private-key JWK configuration via arguments, helper settings, and environment variables.
- Updated connection-type resolution to preserve explicit values and auto-detect complete OAuth/Legacy credential sets before defaulting.
- Updated helper/environment constant mappings to include OAuth private-key path, file, and inline JWK fields.
- Added explicit `oauth_issuer_url` support and updated OAuth issuer inference defaults to prefer Authentication API hosts for `/oauth/token` requests, while retaining `oauth_api_type` overrides.
- Updated OAuth client-credentials handling to require explicit scopes, accept `+`-delimited/space-delimited/iterable scope inputs, normalize internally to `+`-delimited values, send space-delimited `scope` values to `/oauth/token` with explicit form content-type, validate against `const.OAUTH_SCOPES`, and include scope-aware token caching behavior.
- Updated OAuth scope-preset handling so helper files define presets under `connection.oauth.scope_preset`, environment variables use `PYDPLUS_OAUTH_SCOPE_PRESET`, and presets are merged additively with explicit scopes instead of replacing them.
- Updated `pydplus.utils.core_utils.get_random_string()` to use the `secrets` module for cryptographically secure random string generation.
- Updated `pygments` from `2.19.2` to `2.20.0` in `poetry.lock`, added an explicit `pygments>=2.20.0` dev constraint in `pyproject.toml`, and pinned `Pygments>=2.20.0` in `docs/requirements.txt` to remediate the Dependabot-reported ReDoS vulnerability affecting versions earlier than `2.20.0`.


<!-- The reference definitions are listed below -->
[Unreleased]: https://github.com/jeffshurtliff/pydplus/compare/2.1.1...HEAD
[2.1.1]: https://github.com/jeffshurtliff/pydplus/compare/2.1.0...2.1.1
[2.1.0]: https://github.com/jeffshurtliff/pydplus/compare/2.0.1...2.1.0
[2.0.1]: https://github.com/jeffshurtliff/pydplus/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/jeffshurtliff/pydplus/compare/1.0.1...2.0.0
[1.0.1]: https://github.com/jeffshurtliff/pydplus/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/jeffshurtliff/pydplus/releases/tag/1.0.0
