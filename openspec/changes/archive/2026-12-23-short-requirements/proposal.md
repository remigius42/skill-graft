# Proposal

## Why

OpenSpec now warns of a requirement whose text is over 500 characters, and `validate --strict` fails on a warning. On
2.4.1, 66 of the 215 requirements here are over, in 18 of the 19 specs; the longest has 2654 characters. Nothing
notices: no hook runs `openspec`, and the generated skills in `.claude/` are still those of 1.14.0.

## What Changes

- The 66 requirements are split, or their details moved into scenarios, until each is within 500 characters. What
  skill-graft does, and what the specs demand of it, stays the same.
- A pre-commit hook, `openspec`, runs `openspec validate --all --strict` when a file under `openspec/` or the hook
  config changes, so in CI too. It installs its own OpenSpec 2.4.1: neither it nor CI needs a global `openspec`.
- The generated skills are those of 2.4.1. OpenSpec 2 keeps them in `.agents/skills/`, linked from `.claude/skills/`,
  adds `openspec` and, for the now core `update` workflow, `openspec-update-change`, and drops the `/opsx:*` commands:
  `/openspec-propose` replaces `/opsx:propose`, and so on.
- `AGENTS.md` names the OpenSpec version to use, which the generated skills no longer record; the `check-pins` hook
  fails when it differs from the hook's.

## Capabilities

### New Capabilities

None: tooling and wording.

### Modified Capabilities

None (`skip_specs: true`): the wording of `openspec/specs/` changes, no behavior does. See `design.md`.

## Impact

- `openspec/specs/*/spec.md`: all but `distribution`.
- `.pre-commit-config.yaml`, `.markdownlintignore`, `.cspell.yaml`, `scripts/check_pins.py`, `tests/test_check_pins.py`.
- `.claude/commands/opsx/` (removed), `.claude/skills/openspec*`, `.agents/skills/`.
- `AGENTS.md`, `CONTRIBUTING.md`.
- No `src/` change, and no `CHANGELOG.md` entry: nothing a user sees changes. A bug the review found in
  `update --diff-file` is fixed in a commit of its own, outside this change, with its own entry.
