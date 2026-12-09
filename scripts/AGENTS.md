# Scripts

The `identity` programs. One entry point, one file per subcommand, one module
per shared behaviour.

## Layout

- `bin/identity.scs` — the one entry point; it is self-contained (no imports),
  validates the command name, resolves the command and runs it.
- `modules/cli.scs` — the command support: the plan record, the enums, the
  parser, the renderer and the applied-request runner.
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
- `scripts/bin/identity.scs`, `tools/scripts/binaries/effects.scs`,
  `tools/scripts/binaries/format.scs`, `tools/scripts/binaries/lint.scs` and
  `tools/hooks/pre-commit.scs` are interpreter launchers. The gate and the hook share one list in
  `tools/scripts/modules/language.scs`: a launcher is checked without
  `--deny-warnings` and only `SCRIPTS-LINT-0004` is accepted, because it
  resolves the running interpreter through `/proc/self/exe`; every other
  `.scs` file, the gate included, is checked with `--deny-warnings`, and every
  module with `--module`.
- A new command extends the usage text in `bin/identity.scs` in the same change.
- A command name is `^[a-z][a-z0-9_-]*$` and its resolved real path stays under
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
