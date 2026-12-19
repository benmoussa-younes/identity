# Changelog

All notable changes to this project are documented here. The format follows
Keep a Changelog; the project follows Semantic Versioning.

## [Unreleased]

### Added

- Read-only NSS inventory commands: `identity user list`, `identity user show
  NAME`, `identity group list` and `identity group show NAME`; human output
  mirrors passwd/group shapes without the password field, `--json` documents
  carry `schema_version: 1`, accounts are read through `getent`, and users,
  groups and members are sorted.
- Lifecycle commands: `identity user modify NAME` with `--shell`, `--comment`
  and `--home`, `identity user lock`, `identity user unlock`,
  `identity group remove USER GROUP` and `identity user delete --purge-home`.
- `identity permission set PATH` renders `chown`/`chmod` plans from `--mode`,
  `--owner` and `--group`; JSON documents carry `schema_version: 1` and a
  `commands` array.
- With `--json`, refusals, parser errors and entry errors write one structured
  error document `{schema_version: 1, error: {code, field, message}}` to
  standard error instead of human text.
- `identity policy plan FILE` and `identity policy apply FILE` validate a JSON
  policy (`schema_version: 1`, `actions` array of user, group and permission
  actions), render ordered commands and apply them in sequence stopping at the
  first failure, with per-command JSON results.
- `identity policy apply FILE --state STATE --apply` writes a saved-state
  document (`schema_version: 1`, `complete`, `steps` with forward commands,
  recorded inverses and `irreversible` markers); `identity policy rollback
  STATE` renders the inverses in reverse order and runs them with `--apply`,
  refusing missing, incomplete, malformed or irreversible state before any
  command.
- `identity --help <command>` and `identity help <command>` route to the
  command synopsis; global options `--apply`, `--dry-run`, `--json`, `--help`
  and `--` are accepted before the command, or after it for compatibility.
- `identity <domain>` and `identity <domain> --help` list the verbs under the
  domain; `identity version` is a command file with a generated `--help`.
- `identity --apply --json` prints one applied result object with `program`,
  `arguments`, `exit_code` and `applied`, forwards tool output to standard
  error and returns the tool exit code; human `--apply` stays silent.
- Unit and integration tests cover every command and option matrix cell, the
  installed launcher and a copied Debian package tree.

### Changed

- Safety prechecks on `--apply`: NSS existence for user/group mutations, name
  conflict refusal for user/group create, `--confirm` for irreversible
  `user delete --purge-home`, and a `pgrep` running-process check before
  `user delete`. Policy apply runs the same prechecks, including `confirm` for
  policy `purge_home`, before any command. Resolved trusted paths are
  executed, policy reads are bounded at 1 MiB, and `IDENTITY_AUDIT_LOG`
  appends advisory JSON lines.
- `--json` refusals report explicit stable codes and exact fields at each
  validation call site (for example `--confirm`, `name`, `user`, `group`,
  `mode`, `path` and `actions`), without keyword-derived fallback mapping.
- Every command declares its launched system tools for the static effects
  check (`useradd`, `userdel`, `usermod`, `groupadd`, `gpasswd`, `groupdel`,
  `chmod`, `chown`, `getent`, `pgrep`) while still executing the resolved
  trusted path.

- Synopsis, usage, generated help, `describe` and the man page share one
  surface and order: global options first, specific options last.
- Create commands keep strict names; delete, group add, group delete and
  `--groups` members accept existing system-style names with uppercase, dots
  and a trailing dollar.
- Shell paths reject trailing slashes, empty segments, `.` and `..` segments;
  empty `--groups` segments are refused instead of dropped.
- `trusted_location` is public and unit-tested; applied commands pass the
  program and arguments to the machine result.

### Fixed

- `help` and `--help` refuse an unknown target or extra token instead of
  ignoring them.
- `describe` empty filter, generated command help, usage text and the man page
  agree with the catalogue; command help lists generated `--help` options.
- The security policy lists `usermod` and `getent` among the tools launched
  from `PATH`; the package install ships the inventory module and the fake
  `getent` test fixture is a committed `.scs` file.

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
