# 1. No ComposableArchitecture dependency

## Context

BrzzUtils depended on `swift-composable-architecture` and, through it, resolved
`Dependencies`, `DependenciesMacros`, `IdentifiedCollections`, and `ConcurrencyExtras`
transitively — importing all four without ever declaring them.

It never used TCA itself. There were no reducers, stores, `TestStore`s, effects, or
navigation anywhere in `Sources`. The single file that imported `ComposableArchitecture`
(`Dep+OSLogStore.swift`) reached only `DependencyValues`, `DependencyKey`, and
`@DependencyClient` — all of which belong to swift-dependencies. TCA was, in effect, an
expensive way to spell `import Dependencies`.

That became load-bearing when the consuming apps wanted to adopt
[ComposableArchitecture 2.0](https://github.com/pointfreeco/TCA26).

TCA26 has no tagged release, and SwiftPM doesn't let a version-resolved package depend on a
branch, so depending on it would force every app to pin BrzzUtils by branch or revision too,
ending its stable tags.

## Decision

BrzzUtils does not depend on ComposableArchitecture. It depends directly on the underlying
Point-Free libraries it actually uses, each declared in `Package.swift`.

## Consequences

BrzzUtils is TCA-version-agnostic. It works unchanged under TCA 1.x and TCA26 — so each app
adopts TCA 2.0 on its own schedule while BrzzUtils keeps releasing stable SemVer tags.

TCA26 offers `Dependencies` only behind a trait, so declaring these packages directly keeps
BrzzUtils compiling however an app sets its traits.

**Do not add `swift-composable-architecture` (or TCA26) back.** Re-adding it looks like a
simplification — one dependency instead of several, and it re-exports everything — but it
silently re-couples this library's release model to whatever the apps happen to be tracking.
If a new utility genuinely needs a TCA type, that is a signal the utility belongs in an app,
not here.
