<!-- SPDX-FileCopyrightText: 2026 Younes BENMOUSSA <younes.benmoussa@bit-crafts.com> -->

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Security policy

## Reporting a vulnerability

Report a vulnerability privately to **younes.benmoussa@bit-crafts.com**. Do not
open an issue, a pull request or a discussion with the report.

GitHub Security Advisories is the preferred route where the repository exposes
it: open the **Security** tab and choose **Report a vulnerability**. This
private repository does not expose that form, so use email here.

Include the version from `CHANGELOG.md`, the command or file and line, a
reproduction without a real credential, and the impact you believe it has.

## Supported versions

The current `0.1.x` line is supported. A fix ships on `main` after the gate; an
older line is not maintained.

## Trusted PATH

`identity` launches `useradd`, `userdel`, `groupadd`, `gpasswd` and `groupdel`
from `PATH`. A caller-controlled `PATH` runs a different binary with the
caller's privileges; run `identity` with a trusted `PATH`, especially as root.
`sudo`'s `secure_path` is the mitigation for the applied path. The unit and
integration tests use a fake `PATH` deliberately; that is a test facility, not
a user configuration.

## Command dispatch

The entry accepts only `^[a-z][a-z0-9_-]*$` command names, normalizes the
command path and requires its real path under `scripts/commands/`. A `..` or
`/` in the domain or verb is refused before any file is read.
