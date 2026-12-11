# identity

`identity` is a small, explicit CLI for users, groups, permissions and policies
on a Linux host. It is written in `.scs` and wraps the system tools
(`useradd`, `groupadd`, `chmod`, `chown`, `setfacl`) so a human or an agent can
read the exact effect before it happens.

## Status

0.1.3 is the current release. `identity user create`, `identity group create`,
`identity user delete`, `identity group add` and `identity group delete` are
shipped; the other commands in the target interface arrive in the next cards.

## CLI

`identity --help` prints the interface and `identity version` prints the
version; `identity version --json` prints one object with `program` and
`version` instead of the plain line. The shipped commands are:

```sh
identity user create alice --groups developers --shell /bin/bash
identity user delete alice
identity group create developers
identity group add alice developers
identity group delete developers
```

Each command accepts `--help` and prints its generated synopsis. They render
the `useradd`, `userdel`, `groupadd`, `gpasswd` or `groupdel` command by
default. `--dry-run` states that choice explicitly and exits 0;
`--apply` runs the rendered command. If both are given, `--dry-run` wins.
An option may be given once; a repetition exits 2. `identity user create`,
`identity user delete`, `identity group create`, `identity group add` and
`identity group delete` support `--json`: instead of the plain line they print
one object with `program` and `arguments`; `--apply --json` runs the command
as usual.

## Install

```sh
tools/install.scs --prefix "$HOME/.local/bin"
```

The installer writes a launcher named `identity` into the prefix (default
`$HOME/.local/bin`); the launcher runs the repository entry and passes the exit
code through. The entry is self-contained, so a symlink to it resolves its own
project. `rm` removes it.

## Safety

- Every command has `--dry-run`; the default prints the exact system commands.
- `--json` gives a machine-readable plan for an agent.
- A command name, a user or group name, a shell path and a mode are validated
  before any command is rendered; a command name is `^[a-z][a-z0-9_-]*$` and its
  real path stays under `commands/`.
- No shell interpolation: the commands are argument lists.
- The system tools are resolved from `PATH`; run `identity` with a trusted
  `PATH`, especially as root. `sudo`'s `secure_path` is the mitigation.
- Applying a change needs root; the integration tests run fake `useradd`,
  `userdel`, `groupadd`, `gpasswd` and `groupdel` binaries from `PATH`, never
  the real tools, so no test touches the host or needs root.
- A policy apply is a single reviewed plan; a partial apply is refused.

## Planned commands

```sh
identity permission set /srv/app --mode 0750 --owner root --group developers
identity policy plan policy.toml
identity policy apply policy.toml
```

## Install

The project runs with the `scripts` interpreter 0.7.1 or later. Install the
interpreter, then run the gate:

```sh
tools/scripts/binaries/gate.scs all
```

## Development

- The layout is `scripts/bin/identity.scs`, `scripts/commands/` and
  `scripts/modules/`.
- The checks are `tools/scripts/binaries/gate.scs`; `tests/run.scs` runs the unit tests and then the
  integration tests; the format is `scripts format`.
- The hooks are installed with `scripts run tools/hooks/install.scs`.
- The rules and the style are `AGENTS.md`, `STYLE.md` and `scripts/AGENTS.md`.
- The changelog is `CHANGELOG.md`.

## License

The code is GPL-3.0-or-later; the documentation is CC-BY-SA-4.0. See
`LICENSES/` and `REUSE.toml`.
