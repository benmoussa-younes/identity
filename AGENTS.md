# Identity repository

This file governs the `identity` repository. It is the closest rule set; the
global, workspace and `private/` files also apply.

`identity` is a `.scs` CLI for users, groups, permissions and policies. It
renders explicit system commands for a human or an agent; it never hides a
change behind a shell.

## Rules

- One session, one branch `work/<session>`, one pull request. The lead merges
  after a green gate and a recorded review; the owner keeps tags and releases.
  Never push `main`.
- Every program is a `.scs` file run by the `scripts` interpreter; no shell,
  Python, Perl, Ruby or JavaScript file, including a temporary one. A one-off
  command stays in the shell tool.
- Code carries no comment, except the shebang and the two SPDX header lines.
- A name is a full English word; a function does one thing; a module owns one
  coherent unit.
- The layout is `scripts/bin/identity.scs` (one entry), `scripts/commands/`
  (one file per subcommand) and `scripts/modules/` (shared code).
- A command renders a plan by default; `--apply` performs it; `--json` is the
  machine form. A change is validated before rendering.
- No shell interpolation: the system commands are argument lists.
- The tests use fake `useradd`, `groupadd`, `chmod`, `chown` and `setfacl`
  binaries in `PATH`; they never change the host and never need root.
- The code is GPL-3.0-or-later; the documentation is CC-BY-SA-4.0;
  `REUSE.toml` maps each path.
- The gate is `tools/scripts/binaries/gate.scs`; the format is `scripts format`;
  the lint is `scripts check --deny-warnings`.
- A secret never enters the repository, an argument list or a prompt.

## Layout

| Path                | Content                         |
| ------------------- | ------------------------------- |
| `scripts/bin/`      | the one entry point             |
| `scripts/commands/` | one file per subcommand         |
| `scripts/modules/`  | shared code                     |
| `tests/`            | the unit and integration checks |
| `docs/`             | the decisions and the runbook   |
| `tools/`            | the gate helpers and hooks      |
| `.github/`          | the CI workflow                 |

## Gate

`Gate profile: scripts`. The gate runs `tree`, `secrets`, `format`, `lint`,
`tests`, `shellcheck` and `self`. The three checks it cannot launch — the
licence check, the Markdown format and the YAML lint, which are shebang
programs — are CI steps, and the `self ci tool steps` check proves the
workflow still declares them.

The gate is one `.scs` program at `tools/scripts/binaries/gate.scs`, with its
modules under `tools/scripts/modules/`. It runs the formatter checks, the
linters and the tests, and prints one verdict.
