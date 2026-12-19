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

The current `0.1.x` line is supported. A fix ships on `main` after the gate; an
older line is not maintained.

## Trusted PATH

`identity` launches `useradd`, `userdel`, `usermod`, `groupadd`, `gpasswd`,
`groupdel`, `chmod`, `chown`, `getent` and `pgrep` from `PATH`. A caller-controlled
`PATH` runs a different binary with the caller's privileges; run `identity`
with a trusted `PATH`, especially as root.
`sudo`'s `secure_path` is the mitigation for the applied path. The unit and
integration tests use a fake `PATH` deliberately; that is a test facility, not
a user configuration.

With `--apply` as root, the tool is resolved first and refused unless it lives
in `/usr/sbin`, `/usr/bin`, `/sbin` or `/bin`. The tool is resolved again at
launch, because the request target stays literal; a writable directory earlier
in `PATH` leaves that window, so `secure_path` remains the mitigation.

## Command dispatch

The entry accepts only `^[a-z][a-z0-9_-]*\z` command names, normalizes the
command path and requires its real path under `scripts/commands/`. A `..` or
`/` in the domain or verb is refused before any file is read.
