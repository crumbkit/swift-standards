# Toolchain

This document holds the toolchain facts that rules cite.

## Toolchain facts

These facts were checked against primary sources on 2026-10-30. A rule that
depends on one cites it.

- Swift 6.4 is the current release (swift.org, 15 September 2026). The Swift
  6 language mode makes data-race checking complete and its findings errors.
- Swift 6.2 added per-target default isolation, `.defaultIsolation(MainActor.self)`
  in a package and `SWIFT_DEFAULT_ACTOR_ISOLATION` in Xcode (SE-0466), and
  `@concurrent` with the `NonisolatedNonsendingByDefault` upcoming feature
  (SE-0461). Xcode's `SWIFT_APPROACHABLE_CONCURRENCY` setting turns on that
  feature set.
- Swift 6.2 added `treatAllWarnings(as:)` and `treatWarning(_:as:)` to
  package manifests (SE-0480). Swift 6.4 added `@diagnose(group, as:
  ignored, reason:)`, which changes one warning group's level inside one
  declaration (SE-0522).
- `withDeadline`, an absolute time limit for an async operation (SE-0526), is
  accepted but not in Swift 6.4. BASE-27 marks the gap.
- Swift 6 toolchains include swift-format, run as `swift format`. A
  `.swift-format` file applies to the files in its directory and below.
  `// swift-format-ignore: Rule` skips one rule for the next declaration or
  statement, and `// swift-format-ignore-file: Rule` skips it for the file.
- Swift Testing and XCTest run side by side in one `swift test` run. Since
  Swift 6.4, `#expect` works inside XCTest and `XCTAssert` inside Swift
  Testing (ST-0021). Swift Testing has no UI automation or performance
  metrics API, so those tests stay on XCTest.
- Swift 6.4 builds packages with Swift Build by default.
- `XCUIApplication.performAccessibilityAudit()` audits the screen on display
  for contrast, Dynamic Type, hit regions, clipped text and missing
  descriptions (Xcode 15 and later).
