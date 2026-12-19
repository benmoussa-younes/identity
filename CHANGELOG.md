# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.1](https://github.com/benmoussa-younes/identity/compare/0.3.0...0.3.1) - 2026-12-19

### Changed

- `user list --json` and `group list --json` encode one entry at a time,
  reducing 100k-entry peak memory from about 300 MiB to 164 MiB for users and
  from 249 MiB to 127 MiB for groups.

### Fixed

- `policy apply` skips the `pgrep` precheck for a user created earlier in the
  same policy, so a create-then-delete policy runs.
- `user create --apply --groups` and `policy apply` precheck group membership
  existence before `useradd` runs; `permission set --apply` prechecks path
  existence and a named owner or group.
- Validation refuses a colon in a user comment and out-of-range numeric
  principals; the NSS inventory refuses negative uid and gid values.
- The Debian package installs the Debian changelog as `changelog.gz` instead of
  the Markdown `CHANGELOG.md`, passing `lintian --fail-on error,warning`.

### Security

- `permission set --apply` refuses a symbolic-link path and `SECURITY.md`
  documents the trusted-path boundary for permission targets.

## [0.3.0](https://github.com/benmoussa-younes/identity/compare/0.2.0...0.3.0) - 2026-12-19

### Added

- Read-only NSS inventory: `identity user list`, `identity user show`,
  `identity group list` and `identity group show`, with the password field
  omitted and sorted output.
- Lifecycle commands: `identity user modify`, `identity user lock`,
  `identity user unlock`, `identity user delete --purge-home` and
  `identity group remove`.
- `identity permission set PATH` renders `chown`/`chmod` plans with `--mode`,
  `--owner` and `--group`.
- `identity policy plan FILE` and `identity policy apply FILE` validate JSON
  policies, render ordered commands and stop at the first failure with
  per-command results.
- `identity policy apply FILE --state STATE --apply` saves forward commands,
  recorded inverses and irreversible markers; `identity policy rollback STATE`
  renders or applies recorded inverses in reverse order.
- `--json` plan, apply and structured error documents (`schema_version: 1`),
  including refusals, parser errors and entry errors.
- `identity --help <command>` and `identity help <command>` route to the command
  synopsis; global options are accepted before or after the command; a domain
  lists its verbs; `identity version` is a command file.
- `identity --apply --json` prints one applied result object and forwards tool
  output to standard error.

### Changed

- Names, shell paths, group lists, modes, principals, policy actions and policy
  fields are validated before rendering.
- Safety prechecks on `--apply` and policy apply: target existence, create
  conflicts, running processes before user delete, and `--confirm`/`confirm`
  for `purge_home`.
- Tool resolution uses `PATH` once and executes the resolved trusted path;
  policy reads are bounded at 1 MiB.
- `--json` refusals report stable codes and exact fields with no keyword-derived
  fallback; control characters are sanitized.
- Commands declare their launched system tools for `scripts check --effects`.
- Synopsis, usage, generated help, `describe` and the man page share one
  surface and order.
- `IDENTITY_AUDIT_LOG` appends one advisory JSON line per applied command.

### Fixed

- `help` and `--help` refuse an unknown target or extra token.
- `describe` empty filter, generated help, usage text and man page agree with
  the catalogue.
- The security policy lists `usermod` and `getent` among the launched tools,
  and the package install ships the inventory module.

## [0.2.0](https://github.com/benmoussa-younes/identity/compare/0.1.3...0.2.0) - 2026-12-12

### Added

- `identity version --help` prints the command synopsis instead of refusing the
  argument.
- A `launchers` gate check: a literal `process.request` or `process.spawn`
  naming a shebang tool or an interpreter fails before the run, so the 0.7.1
  refusal is caught in the gate instead of at launch.
- The gate names its log `gate-<revision>.log` unless `--log` is given, so a
  log can no longer be mistaken for evidence of another commit.
- With `--apply` as root, a system tool that resolves outside `/usr/sbin`,
  `/usr/bin`, `/sbin` or `/bin` is refused.
- The installer refuses `--prefix` without a directory, an empty or dash-leading
  value, a repeated `--prefix`, a stray argument and a checkout path it cannot
  embed in the launcher; the launcher embeds the entry path through
  `json.encode`.
- The shell path is restricted to `/` followed by letters, digits, `.`, `_`,
  `+`, `/` and `-`; a `;`, a space, a `:` or a control character is refused.
- `identity describe` prints the command catalogue as one JSON document, with
  the planned commands marked; `identity describe user create` narrows it to
  one command.
- A Debian package: `debian/` installs the `.scs` tree under
  `/usr/lib/identity/` (without `modules/interpreter.scs`), the entry as an
  executable `identity` without the `.scs` suffix, a symlink in `/usr/bin`, a
  man page and a DEP-5 copyright; the CI builds it and runs `lintian`.
- `CONTRIBUTING.md` states the maintainer workflow and that external
  contributions are not accepted.

### Changed

- The `identity --help` synopsis writes `--groups <text>` and `--shell <path>`,
  matching the generated per-command help.
- The README answers the five questions in order — what, why, get started, help
  and maintainers — and links the interpreter project.
- The project runs on `scripts` 0.7.1. The runtime refuses a shebang process
  target, so `reuse`, `mdformat` and `yamllint` are CI steps and the gate runs
  `tree`, `secrets`, `format`, `lint`, `tests`, `launchers`, `shellcheck` and
  `self`; the pre-commit hook keeps the `.scs` checks only; the
  `self ci tool steps` check fails when the workflow drops one of the three.
- `SCRIPTS-LINT-0004` is retired: every `.scs` file, the five launchers
  included, is checked with `--deny-warnings`.
- The `docs/` directory is removed and ignored; its records stay in the git
  history and the user documentation moves to the website.

### Fixed

- A name with a trailing newline is refused: the pattern is anchored with `\z`,
  so validation holds for every name-based command.
- A usage error prints the synopsis to standard error and the unknown-command
  label is filtered of control and format characters.

## [0.1.3](https://github.com/benmoussa-younes/identity/compare/0.1.2...0.1.3) - 2026-12-09

### Changed

- The project runs on `scripts` 0.6.0. The reserved `cli` import alias is
  renamed to `command_line`, and the five interpreter launchers resolve the
  running binary through `/proc/self/exe`; the gate accepts exactly
  `SCRIPTS-LINT-0004` on those files, because 0.6.0 refuses a literal
  `scripts` and warns on a computed program.

- The five commands parse with the intrinsic `cli` parser and render one
  `CommandPlan` record; `Mode` and `Output` replace the booleans, optional
  values use `option<T>` and `or exit`, and each command has a generated
  `--help`. The integration test uses the opaque `temporary_directory` handle;
  the gate reads `check --errors-json --compact`, the hook uses
  `check --brief`, and the unit test asserts each command's `check --effects`
  program list.

- An option may be given once; a repeated option exits 2 with an explicit
  message.

### Fixed

- The entry validates the command domain and verb against
  `^[a-z][a-z0-9_-]*$`, normalizes the candidate and requires its real path
  under `scripts/commands/`; a crafted `..` or `/` no longer runs an arbitrary
  `.scs` file.
- The entry is self-contained, so a symlinked entry resolves its real project
  instead of failing on a relative import.
- `identity user create` rejects a relative, empty or control-character shell
  path and an invalid `--groups` member before rendering.
- The usage text lists every shipped command and marks the permission and
  policy commands as planned.
- The shell rejects every Unicode control character (`Cc`), not only newline,
  tab and carriage return; diagnostics never echo a control character: the
  parser replaces it with `?` and validation omits the value. `version` accepts
  only `--json` and refuses any extra or repeated argument.

## [0.1.2](https://github.com/benmoussa-younes/identity/compare/0.1.1...0.1.2) - 2026-12-04

### Fixed

- The published `0.1.1` asset reported `0.1.0`; `0.1.2` corrects the version
  surfaces (`identity --version`, `identity version --json`, the README and the
  unit tests). The command behaviour is unchanged apart from the reported
  version.

## [0.1.1](https://github.com/benmoussa-younes/identity/compare/0.1.0...0.1.1) - 2026-12-03

### Added

- The `identity group create --json`, `identity group add --json` and
  `identity group delete --json` machine forms: each prints one object with the
  `program` and the `arguments` instead of the plain line, and `--apply --json`
  runs the command as usual. All five shipped commands now support `--json`.

- The `identity version --json` machine form: it prints one object with the
  `program` and the `version` instead of the plain line, which is unchanged.

## [0.1.0](https://github.com/benmoussa-younes/identity/releases/tag/0.1.0) - 2026-12-02

### Added

- The initial `identity` project.

- The project skeleton: license, README, changelog, agent rules, style, REUSE
  map and CI.

- The scripts skeleton: the `identity` entry, the `cli` module, the gate, the
  tests and the hooks.

- The `identity user create` command: it renders the `useradd` plan by default,
  accepts `--dry-run` as an explicit no-op and runs the plan with `--apply`.

- The `identity group create` command: it renders the `groupadd` plan by
  default, accepts `--dry-run` as an explicit no-op and runs the plan with
  `--apply`.

- The `identity user delete` command: it renders the `userdel` plan by default,
  accepts `--dry-run` as an explicit no-op and runs the plan with `--apply`.

- The `identity group add` command: it renders the `gpasswd -a USER GROUP` plan
  by default, accepts `--dry-run` as an explicit no-op and runs the plan with
  `--apply`.

- The `identity group delete` command: it renders the `groupdel` plan by
  default, accepts `--dry-run` as an explicit no-op and runs the plan with
  `--apply`.

- The `identity user create --json` machine form: it prints one object with the
  `program` and the `arguments` instead of the plain line, and `--apply --json`
  runs the command as usual.

- The `identity user delete --json` machine form: it prints one object with the
  `program` and the `arguments` instead of the plain line, and `--apply --json`
  runs the command as usual.

- The integration tests: `tests/integration.scs` puts fake `useradd`, `userdel`,
  `groupadd` and `gpasswd` programs first in `PATH`, so each `--apply` runs the
  exact argument list, a non-zero exit code is propagated and a dry run never
  invokes a fake; `tests/run.scs` runs the unit and integration suites, so the
  gate covers both.

- The installer: `tools/install.scs` writes an `identity` launcher into a
  prefix and the integration suite runs the installed command.

### Changed

- CI installs the pinned `scripts` 0.3.0 release and runs the project gate, so
  the forge runs the same checks as the laptop. The check is a smoke test: a
  pull request can rewrite its own workflow, so the merge decision rests on the
  review bound to the head sha and on the gate the agent runs itself.

### Fixed

- The CI and the gate run the same `reuse` (6.3.0), and the gate prints the
  version of each tool it uses, so a drift between the laptop and the forge is
  visible instead of turning into a red merge.

- The installer builds the launcher's licence tags from two parts, so `reuse`
  does not read a tag inside the installer's string literal.

- The gate skips the engine artifacts `gate-run.scs`, `red.scs` and `accept/`,
  and they are ignored by git, so neither the lint walk nor `reuse lint` reads
  them.

- A failed check reports the standard output when the standard error is empty,
  so a `reuse` or `mdformat` failure names its cause.

[unreleased]: https://github.com/benmoussa-younes/identity/compare/0.3.1...HEAD
