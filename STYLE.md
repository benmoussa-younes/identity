# Style

The formatter and the linter own the layout; this file records the choices.

## Scripts

- `scripts format` is the canonical layout: LF, a final newline, no BOM, no
  tab, no trailing space, four spaces per open brace.
- `scripts check --deny-warnings` must pass; a module is checked with
  `--module`.
- A module exports `public` functions, records and enums only and has no
  statement at load time.
- An import is a relative path with the `.scs` suffix.
- A `result` is consumed by an explicit `match`; a read returns a default, a
  write returns the result.
- A name is a full English word; a boolean is `success` or `token_found`, never
  `is_*`.

## Markdown

- `mdformat` is the formatter; the CI runs `mdformat --check .`.
- One `#` title per document; one sentence per paragraph where possible.
- A path, an identifier, a command and a commit stay in English.

## YAML

- Two spaces per indent; no trailing space; a final newline.
- The workflow uses the least privilege (`permissions: contents: read`).
