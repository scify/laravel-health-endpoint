# Changelog

All notable changes to `scify/laravel-health-endpoint` are documented here. The package follows Semantic Versioning.
The major version follows the major version of the JSON contract (`schema_version`).

## [Unreleased]

### Changed

- Repository only: the security workflow calls `scify/.github` v0.3.2, pinned by commit SHA, with
  `composer-library: true`. `composer.json` requires Composer 2.11 for development and sets
  `policy.abandoned.audit: fail`. It sets no cooldown: CI resolves fresh on every run, and a cooldown would block it
  whenever a security fix is newer than the period. These settings apply only to this repository, not to the apps
  that install the package. Dependabot opens version updates for the GitHub Actions pins.

## [0.2.0] - 2026-12-18

### Added

- README badges: Packagist version, CI status, Codecov coverage, PHP version, downloads and license.
- A bug report form and a link to private vulnerability reports, in `.github/ISSUE_TEMPLATE/`.

### Changed

- The `disk` check warns above 80 % used space, not 70 %. The failure level stays at 90 %. An app that published the
  full config keeps its own `warn_above`.
- The agent skill takes the production values from the deploy's `.env` template, accepts "Don't know" for DevOps
  questions and lists them in the hand-over, looks for a deploy in a separate `<repo>-deploy` repository, suggests
  `checks.schedule => false` when the app schedules nothing, writes a small config file with only the overrides,
  validates the response with a PHP JSON Schema validator, and sets `HEALTH_EXPECTED_ENV` from `.env.example`. Its
  README section names no monitoring service, and the token hand-over gives commands without a clipboard tool.
- The agent skill's detection script reports `expose_php_cli`: the CLI's setting, not the web server's.
- The app test in the agent skill checks the major `schema_version` only. A MINOR package update no longer fails it.
- The agent skill follows the private copy again: Laravel Vet is archived, so the skill no longer sends developers
  through a Vet review, and recommends `/composer-harden` to remove it.

## [0.1.0] - 2026-11-09

First release.

### Added

- Token-protected `GET /health` with a per-IP limiter before the token check and a global limiter after it.
- The shared JSON contract, `schema_version` 1.0, with its JSON Schema in `resources/schema/`.
- Checks: `database`, `cache`, `mail`, `queue`, `schedule`, `disk`, `debug_mode`, `environment`, `redis`,
  `error_tracker`, each with `'auto'`, `true` or `false`.
- Mail probes for SMTP and Mailgun (API key or SMTP credentials).
- Error tracker probe: an empty Sentry envelope that checks the DSN key without creating an event.
- Heartbeat commands with their own cache keys, scheduled by the package.
- App checks through `extra_checks`: a probe with a severity, or a Spatie check class with a `meta` allow-list.
- `HttpServiceProbe`, a base class for probes of HTTP services.
