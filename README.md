# identity

`identity` is a small, explicit CLI for users, groups, permissions and policies
on a Linux host. It renders the exact system command for a human or an agent to
read before anything changes.

## Why

- Every command prints a plan by default — `useradd --create-home --shell /bin/bash alice` — and changes nothing until you add `--apply`.
- The plan is an argument list, never a shell string, so quoting and injection
  cannot alter it.
- `--json` prints the same plan as one object with `program` and `arguments`,
  so an agent can act on it without parsing prose.
- A name, a shell path and an option are validated before the command is
  rendered; a bad input exits 2 and prints nothing to apply.

## Get started

You need Linux and the `scripts` interpreter, 0.7.1 or later
([benmoussa-younes/scripts](https://github.com/benmoussa-younes/scripts)).

```sh
git clone https://github.com/benmoussa-younes/identity.git
cd identity
tools/install.scs --prefix "$HOME/.local/bin"
identity --help
identity user create alice --groups developers --shell /bin/bash
```

The last line prints the `useradd` command and changes nothing. Add `--apply`
to run it; applying needs root.

The installer writes the launcher into the prefix, and the prefix must be on
`PATH`; `$HOME/.local/bin` often is not. Either add it to `PATH` or call
`"$HOME/.local/bin/identity"` directly. The launcher embeds the path of this
checkout, so keep the clone where it is.

## Debian package

The repository carries a `debian/` directory. On a machine with `debhelper`:

```sh
dpkg-buildpackage -us -uc -b
```

That builds `identity_<version>_all.deb`, which installs the `.scs` tree under
`/usr/lib/identity/`, the `identity` command in `/usr/bin` and
`identity.1` in the man pages. The package depends on `scripts (>= 0.7.1)`,
which the interpreter project publishes as its own `.deb`.

## Commands

```sh
identity user create NAME [--groups <text>] [--shell <path>] [--apply]
identity user delete NAME [--apply]
identity group create NAME [--apply]
identity group add USER GROUP [--apply]
identity group delete NAME [--apply]
```

Each command accepts `--help` for its generated synopsis, `--dry-run` to state
that no change is made, and `--json` for the machine form. `--help` also lists
the planned `permission` and `policy` commands.

`identity describe` prints the command catalogue as one JSON document — every
command, its options and its positionals, with the planned ones marked — and
`identity describe user create` narrows it to one command, so an agent can
learn the interface without parsing help text.

## Safety

- The default is a plan; `--apply` is the only path to a change.
- The system tools are resolved from `PATH`; run `identity` with a trusted
  `PATH`, especially as root. See [`SECURITY.md`](SECURITY.md).
- With `--apply` as root, a system tool that resolves outside `/usr/sbin`,
  `/usr/bin`, `/sbin` or `/bin` is refused.
- The tests put fake programs first in `PATH` and never touch the host.

## Status

Early development: the five `user` and `group` commands are shipped; the
`permission` and `policy` commands are planned.

## Support

- A defect or a question: open an issue on
  [GitHub](https://github.com/benmoussa-younes/identity/issues).
- A security report: **not** a public issue — follow [`SECURITY.md`](SECURITY.md).
- Changes: [`CHANGELOG.md`](CHANGELOG.md); licence: [`LICENSE`](LICENSE).

## Maintainers

Younes BENMOUSSA ([@benmoussa-younes](https://github.com/benmoussa-younes))
maintains the project. External contributions are not accepted at this time;
unsolicited pull requests or patches may be closed without review. See
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## Development

- The checks are `scripts run tools/scripts/binaries/gate.scs all`; the unit
  tests then the integration tests are `scripts run tests/run.scs`.
- The hooks are installed with `scripts run tools/hooks/install.scs`.
- The rules for a change are [`AGENTS.md`](AGENTS.md),
  [`STYLE.md`](STYLE.md) and [`scripts/AGENTS.md`](scripts/AGENTS.md).

## License

The code is GPL-3.0-or-later and the documentation CC-BY-SA-4.0; the mapping is
in [`REUSE.toml`](REUSE.toml).
