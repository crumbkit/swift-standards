# swift-standards

These are the rules that Luke Randall's Swift apps and packages follow. They
cover apps for iPhone, iPad and Mac built with SwiftUI, and the Swift
packages those apps are made of. They are opinionated on purpose. Each rule
says what to do, gives a reason when the reason is not obvious, and names the
cheapest check that enforces it.

The rules are a draft. Nothing here is versioned or tagged yet.

[rust-standards](https://github.com/crumbkit/rust-standards) is the
companion set for Rust projects. The rules that apply to any language, such
as test-first, the simplest design that works and a module diagram in every
plan, say the same thing in both.

## Index

```text
README.md                        what the standards are, this index and the profiles
DOCS.md                          the index of the docs, which AGENTS.md links
docs/
├── lanes.md                     the pull-request lane, and the scheduled and release checks
├── rules.md                     concern groups, check tiers, version pins, versions
└── toolchain.md                 toolchain facts that rules cite
.github/workflows/ci.yml         this repository's CI, which checks each rule's group, checks this repository's Python, runs the tests, judges the docs tree and uploads its compliance report
.github/dependabot.yml           the weekly pull requests that move this repository's pins
bin/pins                         checks profiles/pins.toml, and judges its pins against a project with --project
pyproject.toml                   the Python checks of bin/pins, which follow crumbkit/python-standards (python-standards.toml)
tests/
├── own-pins/                    projects that this repository's pins are judged against
├── pins/                        pins.toml fixtures for tests/pins.sh
├── pins.sh                      tests bin/pins and checks profiles/pins.toml
├── test_python_files.py         checks that pyproject.toml names every Python script
├── test_compliance_jobs.py      checks the [[job]] entries of standards.toml and the compliance job that passes their results to trew
├── test_ci_python.py            checks that each CI job that runs Python installs the release .python-version names
└── pins.expected                the pins this repository's pins.toml names
AGENTS.md                        rules for editing this repository
adoption.md                      the swift-standards.toml format
profiles/
├── base.md                      BASE-*  every project
├── app.md                       APP-*   SwiftUI apps for iPhone, iPad or Mac
├── distribution.md              DIST-*  apps that ship signed builds to people
├── library.md                   LIB-*   packages that other packages depend on
└── pins.toml                    where a project pins its language version (BASE-44), which trew reads
baseline/
├── swift-settings.swift         the Swift settings every package target uses
├── app.xcconfig                 the build settings every Xcode target uses
├── swift-format.json            .swift-format for every project
└── swift-format-library.json    .swift-format for the sources of a library
templates/
├── ci.yml                       a GitHub Actions workflow that runs the lanes in docs/lanes.md
├── dependabot.yml               weekly and security updates of every pin Dependabot can move (BASE-12, REPO-2 to REPO-4)
├── project.yml                  an XcodeGen spec for an iPhone and Mac app (BASE-9)
└── xcode-version                the exact Xcode pin, copied to .xcode-version (BASE-44)
examples/
└── tallykeeper.toml             a worked adoption map for a small iPhone and Mac app
```

## Profiles

- A project adopts `base` and every other profile that describes it.
- A project ignores the rules of a profile it does not adopt.
- A project may use a baseline file from a profile it does not adopt, such
  as `swift-format-library.json`. Using the file adopts none of that
  profile's rules.

## Licence

These standards are available under either the [MIT licence](LICENSE-MIT)
or the [Apache License, Version 2.0](LICENSE-APACHE), at your option.
