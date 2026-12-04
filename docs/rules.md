# How a rule is written

This document describes the parts of a rule that every profile shares: its
concern group, its check tier, and how versions treat rules.

## Concern groups

Each profile table with an ID column has a Group column after it, and each
rule names one concern group there, such as `language-version` or `ui`. The
groups come from the shared list in
[crumbkit/standards](https://github.com/crumbkit/standards), so a report can
show one concern across every language. This repository's CI runs that
repository's `bin/rule-groups` at a pinned commit, and fails when a rule
names no group or names a group the list lacks. To use a new group, add it
to crumbkit/standards first, then move the pin in
[.github/workflows/ci.yml](../.github/workflows/ci.yml).

## Check tiers

Every rule names its check. The tiers run from cheapest to most expensive.

| Tier | Where it runs | Cost |
| --- | --- | --- |
| `lint` | the Swift compiler, in every build | nothing beyond the build |
| `tool` | one command in the pull-request lane | seconds |
| `drift` | a comparison of the project's files with the baseline | seconds |
| `test` | a test that the project writes | the test's runtime |
| `release` | the release script or lane | minutes |
| `review` | a reviewer reading the change | the reviewer's time |

- A rule uses the cheapest tier that can check it.
- A `review` rule moves to a cheaper tier as soon as a tool can check it.
- No drift check ships with these standards yet. Until one does, a reviewer
  checks each `drift` rule against the project's files. The rules are written
  so that a script can check them, and the first project that needs one
  writes it here.
- BASE-6, APP-1 and LIB-2 are `review` rules because no owner check exists.
  They move to `tool` when one ships here.

## Version pins

[profiles/pins.toml](../profiles/pins.toml) says where a project pins its
language version, as BASE-44 states it: the file, the place in the file and
the release's shape. BASE-44 has two pins, `.xcode-version` and
`Package.swift`, and passes only when both hold. trew copies the file into
each index and judges each pin against the project's files. `bin/pins`
describes the keys, and the `pins` job in ci.yml runs its tests.

## Versions

- A rule ID never changes meaning. A withdrawn rule keeps its ID and is
  marked withdrawn.
- A project names the version it follows in `swift-standards.toml`
  ([adoption.md](../adoption.md)). Nothing upgrades a project automatically.
- Each version will be a tag `v<version>` on main once the first version is
  released.
