# Changelog

All notable changes to this project are documented here. The format follows
Keep a Changelog; the project follows Semantic Versioning.

## [Unreleased]

### Added

- The project skeleton: license, README, changelog, agent rules, style, REUSE
  map and CI.
- The scripts skeleton: the `identity` entry, the `cli` module, the gate, the
  tests and the hooks.

### Fixed

- The gate skips the engine artifacts `gate-run.scs`, `red.scs` and `accept/`,
  so an engine run lints only the project sources.

### Changed

- CI installs the pinned `scripts` 0.3.0 release and runs the project gate, so
  the forge runs the same checks as the laptop.

## [0.1.0] - 2026-12-02

### Added

- The initial `identity` project.
