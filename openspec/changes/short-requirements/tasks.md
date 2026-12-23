# Tasks

One commit per task. For each spec in group 2, "verify" means: `openspec validate <spec> --type spec --strict` passes;
every scenario of the old file, name and steps, is in the new one unchanged, but for a changed citation, and as often
(compared by a throwaway script, as some names occur twice in a file); and, comparing the two side by side, each demand
of the old text is found in the new, and each demand of the new, new scenarios included, in the old; and each citation,
in any spec, of a requirement that was split names the one that now holds the cited demand (`design.md` says how to
shorten). The number is how many requirements are over the limit.

## 1. OpenSpec 2.4.1

- [x] 1.1 `build(openspec): regenerate the skills with OpenSpec 2.4.1`: `openspec update`; `.agents/` in the `exclude`
  of `.pre-commit-config.yaml`, in `.markdownlintignore` and in `ignorePaths` of `.cspell.yaml`; the comments of the
  first two and `AGENTS.md`'s line on `.claude/` name `.agents/` and `openspec update` too, and no commands; verify
  `grep -rn generatedBy .claude/skills/openspec* .agents` finds nothing, each `.claude/skills/openspec*` link resolves,
  `openspec-update-change` among them, and a second `openspec update` prints no note of a missing core workflow

## 2. Requirements within 500 characters

- [x] 2.1 `docs(specs): shorten check's requirements` (12); verify, then a fresh agent compares old and new
- [x] 2.2 `docs(specs): shorten graft-vet's requirements` (6); verify, then a fresh agent compares old and new
- [x] 2.3 `docs(specs): shorten hidden-characters' requirements` (2); verify, then a fresh agent compares old and new
- [x] 2.4 `docs(specs): shorten vet's requirement` (1); verify, then a fresh agent compares old and new
- [x] 2.5 `docs(specs): shorten deploy's requirements` (8); verify, then a fresh agent compares old and new
- [x] 2.6 `docs(specs): shorten update's requirements` (6); verify, then a fresh agent compares old and new
- [x] 2.7 `docs(specs): shorten edit's requirements` (5); verify, then a fresh agent compares old and new
- [x] 2.8 `docs(specs): shorten explain's requirements` (4); verify
- [x] 2.9 `docs(specs): shorten hull's requirements` (4); verify
- [x] 2.10 `docs(specs): shorten resolve's requirements` (4); verify
- [x] 2.11 `docs(specs): shorten cli's requirements` (3); verify, then a fresh agent compares old and new
- [x] 2.12 `docs(specs): shorten git-sources' requirements` (3); verify, then a fresh agent compares old and new
- [x] 2.13 `docs(specs): shorten config's requirements` (2); verify, then a fresh agent compares old and new
- [x] 2.14 `docs(specs): shorten skill-discovery's requirements` (2); verify, then a fresh agent compares old and new
- [x] 2.15 `docs(specs): shorten patches' requirement` (1); verify, then a fresh agent compares old and new
- [x] 2.16 `docs(specs): shorten init's requirement` (1); verify
- [x] 2.17 `docs(specs): shorten renames' requirement` (1); verify
- [x] 2.18 `docs(specs): shorten scope's requirement` (1); verify

## 3. The hook

- [x] 3.1 `build(openspec): validate the specs in a hook`: the `openspec` hook in `.pre-commit-config.yaml`
  (`language: node`, `@fission-ai/openspec@2.4.1`, `validate --all --strict --no-interactive`, `pass_filenames: false`,
  `files` matching `openspec/` and the hook config, telemetry off); verify `uv run pre-commit run openspec --all-files`
  passes with no `openspec` on `PATH`, and fails with a requirement made longer than 500 characters
- [x] 3.2 `build(openspec): check the OpenSpec version named in AGENTS.md`: test-first in `tests/test_check_pins.py`, a
  pair in `scripts/check_pins.py` of the hook's version and `AGENTS.md`'s; `AGENTS.md` gives the install command and the
  500-character limit, and joins the `files` of the `check-pins` hook; `CONTRIBUTING.md` (Tooling) lists the pair and
  the steps of a bump; verify `uv run pytest tests/test_check_pins.py` passes, and `check-pins` fails when one side
  differs
