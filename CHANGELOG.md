# Changelog

All notable changes to this project are documented here. The format follows
Keep a Changelog; the project follows Semantic Versioning.

## [Unreleased]

### Added

- The project skeleton: license, README, changelog, agent rules, style, REUSE
  map and CI.
- The scripts skeleton: the `identity` entry, the `cli` module, the gate, the
  tests and the hooks.

### Changed

- CI installs the pinned `scripts` 0.3.0 release and runs the project gate, so
  the forge runs the same checks as the laptop; `verify` re-runs the gate from
  `main` on the pull-request head, so a branch cannot certify itself.

### Fixed

- The gate skips the engine artifacts `gate-run.scs`, `red.scs` and `accept/`,
  and they are ignored by git, so neither the lint walk nor `reuse lint` reads
  them.
- A failed check reports the standard output when the standard error is empty,
  so a `reuse` or `mdformat` failure names its cause.

## [0.1.0] - 2026-12-02

### Added

- The initial `identity` project.
