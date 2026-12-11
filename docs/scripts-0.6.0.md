<!-- SPDX-FileCopyrightText: 2026 Younes BENMOUSSA <younes.benmoussa@bit-crafts.com> -->

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# scripts 0.6.0

This page records the 0.6.0 migration; `scripts-0.7.1.md` is the current one.
It kept the command behaviour; the visible changes were the generated parser
diagnostics and a per-command `--help`.

## Interpreter launchers

0.6.0 refuses a literal launcher in `process.request` (the error
`SCRIPTS-PROCESS-0001`) and warns when the program is computed (the warning
`SCRIPTS-LINT-0004`). The five launchers — `scripts/bin/identity.scs`,
`tools/scripts/binaries/effects.scs`, `tools/scripts/binaries/format.scs`,
`tools/scripts/binaries/lint.scs` and `tools/hooks/pre-commit.scs` — resolve the
running binary through `/proc/self/exe`, so they always start the interpreter
that runs them.

The gate checks a launcher without `--deny-warnings` and accepts exactly
`SCRIPTS-LINT-0004`; every other warning fails. Every other `.scs` file is
checked with `--deny-warnings`, and every module with `--module`.

## Features adopted

- `cli`: the five commands declare a `cli.definition` and parse with
  `cli.parse`; `--help` is the generated synopsis, and the parser accepts
  options before or after the positionals.
- `record`: `modules/cli.scs` renders one `CommandPlan` with `json.encode`.
- `enum`: `Mode` (`plan`, `apply`) and `Output` (`human`, `machine`) replace the
  `apply` and `machine` booleans.
- `option<T>` and `or exit`: an absent `--shell` or `--groups` is `none`, and a
  missing required positional exits through `or exit(2, message)`.
- `temporary_directory`: `tests/integration.scs` creates the fake-program tree
  with `filesystem.create_temporary_directory` and releases the handle.
- `check --errors-json --compact`: the gate reads the diagnostic document, so
  the `SCRIPTS-LINT-0004` exemption is matched by code, not by text.
- `check --brief`: the pre-commit hook prints one line per diagnostic.
- `check --effects`: `tools/scripts/binaries/effects.scs` and the unit test
  assert that each command declares exactly its system program (`useradd`,
  `userdel`, `groupadd`, `gpasswd`, `groupdel`).

## Dispatcher hardening

`scripts/bin/identity.scs` has no imports: it inlines the `/proc/self/exe` read
that the other launchers import from `modules/interpreter.scs`, so a symlinked
entry resolves its real path before it reads `commands/` and never resolves a
module against the link directory. The entry accepts only
`^[a-z][a-z0-9_-]*$` command names, normalizes the candidate and requires its
real path under `scripts/commands/`; `..`, `/` and a symlink that escapes the
directory are refused. `user create` rejects a relative, empty or
Unicode-control-character shell path and an invalid group member. The usage lists every
shipped command and marks the permission and policy commands as planned. An
option may be given once. System tools are resolved from `PATH`; see
`SECURITY.md`.

## Not adopted

`http`, `crypto`, `bytes` and `secret` have no caller in `identity`; adding
them would be dead code. `process.run_script` and `--profile` are blocked by
the finding below.

## Why not a capability policy

`process.run_script` is the sanctioned interpreter path under a capability
policy, but it runs a `.scs` child, not the `check` or `format` subcommand, so
the wrappers cannot use it. A policy also refuses every `#!` program, and the
gate's `mdformat`, `yamllint` and `reuse` are Python shebang scripts. Policy
schema 2 pins exact paths and SHA-256 digests, which cannot cover a host-specific
pipx path, a distro-dependent `useradd`, or the fake programs the integration
tests create at run time. The finding is `~/.opencode/plan/handoffs/scripts.md`.

## Reserved identifier

`cli` is a reserved intrinsic namespace in 0.6.0. The import alias of
`scripts/modules/cli.scs` is `command_line`; the file name is unchanged.
