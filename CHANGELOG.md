# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-09-04

### Added
- Standardized GitHub issue templates for bug reports, feature requests, and community questions.
- GitHub security policy (`SECURITY.md`) and Ko-fi funding link (`FUNDING.yml`).
- MIT License (`LICENSE`).
- Added official application DMG build in GitHub Releases.
- Click-outside auto-dismissal for popover menus.

### Changed
- Renamed application product from `MediaStateMonitorMac` to `MediaStateMonitor`.
- Modernized Settings popover appearance and refined text field backgrounds for macOS dark/light mode.
- Separated Main and Settings popovers to keep the droplet pointer centered without awkward menu padding.
- Updated high-resolution screenshots in documentation.

### Fixed
- Fixed popover shape and edge clipping when navigating between Main and Settings menus.
- Fixed dead space padding issues on the main playback status view.

## [1.1.0] - 2026-09-04

### Added
- Integrated `mediactl` command-line utility for remote and local playback controls (`play`, `pause`, `playpause`, `next`, `previous`).
- Added Home Assistant binary sensor auto-creation and status polling.

## [1.0.0] - 2025-09-15

### Added
- Initial release of MediaStateMonitor.
- macOS menu bar status item showing real-time playback states.
- Support for system-wide media detection via AppleScript and system media controllers.
- Home Assistant webhook / REST API sync.
