# resolve Specification

## Purpose

`skill-graft resolve` computes the **Hull**, records its provenance in `skill-graft.lock`, and shows the user why each
**Skill** is in it.

## Requirements

### Requirement: Resolve command

`skill-graft resolve` SHALL compute the **Hull** from `skill-graft.toml`, vendor it into `.apm/skills/` as `deploy`
does, write `skill-graft.lock`, print the tree to standard output and the warnings to standard error, and exit 0. The
**Vendored copies** and the lock SHALL be written together: on any failure, or an interrupt, both keep their bytes. It
SHALL NOT write `skill-graft.toml` or run `apm`. Like `deploy`, it SHALL fail on any git **Source** without `ref`.

#### Scenario: Resolve succeeds

- **WHEN** the user runs `skill-graft resolve` and every **Reference** resolves
- **THEN** it exits 0, `skill-graft.lock` exists, `.apm/skills/` holds one folder per **Hull** **Skill**, and
  `skill-graft.toml` is unchanged

#### Scenario: Resolution error

- **WHEN** a **Reference** matches several other **Sources** and no **Bind**
- **THEN** `resolve` exits non-zero and leaves any existing `skill-graft.lock` and `.apm/skills/` unchanged

#### Scenario: Lock write fails

- **WHEN** vendoring succeeded and writing `skill-graft.lock` fails
- **THEN** `resolve` exits 1 naming the error, and `.apm/skills/` and the lock are byte for byte as before

#### Scenario: First resolve, lock write fails

- **WHEN** the **Package** holds no `.apm/skills/` and no lock, and writing `skill-graft.lock` fails during `resolve`
- **THEN** `resolve` exits 1, and the **Package** holds no `.apm/skills/`, no lock and no `.gitattributes`

### Requirement: Never moves a ref

`resolve` SHALL read each git **Source** at its `ref` exactly, contacting the remote only when that commit is missing
from the cache.

#### Scenario: Upstream moved on

- **WHEN** `ref` names cached commit A and the remote's branch is at B
- **THEN** `resolve` reads A, does not contact the remote, and the lock records A

### Requirement: Lock content

`skill-graft.lock`, a TOML file at `~/.apm/skill-graft/skill-graft.lock` even when `skill-graft.toml` is a symlink,
SHALL record: each declared **Source**'s alias with its URL, `ref` and `subdirectory` when set, or its resolved folder;
each **Hull** **Skill**'s **Skill ID**, whether it is an **Entry**, and a SHA-256 hash of its folder as vendored; the
config's `reference-prefix`, top-level after `version`, only when set; and each edge.

#### Scenario: Symlinked config

- **WHEN** `skill-graft.toml` is a symlink into another folder
- **THEN** `resolve` writes `~/.apm/skill-graft/skill-graft.lock`, and nothing in that other folder

#### Scenario: Hash follows content

- **WHEN** `resolve` runs twice and only a file inside `own/notes` changed in between
- **THEN** only the hash of `own/notes` differs between the two locks

#### Scenario: Subdirectory recorded

- **WHEN** `[sources.cp]` has `git`, `ref` and `subdirectory = "pstack/skills"`, and `[sources.mp]` has no
  `subdirectory`
- **THEN** the lock's table for `cp` holds `subdirectory = "pstack/skills"`, and the one for `mp` holds no
  `subdirectory`

#### Scenario: Reference prefix recorded

- **WHEN** `reference-prefix = "foo:"`
- **THEN** the lock holds `reference-prefix = "foo:"` after `version`, and without the key the lock holds no
  `reference-prefix` and is byte for byte as before

### Requirement: How the lock records a path Source's folder

The lock SHALL record a path **Source**'s resolved folder, in project scope relative to the **Package** when inside the
project root, else its `path` without empty or `.` segments when that starts with `~/` and has no `..` segment, else
absolute.

#### Scenario: Project source inside the project

- **WHEN** in project scope `[sources.own]` has `path = "../../skills"`
- **THEN** the lock records `own`'s path as `../../skills`, the same on every machine

#### Scenario: Project source outside the project

- **WHEN** in project scope `[sources.own]` has `path = "~/skills"`
- **THEN** the lock records `own`'s path as `~/skills`

#### Scenario: Home path normalized

- **WHEN** in project scope `[sources.own]` has `path = "~/skills/"`, `path = "~//skills"` or `path = "~/./skills"`
- **THEN** the lock records `own`'s path as `~/skills`

#### Scenario: Project source under a symlinked home folder

- **WHEN** in project scope `[sources.own]` has `path = "~/skills"`, and `~/skills` is a symlink to a folder outside the
  home folder
- **THEN** the lock records `own`'s path as `~/skills`

#### Scenario: Project source inside the project written with home

- **WHEN** in project scope the project root is `~/repo` and `[sources.own]` has `path = "~/repo/skills"`
- **THEN** the lock records `own`'s path as `../../skills`

#### Scenario: Project source outside the project and home

- **WHEN** in project scope `[sources.own]` has `path = "/opt/skills"`, a relative path leading outside the project
  root, the home folder's `skills` folder written out absolute, `~alice/skills`, `~/../shared`, or `~/x/../skills`
- **THEN** the lock records `own`'s path as the absolute folder

#### Scenario: User source under home

- **WHEN** in user scope `[sources.own]` has `path = "~/skills"`
- **THEN** the lock records `own`'s path as the absolute folder

### Requirement: How the lock records an edge

The lock SHALL record of each edge: from, to, kind (`slash`, `skill-tool` or `prose`), and `bind = true` when a **Bind**
decided it. One edge per from, to, kind and `bind`.

#### Scenario: Edges with kinds

- **WHEN** `mp/tdd` calls `/grilling` and `Skill(notes)`, and `[bind]` has `"mp/notes" = "own/notes"`
- **THEN** the lock holds edges `mp/tdd` → `mp/grilling` of kind `slash`, and `mp/tdd` → `own/notes` of kind
  `skill-tool` with `bind = true`

#### Scenario: Bound and default edge to one skill

- **WHEN** `mp/tdd` calls `/g`, bound by `"mp/g" = "own/notes"`, and `/notes`, resolved by default to `own/notes`
- **THEN** the lock holds two `slash` edges `mp/tdd` → `own/notes`, one with `bind = true`, and the tree shows both

#### Scenario: Prose edge

- **WHEN** `mp/tdd` calls `/grilling` and mentions `` `grilling` ``
- **THEN** the lock holds edges `mp/tdd` → `mp/grilling` of kinds `slash` and `prose`

### Requirement: Lock is deterministic

The same TOML, **Source** contents and **Source** folders SHALL give a byte-identical lock, whenever it is written: no
timestamps, everything sorted except a **Skill**'s `patches`, which keep their apply order. A path **Source**'s folder
recorded absolute and the cache's location are part of the input, so the lock differs across machines whose folders
differ. The lock SHALL be replaced atomically.

#### Scenario: Same input

- **WHEN** `resolve` runs twice with nothing changed
- **THEN** both locks are byte for byte equal

### Requirement: Tree output

`resolve` SHALL print the **Hull** in the style of `cargo tree`: each **Entry** at the top level in TOML order, expanded
there; under each **Skill**, one line per edge naming the **Skill** and the **Reference** as written upstream (`/name`,
`Skill(name)`, `` `name` `` or `name` plus `prose`, plus `bind` when a **Bind** decided it). A **Skill** SHALL be
expanded once, at its first depth-first line; its later lines, and any nested line for an **Entry**, SHALL end in `(*)`
and not expand.

#### Scenario: Tree

- **WHEN** `mp/tdd` calls `/grilling`, `/notes` and `Skill(x)` (bound to `own/x`), and `mp/grilling` calls `/notes` and
  `/tdd`

- **THEN** `resolve` prints

  ```text
  mp/tdd
  ├── mp/grilling (/grilling)
  │   ├── mp/notes (/notes)
  │   └── mp/tdd (/tdd) (*)
  ├── mp/notes (/notes) (*)
  └── own/x (Skill(x), bind)
  ```

### Requirement: Renamed and patched Skills in the tree

In the tree, a renamed **Skill** SHALL be named `<skill id> as <deployed name>` on every line, and a patched one SHALL
be followed by `(patched)` on every line.

#### Scenario: Patches marked

- **WHEN** **Entry** `mp/tdd` calls `/grilling`, `[patches]` names `mp/tdd` and `mp/grilling`, and `[rename]` has
  `"mp/grilling" = "mp-grilling"`

- **THEN** `resolve` prints

  ```text
  mp/tdd (patched)
  └── mp/grilling as mp-grilling (patched) (/grilling)
  ```

### Requirement: Prose edges in the tree

A `prose` edge SHALL have a line in the tree only when vendoring rewrites it: its target's **Deployed name** differs
from the name written.

#### Scenario: Renames marked

- **WHEN** `mp/tdd` calls `/grilling` and mentions `` `grilling` `` and `` `notes` ``, `[rename]` has
  `"mp/tdd" = "mp-tdd"` and `"mp/grilling" = "mp-grilling"`, and `mp/notes` is an unrenamed **Entry**

- **THEN** `resolve` prints

  ```text
  mp/tdd as mp-tdd
  ├── mp/grilling as mp-grilling (/grilling)
  └── mp/grilling as mp-grilling (`grilling`, prose) (*)
  mp/notes
  ```

#### Scenario: Bound prose shown

- **WHEN** **Entry** `mp/tdd` calls `/notes` and mentions `` `notes` ``, `[bind]` has `"mp/notes" = "own/grill"`, and no
  rename names `own/grill`

- **THEN** `resolve` prints

  ```text
  mp/tdd
  ├── own/grill (/notes, bind)
  └── own/grill (`notes`, prose, bind) (*)
  ```

### Requirement: Lock records renames and suggestions

The lock SHALL record each renamed **Hull** **Skill**'s `deployed` name, and each suggested **Skill** with the **Skill
IDs** mentioning it, sorted. Each hash SHALL cover the folder as vendored, after renaming and rewriting, so `resolve`
and `deploy` write the same lock for the same input.

#### Scenario: Renamed skill

- **WHEN** `[rename]` has `"mp/grilling" = "mp-grilling"`
- **THEN** the lock's entry for `mp/grilling` holds `deployed = "mp-grilling"`, and entries of unrenamed **Skills** hold
  no `deployed`

#### Scenario: Suggestion recorded

- **WHEN** `mp/tdd` and `mp/grilling` mention `diagnosing-bugs`, and `mp/diagnosing-bugs` is not in the **Hull**
- **THEN** the lock holds one suggestion `mp/diagnosing-bugs` from `mp/grilling` and `mp/tdd`

#### Scenario: Rename changes the hash

- **WHEN** `resolve` runs, then `[rename]` gets `"mp/grilling" = "mp-grilling"` and it runs again, `mp/tdd` calling
  `/grilling`
- **THEN** the hashes of `mp/grilling` and `mp/tdd` differ between the two locks

#### Scenario: Resolve and deploy agree

- **WHEN** the user runs `resolve`, saves the lock, then runs `deploy --no-apm-install`, with renames declared
- **THEN** both locks are byte for byte equal

### Requirement: Prose suggestions

`resolve` SHALL print, after the tree, each suggested **Skill** with the **Skills** mentioning it and how to accept it
(`skill-graft add <skill id>`, named in the header), sorted, on standard output.

#### Scenario: Suggestion printed

- **WHEN** `mp/tdd` mentions `diagnosing-bugs`, and `mp/diagnosing-bugs` is not in the **Hull**
- **THEN** `resolve` prints, after the tree, a header naming `skill-graft add`, then a line naming `mp/diagnosing-bugs`
  and `mp/tdd`

#### Scenario: No suggestions

- **WHEN** no prose **Reference** points outside the **Hull**
- **THEN** `resolve` prints the tree alone, and `deploy` prints no suggestion line

### Requirement: Deploy and update announce suggestions

`deploy` and `update` SHALL NOT print the prose suggestions, but when there are any SHALL print one line on standard
error, `skill-graft: <n> prose suggestion(s): run skill-graft resolve`; `update` counts those of the new tips.
`deploy --into` SHALL print no such line: `resolve` would rewrite the **Package**'s lock, and the lock in the `--into`
folder lists the suggestions.

#### Scenario: Deploy announces suggestions

- **WHEN** `mp` has `diagnosing-bugs` and `notes`, **Entry** `mp/tdd` mentions `diagnosing-bugs` and `` `notes` `` but
  calls neither, and the user runs `deploy`
- **THEN** stderr holds `skill-graft: 2 prose suggestion(s): run skill-graft resolve`, and stdout no suggestion block

#### Scenario: Deploy into a folder announces none

- **WHEN** **Entry** `mp/tdd` mentions `diagnosing-bugs`, not in the **Hull**, and the user runs `deploy --into <dir>`
- **THEN** stderr holds no `prose suggestion(s)` line, and `<dir>/skill-graft.lock` lists `mp/diagnosing-bugs`

#### Scenario: Update announces suggestions

- **WHEN** at the new tip `mp/tdd` mentions `diagnosing-bugs`, not in the **Hull**, and the user runs `update`
- **THEN** stderr holds `skill-graft: 1 prose suggestion(s): run skill-graft resolve`

### Requirement: An update dry run announces suggestions

After `--dry-run`, whose tips `resolve` cannot see yet, `update` SHALL print
`skill-graft: <n> prose suggestion(s) at the new tips: update, then run skill-graft resolve` in place of the line
"Deploy and update announce suggestions" gives, unless it moves no `ref`: `resolve` then sees the same tips, and the
line is `update`'s.

#### Scenario: Dry run announces suggestions

- **WHEN** the same, with `update --dry-run`
- **THEN** stderr holds `skill-graft: 1 prose suggestion(s) at the new tips: update, then run skill-graft resolve`

#### Scenario: Dry run moving no ref announces suggestions

- **WHEN** `mp/tdd` mentions `diagnosing-bugs`, not in the **Hull**, `mp`'s tip is its `ref`, and the user runs
  `update --dry-run`
- **THEN** stderr holds `skill-graft: 1 prose suggestion(s): run skill-graft resolve`

### Requirement: Lock records upstream folders and patches

The lock SHALL record each **Hull** **Skill**'s `upstream` folder relative to its **Source**'s root, in either
**Scope**: the folder its **Patches** apply to, in the cache export at the `ref` or in a path **Source**. A git
**Source**'s root is the repository's, so `upstream` includes any `subdirectory`. A patched **Skill** SHALL also record
its `patches`, as written in the TOML, in apply order.

#### Scenario: Upstream recorded

- **WHEN** `mp` is a git **Source** at `ref` A and `own` a path **Source**, `mp/tdd` is at `skills/tdd` in `mp` and
  `own/chisel` at `chisel` in `own`, and both are in the **Hull**
- **THEN** `mp/tdd`'s `upstream` is `skills/tdd` and `own/chisel`'s is `chisel`

#### Scenario: Skill at the source root

- **WHEN** a path **Source**'s folder itself holds `SKILL.md`
- **THEN** that **Skill**'s `upstream` is `.`

#### Scenario: Upstream under a subdirectory

- **WHEN** `[sources.cp]` has `subdirectory = "pstack/skills"`, `cp/tdd` is at `pstack/skills/tdd` in the repository,
  and a **Skill** of git **Source** `pl` with `subdirectory = "plugins/chisel"` is that folder itself
- **THEN** `cp/tdd`'s `upstream` is `pstack/skills/tdd`, and the other's is `plugins/chisel`

#### Scenario: Same lock on another machine

- **WHEN** two users with different home folders run `resolve` on the same project **Package**, whose **Sources** are
  git **Sources**, path **Sources** inside the project, and a path **Source** with `path = "~/skills"`, each user's
  holding the same skills
- **THEN** both locks are byte for byte equal

#### Scenario: Patches recorded

- **WHEN** `[patches]` has `"mp/tdd" = ["patches/b.patch", "patches/a.patch"]`
- **THEN** the lock's entry for `mp/tdd` holds `patches = ["patches/b.patch", "patches/a.patch"]`, and entries of
  unpatched **Skills** hold no `patches`

### Requirement: Lock hashes cover patches

Each hash in the lock SHALL cover the folder as vendored, **Patches** applied, so `resolve` and `deploy` write the same
lock for the same input.

#### Scenario: Patch changes the hash

- **WHEN** `resolve` runs, then a patch to `mp/tdd` is declared and it runs again
- **THEN** the hash of `mp/tdd` differs between the two locks, and its `upstream` does not

#### Scenario: Resolve and deploy agree with patches

- **WHEN** the user runs `resolve`, saves the lock, then runs `deploy --no-apm-install`, with patches declared
- **THEN** both locks are byte for byte equal

### Requirement: Lock layout version

The lock SHALL hold `version = 1` for this layout: top-level `version`, `sources`, `skills`, `edges` and `suggestions`;
a **Source** with `git`, `ref` and, when set, `subdirectory`, or `path`; a **Skill** with `id`, `entry`, `upstream`,
`hash`, and when they apply `deployed` and `patches`; an edge with `from`, `to`, `kind`, and `bind` when true; a
suggestion with `id` and `from`. Any change to these keys or their meaning SHALL raise `version`.

#### Scenario: Version 1 keys

- **WHEN** `resolve` writes a lock whose **Hull** has a renamed, patched **Skill** from a git **Source** with a
  `subdirectory`, a plain **Entry** from a path **Source**, a bound edge and a suggestion
- **THEN** the lock has `version = 1` and exactly the keys above

### Requirement: Resolve dry run and diff

`resolve --dry-run` and `resolve --diff-file <file>` SHALL behave as those of the editing commands do, the **Hull diff**
that of the **Vendored copies** against the **Hull** of `skill-graft.toml` as it stands, and the hint
`review: skill-graft resolve --dry-run --diff-file <file>`. Its dry run SHALL say
`dry run: skill-graft.lock and .apm/skills/ not written`. Its file's header's second line SHALL say it compares the
**Vendored copies** against what `skill-graft.toml` as it stands would vendor.

#### Scenario: A ref moved by hand

- **WHEN** the user set `sources.mp.ref` to B by hand, the lock records A, `mp/tdd` changed between them, and the user
  runs `resolve --dry-run --diff-file review.diff`
- **THEN** `mp/tdd`'s source line in `review.diff` names `mp`, A and B

#### Scenario: A patch written by hand

- **WHEN** the user added a **Patch** of `mp/tdd` to `[patches]` by hand and runs
  `resolve --dry-run --diff-file review.diff`
- **THEN** it prints `~ mp/tdd` naming each file the **Patch** changes, `review.diff` holds that text as deployed, and
  `skill-graft.lock` and `.apm/skills/` are unchanged

#### Scenario: Nothing changed

- **WHEN** nothing changed since the lock was written and the user runs `resolve --dry-run`
- **THEN** it prints `hull unchanged`, then its `dry run:` line, and no `review:` line
