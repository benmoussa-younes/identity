<!-- SPDX-FileCopyrightText: 2026 Younes BENMOUSSA <younes.benmoussa@bit-crafts.com> -->

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Contributing to identity

Thank you for taking the time to contribute. This page says how to report a
problem, propose a change and get it merged.

## Report a problem

- A bug or a wrong plan: open an issue with the command, the output you got and
  the output you expected.
- A security problem: do **not** open an issue; follow [`SECURITY.md`](SECURITY.md).
- A question: open an issue and say so in the title.

## Propose a change

- Open an issue first for a new command or a change to the CLI surface, so the
  shape is agreed before the code.
- Fork the repository, branch from `main`, and open one pull request per
  concern.

## Before you open the pull request

- The project is `.scs` only: no shell, Python, Perl, Ruby or JavaScript file,
  including a temporary one.
- The gate must pass on your head commit:
  `scripts run tools/scripts/binaries/gate.scs all`.
- The layout and the code rules are [`AGENTS.md`](AGENTS.md),
  [`STYLE.md`](STYLE.md) and [`scripts/AGENTS.md`](scripts/AGENTS.md).
- A command renders a plan by default, `--apply` performs it and `--json` is
  the machine form; a change is validated before it is rendered.

## The pull request

- One imperative line per commit, no prefix, signed.
- The description says what changed, how you tested it and the gate verdict.
- The CI runs the Markdown, YAML and licence checks the gate cannot launch.

## Licence

The code is GPL-3.0-or-later and the documentation CC-BY-SA-4.0; by
contributing you agree to licence your contribution under the same terms. A new
file carries its SPDX header and its `REUSE.toml` entry.
