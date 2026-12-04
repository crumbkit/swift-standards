# Lanes

This document lists the checks that run on every pull request of a project
that adopts swift-standards, and the checks that run on a schedule or at
release.

## Pull-request lane

Every project runs these steps on each pull request (BASE-13). CI and the
project's `bin/` scripts use the same step names, so a failure reads the same
in both places. `bin/lint` runs `format` and `build`, and
`bin/test` runs `tests`, so a person or an agent runs the lane before a push
with two commands.

Within one job the steps run cheapest first, so a pull request fails as early
as it can. `format` and `workflows` read only the source and run
before anything resolves or builds. A project may split the steps across
parallel jobs instead.

| Step | Command | Runs when |
| --- | --- | --- |
| `format` | `swift format lint --strict --recursive .` | always |
| `workflows` | `zizmor .` | the project has `.github/workflows/` |
| `build` | `swift build --force-resolved-versions --build-tests -Xswiftc -warnings-as-errors` | always |
| `tests` | `swift test --force-resolved-versions --skip-build` | always |
| `apps` | `xcodebuild build` for each app scheme, with `-onlyUsePackageVersionsFromResolvedFile`, `CODE_SIGNING_ALLOWED=NO` and `SWIFT_TREAT_WARNINGS_AS_ERRORS=YES` | the project adopts `app` |
| `ui-tests` | `xcodebuild test` of the UI test scheme on a simulator | the project adopts `app` (APP-6); the `lanes` decision may move it to another lane |
| `platforms` | `xcodebuild build` of each library scheme for each platform in `Package.swift` | the project adopts `library` (LIB-3) |

[templates/ci.yml](../templates/ci.yml) runs these steps in this order.

## Scheduled and release checks

These checks run outside the pull-request lane, because their result can
change while the project does not.

| Check | Command | Runs |
| --- | --- | --- |
| `advisories` | Dependabot security alerts on the repository; the release script refuses to build while one is open | when GitHub publishes an advisory, and in the release script (BASE-15) |
| `notarize` | `xcrun notarytool submit --wait`, `xcrun stapler staple`, `spctl --assess` | in the release script of a Mac app shipped outside the App Store (DIST-6) |
| `api` | `swift package diagnose-api-breaking-changes <last tag>` | in the release lane of a library (LIB-4) |
