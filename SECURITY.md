<!-- SPDX-FileCopyrightText: 2026 Younes BENMOUSSA <younes.benmoussa@bit-crafts.com> -->

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Security policy

## Reporting a vulnerability

Report a vulnerability privately to **younes.benmoussa@bit-crafts.com**. Do not
open an issue, a pull request or a discussion with the report.

GitHub Security Advisories is the preferred route: open the **Security** tab
and choose **Report a vulnerability**. If that form is unavailable, write to
the address above.

Include the output of `identity version`, the command or file and line, a
reproduction without a real credential, and the impact you believe it has.

## Supported versions

The current `0.3.x` line is supported. A fix ships on `main` after the gate; an
older line is not maintained.

## Trusted PATH

`identity` launches `useradd`, `userdel`, `usermod`, `groupadd`, `gpasswd`,
`groupdel`, `chmod`, `chown`, `getent` and `pgrep` from `PATH`. A
caller-controlled `PATH` runs a different binary with the caller's privileges;
run `identity` with a trusted `PATH`, especially as root.
`sudo`'s `secure_path` is the mitigation for the applied path. The unit and
integration tests use a fake `PATH` deliberately; that is a test facility, not
a user configuration.

With `--apply` as root, the tool is resolved first and refused unless it lives
in `/usr/sbin`, `/usr/bin`, `/sbin` or `/bin`. The resolved absolute path is
executed for mutating tools and for `getent` and `pgrep`, closing that launch
window; `secure_path` remains recommended. Prechecks: user/group existence,
name conflicts on create, `--confirm` for irreversible `--purge-home`, and a
`pgrep` running-process check before `user delete`.

`permission set --apply` prechecks that the path exists and refuses a symbolic
link path, and that a named owner or group exists in NSS; `chmod` and `chown`
still act on the path itself, so run it only on paths the caller trusts because
the target can change between the precheck and the tool call.

`IDENTITY_AUDIT_LOG`, when set, appends one advisory JSON line per applied
command; it is caller-controlled, has no actor/timestamp and no tamper
protection, and write errors are ignored. It is not an authorization record.

`policy apply --state PATH` requires `--apply` and writes a caller-supplied
state document: `schema_version: 1`, `complete`, and `steps` with forward and
inverse commands plus an `irreversible` marker. It is written incomplete after
every precheck passes and before the first command runs, then marked complete
only after every command succeeds; a partial failure leaves it incomplete.
`policy rollback STATE_FILE` renders or applies only recorded inverses from the
declared rollback tools (`userdel`, `groupdel`, `gpasswd`) in reverse order and
refuses a missing, malformed, incomplete or wrong-schema document, a step with
no recorded inverse, an inverse outside those tools, and any irreversible step
before running a command. The state file is caller-controlled and has no tamper
protection; treat it as a record of an apply, not an authorization.

Validation refusals carry an explicit code and field in `--json` error
documents, with control characters removed from parser and entry errors.

## Command dispatch

The entry accepts only `^[a-z][a-z0-9_-]*\z` command names, normalizes the
command path and requires its real path under `scripts/commands/`. A `..` or
`/` in the domain or verb is refused before any file is read.
