# identity

A small, explicit CLI for users, groups, permissions and policies on a Linux
host that renders the exact system command for a human or an agent to read
before anything changes.

## Why

- Explicit plans for `user`, `group`, `permission` and `policy` operations;
  every command prints an argument-list plan and changes nothing until
  `--apply`.
- No shell string: commands run as argument lists, so quoting and injection
  cannot alter them.
- Validation before render: names, paths, options and policy actions are
  checked and refused with exit 2 and a structured `--json` error.
- Read-only NSS inventory for users and groups through `getent`, with the
  password field omitted.
- Large inventory memory: `user list` and `group list` hold the NSS list in
  memory; 100,000 entries peak near 165 MiB for `--json` and 130–165 MiB in
  plain output.
- Machine output: `--json` plan and apply documents, `describe` catalogue, and
  an optional advisory `IDENTITY_AUDIT_LOG`.
- State-gated policy rollback: `policy apply --state` saves forward commands,
  recorded inverses and irreversible markers; `policy rollback` refuses
  incomplete, malformed or irreversible state.
- Traceable tools: commands declare their system tools for the static effects
  check and execute the resolved trusted path.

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
  `policy` commands are shipped.
