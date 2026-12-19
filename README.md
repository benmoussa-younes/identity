# identity

A small, explicit CLI for users, groups, permissions and policies on a Linux
host that renders the exact system command for a human or an agent to read
before anything changes.

## Why

- Every command prints a plan by default and changes nothing until you add
  `--apply`.
- The plan is an argument list, never a shell string, so quoting and injection
  cannot alter it.
- `--json` prints a plan object (`program` and `arguments`) or, for permission
  and policy commands, a document with `schema_version` and `commands`.
- A name, a shell path and an option are validated before the command is
  rendered; a bad input exits 2 and prints nothing to apply. With `--json` a
  refusal is one structured error document on standard error.
- `IDENTITY_AUDIT_LOG` appends one advisory JSON line per applied command.
- `policy apply FILE --state STATE --apply` saves a state document with
  forward commands, recorded inverses and irreversible markers;
  `policy rollback STATE` renders the inverses in reverse order and applies
  them with `--apply`, refusing missing, incomplete, malformed or irreversible
  state.
- `identity describe` prints the command catalogue as one JSON document, and
  `identity describe user create` narrows it to one command.

## Get started

Prerequisites: Linux and the `scripts` interpreter
([benmoussa-younes/scripts](https://github.com/benmoussa-younes/scripts)) on
`PATH`.

```sh
git clone https://github.com/benmoussa-younes/identity.git
cd identity
tools/install.scs --prefix "$HOME/.local/bin"
"$HOME/.local/bin/identity" --help
"$HOME/.local/bin/identity" user create alice --groups developers --shell /bin/bash
```

The last line prints the `useradd` command and changes nothing; add `--apply`
to run it, which needs root. The installer writes a launcher that embeds the
path of this checkout, and the prefix must be on `PATH`.

The repository carries a `debian/` directory; with `debhelper` installed:

```sh
dpkg-buildpackage -us -uc -b
```

## Help

- Security policy and private reports: [`SECURITY.md`](SECURITY.md)
- Changes: [`CHANGELOG.md`](CHANGELOG.md)
- Licence: code GPL-3.0-or-later, documentation CC-BY-SA-4.0; see
  [`LICENSE`](LICENSE) and [`LICENSES/`](LICENSES/)
- Website: <https://bit-crafts.com>

## Contributing

- External contributions are not accepted: fork the project to change it;
  unsolicited pull requests, patches and issues may be closed without review.
- Workflow: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Security reports: [`SECURITY.md`](SECURITY.md), never a public issue.

## Maintainers

- Younes BENMOUSSA; early development — the `user`, `group`, `permission` and
  `policy` commands are shipped; key management is planned.
