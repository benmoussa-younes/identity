<!-- SPDX-FileCopyrightText: 2026 Younes BENMOUSSA <younes.benmoussa@bit-crafts.com> -->

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# scripts 0.7.1

The project runs on `scripts` 0.7.1. The command behaviour, the rendered plans
and the integration suite are unchanged; the visible changes are the gate's
scope and the end of the warning exemption.

## Process targets

0.7.1 classifies a process target at launch (ADR 0011): a binary runs, a
`.scs` script runs as a child of the running interpreter, and anything else is
refused. `reuse`, `mdformat` and `yamllint` are Python shebang programs, so a
`.scs` program can no longer launch them; the launch fails with
`script_launcher_refused`, and naming `python3` is the `launcher_refused`
error. The refusal is the intended contract, not a host fault.

## The gate

The gate runs what it can launch — `tree`, `secrets`, `format`, `lint`,
`tests`, `shellcheck` and `self` — and prints one verdict. The three tool
checks are CI steps, in the order the gate used to run them:

```sh
reuse lint
mdformat --check .
yamllint .
```

The `self ci tool steps` check reads `.github/workflows/ci.yml` and fails when
the workflow no longer declares one of the three, so the delegation cannot
disappear silently.

## The hook

The pre-commit hook keeps the two checks it can run — `scripts format --check`
and `scripts check --brief` on the staged `.scs` files — and launches no tool;
a staged Markdown or YAML file is checked by CI.

## Warning exemption retired

`SCRIPTS-LINT-0004` is retired: the runtime classifies a computed target at
launch, so the checker has no reason to warn about one. Every `.scs` file, the
five launchers included, is checked with `--deny-warnings`; a module adds
`--module`. The shared launcher list and the warning filter left
`tools/scripts/modules/language.scs`, and the pre-commit hook lost its second
warning pass.

## Launchers

The five launchers — `scripts/bin/identity.scs`,
`tools/scripts/binaries/effects.scs`, `tools/scripts/binaries/format.scs`,
`tools/scripts/binaries/lint.scs` and `tools/hooks/pre-commit.scs` — are
unchanged: each resolves the running binary through `/proc/self/exe` and
starts it for `check`, `format` and `--effects`. 0.7.0 starts the running
image through `/proc/self/exe` too, so the two agree. The installed launcher
(`#!/usr/bin/env -S scripts run --no-warnings`) runs as a `.scs` child, and the
integration test proves it.

## Not adopted

`process.run_script` was removed in 0.7.0; the project never called it.
`http`, `crypto`, `bytes` and `secret` still have no caller, so importing them
would be dead code.

## Why not a capability policy

The finding of the 0.6.0 record stands: the gate's external tools are shebang
programs, and a policy does not lift the target-kind refusal; it pins exact
paths and digests that a host-specific path cannot satisfy. `reuse`,
`mdformat` and `yamllint` therefore stay CI steps.
