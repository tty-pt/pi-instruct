# Changelog

All notable changes to `pi-instruct` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- **Automated Software Docs Publishing (`.github/workflows/ci.yml`)**:
  - Added CI workflow calling `tty-pt/ci/.github/workflows/docs.yml@main` to publish repository documentation on release tags (`e9ea4fc`).

### Changed
- **Documentation (`README.md`)**:
  - Updated `README.md` for `pi-mm` two-tier persistent/session/code scopes, retired `pi-quest` in favor of built-in `todo` + `pi-mm`, and clarified proprietary licensing and separate distribution for `libmm` and `axil-auren` (`ed7c71b`, `e9ea4fc`).

## [1.0.0] - 2026-10-30

### Added
- Pre-configured Pi coding stack (`settings.json`, `templates/settings.json`, `templates/AGENTS.md`, `templates/pi-vcc-config.json`, `templates/setup.sh`), overview documentation (`README.md`, `POST.md`, `LINKEDIN_POST.txt`), and `BSD-2-Clause` `LICENSE` (`cbf8b06`, `f59d8e0`).
