<!-- SPDX-FileCopyrightText: 2026 Younes BENMOUSSA <younes.benmoussa@bit-crafts.com> -->

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Contributing

`identity` is a `.scs` CLI that renders explicit user, group, permission and
policy commands. A change is accepted when it keeps that promise and passes the
gate.

## Before you write

- The project is `.scs` only: no shell, Python, Perl, Ruby or JavaScript file,
  including a temporary one.
- The entry, the commands and the modules keep their one-concern split; the
  rules are [`AGENTS.md`](AGENTS.md), [`STYLE.md`](STYLE.md) and
  [`scripts/AGENTS.md`](scripts/AGENTS.md).
- A command renders a plan by default, `--apply` performs it and `--json` is
  the machine form; a change is validated before it is rendered.

## External contributions

External contributions are **not accepted at this time**. `identity` is
maintained by the owner; unsolicited pull requests, patches and issues may be
closed without review. This policy does not limit the rights the licences grant
you: the source is free software, and you may fork it and modify it under the
licence terms.

## Support and warranty

No support, service level or warranty is provided, express or implied. The code
is GPL-3.0-or-later and the documentation CC-BY-SA-4.0, without warranty, as
stated in [`LICENSE`](LICENSE), `LICENSES/` and [`REUSE.toml`](REUSE.toml). You
are responsible for the machine you change and for complying with the licences
when you redistribute or modify the code.

## What a change must carry

- A plan a human can read before it runs.
- Validation before the render.
- No shell string: the system command is an argument list.
- A fake `PATH`: no test touches the host or needs root.

## The gate

Run from the repository root; a change is not done until it passes:

```sh
scripts run tools/scripts/binaries/gate.scs all
```

The gate runs the tree, secret, format, lint, test, launcher, shellcheck and
self checks;
the CI adds `reuse lint`, `mdformat --check .` and `yamllint .`.

## Commits

- One branch per task, `work/<slug>`.
- English, imperative subject; the body says why.
- One concern per commit, signed.

## Licence of a contribution

The code is GPL-3.0-or-later; the documentation is CC-BY-SA-4.0. By sending a
change you agree that it is distributed under those terms.

## Reporting a vulnerability

Do not open a public issue. Follow [`SECURITY.md`](SECURITY.md).
