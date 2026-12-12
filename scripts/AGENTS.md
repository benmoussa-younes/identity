# Scripts

The `identity` programs. One entry point, one file per subcommand, one module
per shared behaviour.

## Layout

- `bin/identity.scs` — the one entry point; it is self-contained (no imports),
  validates the command name, resolves the command and runs it.
- `commands/describe.scs` — the one-word command that prints the catalogue.
- `modules/cli.scs` — the command support: the plan record, the enums, the
  parser, the renderer, the applied-request runner, the shared refusals and the
  trusted-location guard on `--apply`.
- `modules/catalogue.scs` — the one definition of every command; `--help` and
  `describe` both read it.
- `modules/interpreter.scs` — the running-binary lookup for the tools and the
  hook; the entry carries its own copy.
- `commands/<domain>/<verb>.scs` — one command, thin: it reads its arguments,
  calls the modules and prints the plan or the result.
- `modules/*.scs` — the shared code; a module exports `public` functions,
  records and enums only.

## Rules

- A module is imported by relative path with the suffix:
  `import "../modules/cli.scs" as command_line`; `cli` is the intrinsic parser,
  not an alias.
- A module has no side effect at load time: declarations only, no top-level
  statement.
- Code carries no comment, except the shebang and the two SPDX header lines; the
  header is the first thing after the shebang.
- A name is a full English word; a function does one thing; a module owns one
  coherent unit.
- A command parses its arguments with the intrinsic `cli` parser, renders one
  `CommandPlan` and lets `modules/cli.scs` print or run it. `--help` is the
  generated synopsis, not a hand-written usage.
- A command renders a plan by default; `--apply` performs it; `--json` is the
  machine form.
- `scripts check --deny-warnings` is the lint; a module is checked with
  `--module`.
- The interpreter launchers — `scripts/bin/identity.scs`,
  `tools/scripts/binaries/effects.scs`, `tools/scripts/binaries/format.scs`,
  `tools/scripts/binaries/lint.scs` and `tools/hooks/pre-commit.scs` — resolve
  the running interpreter through `/proc/self/exe`; they are checked like
  every other file.
- A new command adds its definition to `modules/catalogue.scs` and its synopsis
  to the usage text in `bin/identity.scs` in the same change.
- A command name is `^[a-z][a-z0-9_-]*\z` and its resolved real path stays under
  `commands/`; the entry refuses anything else.
- A secret never enters the repository, an argument list or a prompt.

## Commands

```sh
scripts run tests/run.scs
scripts run tools/scripts/binaries/gate.scs
scripts run tools/hooks/install.scs
scripts check --deny-warnings scripts/commands/user/create.scs
scripts check --module scripts/modules/cli.scs
```
