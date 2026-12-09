<!-- SPDX-FileCopyrightText: 2026 Younes BENMOUSSA <younes.benmoussa@bit-crafts.com> -->

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# scripts 0.6.0

The project runs on `scripts` 0.6.0. The migration is a compatibility change;
no command behaviour changes.

## Interpreter launchers

0.6.0 refuses a literal launcher in `process.request` (the error
`SCRIPTS-PROCESS-0001`) and warns when the program is computed (the warning
`SCRIPTS-LINT-0004`). The four launchers — `scripts/bin/identity.scs`,
`tools/scripts/binaries/format.scs`, `tools/scripts/binaries/lint.scs` and
`tools/hooks/pre-commit.scs` — resolve the running binary through
`/proc/self/exe`, so they always start the interpreter that runs them.

The gate checks a launcher without `--deny-warnings` and accepts exactly
`SCRIPTS-LINT-0004`; every other warning fails. Every other `.scs` file is
checked with `--deny-warnings`, and every module with `--module`.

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
