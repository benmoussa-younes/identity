# Identity repository

This file governs the `identity` repository and is the closest rule set; the
global, workspace and `private/` files also apply. `identity` is a `.scs` CLI
for users, groups, permissions and policies: it renders explicit system
commands for a human or an agent and never hides a change behind a shell.

## Commands

Run from the repository root.

```sh
scripts --version                                # the interpreter, 0.7.1
scripts run tools/scripts/binaries/gate.scs all   # the gate, one verdict
scripts run tests/run.scs                         # the unit, then the integration
scripts format --check <file>                     # the layout
scripts check --deny-warnings --module <file>     # the lint of a module
scripts run tools/hooks/install.scs               # install the git hooks
tools/install.scs --prefix "$HOME/.local/bin"     # install identity
```

A change is done when the gate passes on the head sha and the tree is clean; a
red gate stops.

## Stack

- `.scs` only, run by `scripts` (the CI pins 0.7.1): no shell, Python, Perl,
  Ruby or JavaScript file, including a temporary one. A one-off command stays
  in the shell tool.
- The system tools are `useradd`, `userdel`, `groupadd`, `gpasswd` and
  `groupdel`; a plan is an argument list, never a shell string.

## Code style

- The formatter and the linter own the layout; `STYLE.md` records the choices
  and `scripts/AGENTS.md` the code rules.
- No comment, except the shebang and the two SPDX header lines.
- A name is a full English word; a function does one thing; a module owns one
  coherent unit.
- A command renders a plan by default, `--apply` performs it, `--json` is the
  machine form; a change is validated before it is rendered.

## Architecture

- `scripts/bin/identity.scs` is the one entry, `scripts/commands/<name>.scs`
  or `scripts/commands/<domain>/<verb>.scs` one subcommand, `scripts/modules/`
  the shared code.
- The gate is `tools/scripts/binaries/gate.scs`, with its modules under
  `tools/scripts/modules/`; `tests/` holds the unit and the integration checks.
- The tests never touch the host and never need root: they put fake `.scs`
  programs first in `PATH`.

## Boundaries

- Never push `main`. One session, one branch `work/<session>`, one pull
  request; the lead merges after a green gate and a recorded review, and the
  owner keeps tags, releases, keys, secrets and protected paths.
- A secret never enters the repository, an argument list, a prompt or a log.
- Ask before a new dependency, a gate-contract change, a licence change or a
  public-surface change.
- A reviewer reads a clone of the repository, never the live tree.
- `debian/rules` is the one packaging file whose recipe runs `/bin/sh`; the
  no-shell rule covers the project's programs, not the Debian build.
- Check the owner's sibling repositories for the house pattern before
  inventing a convention.
- The code is GPL-3.0-or-later and the documentation CC-BY-SA-4.0;
  `REUSE.toml` maps each path, so a new file carries its SPDX header and its
  entry.

## Git

- One imperative line per commit, no prefix, signed.
- The pull request names the cards, the gate verdict, the review's head sha and
  the proof.

## Gate

`Gate profile: scripts`. The gate runs `tree`, `secrets`, `format`, `lint`,
`tests`, `launchers`, `shellcheck` and `self`. The three checks it cannot launch — the
licence check, the Markdown format and the YAML lint, which are shebang
programs — are CI steps, and the `self ci tool steps` check proves the workflow
still declares them. They are CI-only: do not build a local toolchain for
them; write canonical prose and let the workflow judge. The workflow also
builds the Debian package under `debian/` and runs `lintian`.

A released changelog section is never edited; a change goes under `Unreleased`.

## Map

- `README.md` is the entry point for a human.
- `CHANGELOG.md` is the released history.
- `STYLE.md` and `scripts/AGENTS.md` hold the style and the code rules.

The user documentation is not in this repository; it will live on the
website.
