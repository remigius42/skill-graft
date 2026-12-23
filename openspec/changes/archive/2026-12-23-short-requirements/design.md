# Design

## Context

See `proposal.md` for the motivation. The limit counts a requirement's text up to its first scenario; scenarios have no
limit. Archived changes are not checked for it, and an active change is warned only of an ADDED requirement over it, or
a MODIFIED one that grows past it.

The repository has no `package.json` of its own, only `.github/commitlint/`'s. The OpenSpec skills call a bare
`openspec`, the user's global one.

## Goals / Non-Goals

**Goals:**

- `openspec validate --all --strict` passes, and a commit that breaks it is refused.
- No demand is lost, added or weakened on the way.

**Non-Goals:**

- Archived changes stay as they are: they are a record, and no check reads their length.
- Requirements within the limit are not reworded, but for a citation of a demand that moved.
- The hook does not check the version of the global `openspec`.

## Decisions

**The specs are edited in place, not through deltas.** Deltas would need each of the 66 requirements as a MODIFIED,
RENAMED or ADDED block with every scenario copied, only to be merged unchanged at archive, and the diff that matters,
old wording against new, would show nowhere. In place, `git diff` shows it, one commit per spec. The price: this departs
from the rule that main specs change only at archive, which is fair only because no behavior changes.

**How a requirement is shortened**, in this order:

1. Split it where it states several behaviors, each part with a name of its own and its own scenarios. The part that
   keeps the main behavior keeps the name.
1. Move an example, an edge case or a list of cases into a scenario, if none states it yet.
1. Tighten the wording.

Each demand (a SHALL, SHALL NOT, MAY, limit, exact message or exception) is still there afterwards, in a requirement or
a scenario. Each existing scenario stays, moved with its behavior; its name and steps do not change, but for a citation
(below). New scenarios state only what the old text said. Requirements in `deploy` and `check` cite others of the same
spec by name, and `openspec validate` does not check it. When a cited demand moves to a requirement with another name,
each citation of it is changed to that name, in scenarios and in requirements within the limit too. A demand found to be
wrong or contradicted by the code is reported, not fixed here. Two exceptions, the maintainer's decision. First, the
lists of what the main agent holds, in `check` and `graft-vet`, left out the probe's output, and `graft-vet`'s also the
first line of `vet`'s standard error and a failed reader's exit code, which the same specs let it read or show. Both
lists now name them. Second, `update`'s likely causes now say what it prints: a branch not fetched since it was pushed.
Neither changes behavior.

**The hook is a local one with `language: node`** and `@fission-ai/openspec@2.4.1` in `additional_dependencies`, and
`pass_filenames: false`, as `validate` takes one name at most. pre-commit installs it on the node the config already
pins. Tried in a copy of the repository: it runs, and reports the same 18 specs. Rejected: `language: system`, which
needs a global `openspec` on every machine and in CI, at whatever version; a `package.json` in the root, a second
package manager for one tool.

**`AGENTS.md` states the version**, as the install command `npm install -g @fission-ai/openspec@2.4.1`. The skills need
that global CLI, and 2.x no longer writes a version into them. It is a pair in `check_pins.py`, as every version pinned
twice is.

**The skills are regenerated with `openspec update`**, not by hand. Which ones it writes depends on the global profile
of whoever runs it: `update` is a core workflow in 2.x, and a custom profile without it gets a note and no
`openspec-update-change`. The maintainer's profile has it. `.agents/` joins `.claude/` in the pre-commit `exclude`, in
`.markdownlintignore` and in cspell's `ignorePaths`, as it is generated too.

**The hook comes last**, after the specs pass; before, it would refuse every commit of a spec.

## Risks / Trade-offs

- [A demand gets lost in a split] → One commit per spec. Each task compares old and new demand by demand, both ways, so
  that none is added either, and checks that every old scenario is there unchanged.
- \[The security-relevant specs, `check`, `cli`, `config`, `deploy`, `edit`, `git-sources`, `graft-vet`,
  `hidden-characters`, `patches`, `skill-discovery`, `update` and `vet`, lose an exception that matters\] → Same
  comparison, and these twelve are read again by an agent that sees only the old and new text.
- [The hook adds a download on first use, and to CI] → pre-commit caches it.
- \[Whoever types `/opsx:*` finds it gone\] → `openspec update` removes the commands; the skills hold the same
  workflows.
- \[Bumping OpenSpec takes hand work: `autoupdate` and Dependabot skip `additional_dependencies`\] → `check-pins` names
  the other side, and `CONTRIBUTING.md` lists the steps.
