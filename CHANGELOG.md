<!-- markdownlint-disable MD024 -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## [1.0.4](https://github.com/moritz-grimm/steam-vault/releases/tag/v1.0.4) - 2026-12-10

### Fixed

- App crashing on startup once the Microsoft sign-in had expired; SteamVault now asks for a new sign-in instead

## [1.0.3](https://github.com/moritz-grimm/steam-vault/releases/tag/v1.0.3) - 2026-03-11

### Fixed

- Fixed SteamVault standalone executable freezing on EXIF operation

## [1.0.2](https://github.com/moritz-grimm/steam-vault/releases/tag/v1.0.2) - 2026-03-10

### Added

- Trademark disclaimer to README
- Troubleshooting section to README covering unknown game titles and Windows SmartScreen warnings

### Changed

- Revamp README introduction, features list, and prerequisites; add demo GIF

### Fixed

- Crash when backing up screenshots from removed or split Steam games (e.g. GTA 5, app ID 218)
- Application hanging during EXIF metadata writing when processing multiple files simultaneously
- Screenshots being re-uploaded on every run due to hash mismatch after EXIF modification
- Log messages appearing in the compiled executable (SteamVault.exe) output

## [1.0.1](https://github.com/moritz-grimm/steam-vault/releases/tag/v1.0.1) - 2026-03-08

### Changed

- Add tsup build step for npm publishing
- Add custom icon for executable

### Removed

- Remove daily log rotation from README feature list

## [1.0.0](https://github.com/moritz-grimm/steam-vault/releases/tag/v1.0.0) - 2026-03-08

### Added

- Full backup flow: scan Steam screenshot folders, deduplicate via SHA-256 hashing, write EXIF metadata, and upload to Microsoft OneDrive
- Microsoft device code authentication via MSAL with silent token renewal
- Steam screenshot directory autodetection from Windows registry with fallback paths
- Game title resolution from the Steam Store API with in-memory + disk caching
- Concurrent uploads (up to 5 in parallel) with a CLI progress bar
- Dry-run mode (`--dry-run`) to preview uploads without making changes
- Debug mode (`--debug`) to disable console clearing for easier troubleshooting
- EXIF `DateTimeOriginal` injection so screenshots sort by capture date in OneDrive
- Customizable OneDrive upload location (base folder and root path)
- Interactive TUI menus powered by Inquirer.js
- Upload retry logic (up to 3 attempts with backoff)
- Daily log rotation via `winston-daily-rotate-file`
- GitHub Actions CI for linting, type checking, and tests
- Vitest test suite
- Husky pre-commit hooks (lint + typecheck via lint-staged)
