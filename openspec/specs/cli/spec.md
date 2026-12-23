# cli Specification

## Purpose

How the user learns and invokes the `skill-graft` commands: help for each command, the `help` command, and what a
mistyped command line does.

## Requirements

### Requirement: Help on every command

`skill-graft -h`, `skill-graft --help` and `-h`/`--help` after any command SHALL print that level's usage, a description
in the glossary's terms, and each argument and option with its meaning, to standard output, and exit 0 without reading
`skill-graft.toml`. The top level SHALL list every command with a one-line summary.

#### Scenario: Top-level help

- **WHEN** the user runs `skill-graft --help`
- **THEN** it exits 0 and lists `init`, `resolve`, `deploy`, `update`, `why`, `tree`, `add`, `remove`, `rename`, `bind`,
  `unbind` and `help`, each with a summary

#### Scenario: Command help

- **WHEN** the user runs `skill-graft add --help` in a folder with no `~/.apm/skill-graft/`
- **THEN** it exits 0 and describes `<skill-id>` as a **Skill ID** and what `add` writes

### Requirement: Help command

`skill-graft help` SHALL print what `skill-graft --help` prints; `skill-graft help <command>` SHALL print what
`skill-graft <command> --help` prints. `help` with an unknown command SHALL be a usage error.

#### Scenario: Same text

- **WHEN** the user runs `skill-graft help tree` and `skill-graft tree --help`
- **THEN** both exit 0 with the same output

#### Scenario: Unknown topic

- **WHEN** the user runs `skill-graft help nope`
- **THEN** it exits 2, naming `nope` and listing the commands on standard error

### Requirement: Usage errors

No command, an unknown command, a missing or extra argument, or an unknown option SHALL print the usage and the error to
standard error and exit 2, distinct from the exit 1 of a failing command. An argument of the right count but an invalid
value, such as a malformed **Skill ID**, SHALL be a failing command (exit 1). No command and an unknown command SHALL
also list the commands.

#### Scenario: Unknown command

- **WHEN** the user runs `skill-graft explain`
- **THEN** it exits 2, and standard error names `explain` and lists the commands

#### Scenario: No command

- **WHEN** the user runs `skill-graft`
- **THEN** it exits 2, and standard error lists the commands

#### Scenario: Missing argument

- **WHEN** the user runs `skill-graft rename mp/tdd`
- **THEN** it exits 2, naming the missing `name`

### Requirement: Version

`skill-graft --version` SHALL print `skill-graft <version>` on one line to standard output and exit 0, without reading
`skill-graft.toml`. Installed from anywhere but a git repository, it SHALL print the version only.

#### Scenario: Release

- **WHEN** skill-graft 0.2.0 was installed from a package index, a local folder or an archive, and the user runs
  `skill-graft --version`
- **THEN** it exits 0 and prints `skill-graft 0.2.0`

#### Scenario: Other version control

- **WHEN** skill-graft 0.2.0 was installed from a Mercurial or Subversion repository
- **THEN** it prints `skill-graft 0.2.0`

#### Scenario: Broken package

- **WHEN** the nearest `.apm/skill-graft/skill-graft.toml` is not valid TOML, and the user runs `skill-graft --version`
- **THEN** it exits 0 and prints the version

#### Scenario: Listed in help

- **WHEN** the user runs `skill-graft --help`
- **THEN** it lists `--version`

### Requirement: Version of a git install

Installed from a git repository, the version `skill-graft --version` prints SHALL be followed by the revision asked for
and the commit installed, abbreviated to seven characters: `(<revision> @ <commit>)`, or `(<commit>)` when no revision
was asked for, the revision is not printable ASCII without spaces, or the revision is that commit, in full or
abbreviated to seven or more characters. A commit that is not a hexadecimal hash of seven or more digits SHALL add
nothing.

#### Scenario: Git install without a revision

- **WHEN** skill-graft 0.2.0 was installed from `git+https://github.com/remigius42/skill-graft` at commit `e294a0e…`,
  and the installer recorded no revision
- **THEN** it prints `skill-graft 0.2.0 (e294a0e)`

#### Scenario: Git install at a branch

- **WHEN** skill-graft 0.2.0 was installed from `git+https://github.com/remigius42/skill-graft@main` at commit
  `e294a0e…`
- **THEN** it prints `skill-graft 0.2.0 (main @ e294a0e)`

#### Scenario: Git install at a commit

- **WHEN** skill-graft 0.2.0 was installed from `git+https://github.com/remigius42/skill-graft@` followed by the full or
  a short hash of commit `e294a0e…`
- **THEN** it prints `skill-graft 0.2.0 (e294a0e)`

#### Scenario: Revision that is not printable ASCII without spaces

- **WHEN** skill-graft 0.2.0 was installed from git at commit `e294a0e…`, and the installer recorded the revision `main`
  followed by a newline and `foo`, one holding an escape character, `ブランチ`, or `main @ abc1234`
- **THEN** it prints `skill-graft 0.2.0 (e294a0e)` on one line

#### Scenario: Commit that is not a hash

- **WHEN** skill-graft 0.2.0 was installed from git, and the installer recorded the commit `abc) x`, or one holding an
  escape character
- **THEN** it prints `skill-graft 0.2.0`

### Requirement: Version on a damaged installation

`skill-graft --version` SHALL exit 0 whatever the installation holds. When the installer's record of where it came from
cannot be read or parsed, it SHALL print the version only. When no installed metadata is found, or it cannot be read or
decoded, or its version, stripped of surrounding whitespace, is missing or not printable ASCII without spaces, the
version SHALL read `unknown`, followed by the commit as for any version.

#### Scenario: Unreadable record

- **WHEN** skill-graft 0.2.0 is installed, and its `direct_url.json` is a symlink loop, sits on a failing disk, or holds
  JSON nested too deeply to parse
- **THEN** `skill-graft --version` exits 0 and prints `skill-graft 0.2.0`

#### Scenario: Not installed

- **WHEN** skill-graft runs from its source folder without installed metadata, and the user runs `skill-graft --version`
- **THEN** it exits 0 and prints `skill-graft unknown`

#### Scenario: Unreadable metadata

- **WHEN** skill-graft's installed metadata cannot be read, is not UTF-8, names no version, or names one holding a
  newline or a space, such as `0.2.0 (main @ abc1234)`
- **THEN** `skill-graft --version` exits 0 and prints `skill-graft unknown`

#### Scenario: Version padded with whitespace

- **WHEN** skill-graft's installed metadata names the version `0.2.0` with a space before and after it
- **THEN** `skill-graft --version` prints `skill-graft 0.2.0`

#### Scenario: Unknown version from git

- **WHEN** skill-graft's installed metadata names no version, and it was installed from git at `main`, commit `e294a0e…`
- **THEN** `skill-graft --version` prints `skill-graft unknown (main @ e294a0e)`

### Requirement: Warnings come last

Every command SHALL print its warnings, those about `skill-graft.toml` and those about the **Hull**, on standard error
after everything else it prints, its notices and APM's output included, and only its error line, if it fails, after
them. A command that fails after it read the config or computed the **Hull** SHALL still print the warnings found so
far. Each warning SHALL be printed once. An edit that changes no value SHALL print none, as the edit spec has it print
only its notices.

#### Scenario: Resolve

- **WHEN** an **Entry** calls `/foo`, no **Source** has `foo`, and the user runs `skill-graft resolve`
- **THEN** the `/foo` warning is printed after the tree and the suggestions

#### Scenario: Deploy

- **WHEN** an **Entry** calls `/foo`, no **Source** has `foo`, and the user runs `skill-graft deploy`
- **THEN** the `/foo` warning is printed after APM's output

#### Scenario: Update

- **WHEN** an **Entry** calls `/foo` at the new tip, no **Source** has `foo`, and the user runs
  `skill-graft update --dry-run`
- **THEN** the `/foo` warning is printed after the **Hull diff** and the `dry run:` line

#### Scenario: Edit with a notice

- **WHEN** `mp/tdd` reaches `mp/grilling`, `mp/tdd` calls `/foo`, no **Source** has `foo`, and the user runs
  `skill-graft add mp/grilling`
- **THEN** the `/foo` warning is printed after the tree and after the notice that `mp/grilling` was already in the
  **Hull**

#### Scenario: Config warning

- **WHEN** a path **Source** lies inside a folder APM deploys to and the user runs `skill-graft resolve`
- **THEN** the warning naming it is printed after the tree, not before

#### Scenario: Edit fails before resolving

- **WHEN** a path **Source** `own` lies inside a folder APM deploys to and the user runs `skill-graft unbind own/x`,
  which is not bound
- **THEN** the warning naming `own` is printed, then the error, and the command exits 1

#### Scenario: Failing command

- **WHEN** an **Entry** calls `/foo`, no **Source** has `foo`, and `skill-graft.lock` cannot be written during
  `skill-graft resolve`
- **THEN** the `/foo` warning is printed, then the error line, and the command exits 1

#### Scenario: Edit that changes nothing

- **WHEN** a path **Source** `own` lies inside a folder APM deploys to, `own/chisel` is an **Entry**, and the user runs
  `skill-graft add own/chisel`
- **THEN** only the notice that `own/chisel` is already an entry is printed, and the command exits 0

### Requirement: Closed standard output

When the reader of standard output closes it before a command, `help`, `--version` and `--help` included, has written
everything, the command SHALL still print its warnings on standard error, then its error line. A command that failed for
its own reason SHALL report that error; one that did not SHALL report the closed output. Either SHALL exit 1, and Python
SHALL print nothing of its own.

#### Scenario: Warnings survive

- **WHEN** an **Entry** calls `/foo`, no **Source** has `foo`, and the user runs `skill-graft tree` into a pipe whose
  reader has closed it
- **THEN** the `/foo` warning is printed, then the error line naming the broken pipe, and the command exits 1

#### Scenario: The command's own error wins

- **WHEN** an **Entry**'s **Skill** holds hidden characters and the user runs `skill-graft tree` into a pipe whose
  reader has closed it
- **THEN** the hidden-characters error is printed, not the broken pipe, and the command exits 1

#### Scenario: No Python output

- **WHEN** the user runs `skill-graft tree` into a pipe whose reader has closed it
- **THEN** standard error holds no `Exception ignored` line, and the exit code is 1, not 120

#### Scenario: Help, version and argparse's help

- **WHEN** the user runs `skill-graft help`, `skill-graft --version`, `skill-graft --help`, or
  `skill-graft tree --help`, into a pipe whose reader has closed it
- **THEN** the error line naming the broken pipe is printed, with no `Exception ignored` line, and the command exits 1

### Requirement: Started with standard output closed

Started with standard output closed, a command, `help`, `--version` and `--help` included, SHALL print its warnings and
exit as it would with standard output open.

#### Scenario: Closed from the start

- **WHEN** an **Entry** calls `/foo`, no **Source** has `foo`, and the user runs `skill-graft tree >&-`
- **THEN** the `/foo` warning is printed, no traceback, and the command exits 0

### Requirement: Supported platforms

skill-graft SHALL run on Linux and macOS, and on Windows through WSL, which is Linux. On native Windows, every command
line SHALL print one error line saying Windows is unsupported and to run it in WSL, to standard error, and exit 1, with
no traceback and nothing on standard output. This takes precedence over every other requirement of this capability,
including the exit codes of help, `--version` and usage errors.

#### Scenario: Native Windows

- **WHEN** the user runs `skill-graft resolve` on native Windows
- **THEN** standard output is empty, standard error holds only the error line naming WSL, no traceback, and the command
  exits 1

#### Scenario: Help and version on native Windows

- **WHEN** the user runs `skill-graft help`, `skill-graft --help` or `skill-graft --version` on native Windows
- **THEN** standard output is empty, standard error holds only the error line naming WSL, and the command exits 1, not 0

#### Scenario: Usage errors on native Windows

- **WHEN** the user runs `skill-graft`, `skill-graft explain` or `skill-graft --bogus` on native Windows
- **THEN** standard output is empty, standard error holds only the error line naming WSL, and the command exits 1, not 2

#### Scenario: Linux and macOS

- **WHEN** the user runs `skill-graft --version` on Linux or macOS
- **THEN** it prints the version and exits 0

### Requirement: Options spelled in full

Every option SHALL be given by its full name: a prefix of an option, even one only it starts with, SHALL be a usage
error (exit 2) naming it, reported before the **Package** is looked for.

#### Scenario: Prefix of an option

- **WHEN** the user runs `skill-graft update --dry`
- **THEN** it exits 2 naming `--dry`, and nothing is read or written

#### Scenario: Full name

- **WHEN** the user runs `skill-graft update --dry-run`
- **THEN** it runs as a dry run

### Requirement: Former names refused

`build`, `--no-install` and `--diff`, renamed to `deploy`, `--no-apm-install` and `--diff-file`, SHALL be usage errors
(exit 2) like any unknown command or option, with no alias and no deprecation notice.

#### Scenario: Old command

- **WHEN** the user runs `skill-graft build`
- **THEN** it exits 2 naming `build` and listing `deploy` among the commands, and nothing is written

#### Scenario: Old install option

- **WHEN** the user runs `skill-graft deploy --no-install`
- **THEN** it exits 2 naming `--no-install`, and `apm` is not run

#### Scenario: Old diff option

- **WHEN** the user runs `skill-graft update --dry-run --diff review.diff`
- **THEN** it exits 2 naming `--diff`, and `review.diff` is not written

### Requirement: Error output shows no hidden characters

Every error line, warning and notice skill-graft prints on standard error, and the reason `update` prints on standard
output when it has no previous **Hull** to compare, SHALL write each unprintable character and each **Hidden character**
escaped as in a Python string literal: a line feed as `\n`, an escape as `\x1b`, a bidi override as `\u` and its code
point. "What escaping leaves as it is" names the exception.

#### Scenario: Terminal escape in a link name

- **WHEN** a **Hull** **Skill** holds a symlink named `a`, a line feed, then `\x1b[31mok` (an escape), leading outside
  the **Skill**, and the user runs `skill-graft resolve`
- **THEN** the command exits non-zero, its error one line naming `a\n\x1b[31mok` as pointing outside the **Skill**, with
  no line feed in the name and no escape character

#### Scenario: Unreadable file named with a line break

- **WHEN** a **Hull** **Skill** holds an unreadable file named `a`, a line feed, then `skill-graft: done`
- **THEN** the command exits non-zero, its error one line naming `a\nskill-graft: done`

#### Scenario: git's message passed on

- **WHEN** a **Patch** changes a file whose name holds an escape, which the **Upstream** folder no longer has, so git
  refuses it whole
- **THEN** the error passes on git's message, holding no escape character

#### Scenario: No previous hull to compare

- **WHEN** a git **Source**'s locked ref holds a symlink named `a`, a line feed, then `\x1b[31mok`, leading to no file,
  and a later commit removes it, and the user runs `skill-graft update`
- **THEN** its line `no previous hull to compare (…)` is one line naming `a\n\x1b[31mok`, with no escape character

### Requirement: What escaping leaves as it is

Where "Error output shows no hidden characters" escapes, only the line breaks skill-graft itself puts between the lines
of one message SHALL be printed as line breaks. Text that holds no unprintable and no **Hidden character** SHALL print
as before.

#### Scenario: Lines of one message kept

- **WHEN** two of a patch's three hunks no longer apply
- **THEN** the error prints `patches do not apply:` and each failing hunk on a line of its own, as before

#### Scenario: Safe names unchanged

- **WHEN** a **Hull** **Skill** in a path **Source** under `My Skills` holds `notes.md` as a symlink leading outside it
- **THEN** the error names `My Skills` and `notes.md` as they are
