# AGENT.md — robotsix-modules

This repo follows the [robotsix stack standards](https://github.com/damien-robotsix/robotsix-standards).

## Package identity

`robotsix-modules` is a **pure validation + CLI library**. It provides
JSON-Schema-driven module-taxonomy validation for robotsix projects. There is
**no server, no LLM calls, no database** — agents must not propose adding web
frameworks, ORMs, or LLM dependencies.

## Testing conventions

Tests live under `tests/` mirroring the source layout:

```
src/robotsix_modules/validation/…   →  tests/validation/…
src/robotsix_modules/cli/…          →  tests/cli/…
```

Run the suite with:

```bash
pytest
```

The `check-registration` CLI subcommand (`robotsix-modules check-registration`)
validates that every tracked source and test file is registered in
`docs/modules.yaml`. This check is enforced in CI — any new source module
**must** be registered there.

> **Rule:** Any hook added to `.pre-commit-hooks.yaml` must ship with
> structural self-tests in `tests/cli/test_pre_commit_hook.py` (asserting
> `id`, `name`, `entry`, `description`, `language: python`,
> `files`/`types_or`, and entry-to-`[project.scripts]` match), plus a
> `pre-commit try-repo` integration test so the published manifest is
> exercised the way downstream remote-repo consumers use it.

## Configuration

No `BaseSettings`, no env vars, no YAML config files. The only config surface is
CLI flags on the `robotsix-modules` console script.

## Delegation — YAML I/O

Use `robotsix_modules._yaml` for all YAML I/O:
- `read_yaml_file(path)` — load and parse a YAML file.
- `write_yaml_file(path, data)` — serialize a mapping and write it to a file.
- `dump_yaml(data)` — serialize a mapping to a YAML string.

All YAML dump options (flow style, key ordering, Unicode handling) are
centralized in these helpers to ensure consistency across reads and writes
and prevent serialization drift. Agents must **not** add a second YAML
parser or call `yaml.dump` directly.

## CI invariants

The `.pre-commit-config.yaml` runs: `ruff` (lint + format), `mypy` (type
check), `bandit` (SAST), `detect-secrets` (secrets detection), `zizmor`
(workflow audit), `vulture` (dead code), `validate-module-taxonomy` (validates
`docs/modules.yaml` against the bundled JSON Schema), `validate-pyproject`,
`mdformat` + `markdownlint-cli2` (Markdown formatting/linting), and the
`pre-commit-hooks` suite (trailing-whitespace, end-of-file-fixer, check-yaml,
check-toml, check-merge-conflict, check-added-large-files, detect-private-key,
check-json, debug-statements).

The CI pipeline (`.github/workflows/ci.yml`) additionally enforces: coverage
threshold, `check-registration` via a dedicated `check-registration` job,
version consistency across `pyproject.toml` / `CHANGELOG.md` / `README.md` /
`SECURITY.md`, a smoketest wheel install, and a `uv audit` / SBOM step.

> **Rule:** Never let `[tool.coverage.report] fail_under` in `pyproject.toml`
> drift from the `coverage-threshold` input passed to the `python-ci.yml`
> `check` job in `.github/workflows/ci.yml` — when changing one, update the
> other to the same value so the local `pytest --cov` gate always reproduces
> the CI gate.

Any new source or test file must pass all of these gates.

## Project layout

- `.pre-commit-hooks.yaml` — pre-commit hook manifest at the repo root. When
  this repo provides a pre-commit hook with an `id:` defined in
  `.pre-commit-config.yaml`, ship a `.pre-commit-hooks.yaml` so downstream users
  can consume it as a remote pre-commit source
  (`repo: https://github.com/damien-robotsix/robotsix-modules`) rather than
  requiring a `repo: local` / `language: system` setup. Every hook entry in
  `.pre-commit-hooks.yaml` must use `language: python` (not `language: system`).
- Dogfood: the repo's own `.pre-commit-config.yaml` uses a `repo: local`
  entry (`language: system`) for `validate-module-taxonomy` instead of
  `repo: .` — Dependabot's pre-commit updater cannot parse a `repo: .`
  entry and crashes (`Excon::Error::InvalidParameter`). The canonical hook
  definition stays in `.pre-commit-hooks.yaml` for remote-repo consumers.

## Docs conventions

- `docs/modules.yaml` — the canonical module registry. Every logical module
  lists its file paths and dependencies.
- `docs/schema-reference.md` — documents the YAML schema that `modules.yaml`
  must follow.
- Keep these two files in sync: if the schema changes, update the reference doc.
