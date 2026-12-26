# iOS conventions

Swift, SwiftUI, and the Observation framework. Pair with the universal rules in [`../SKILL.md`](../SKILL.md).

## Language level

Read `SWIFT_VERSION` and the deployment target before the first edit. The target gates APIs as well as syntax, so use the current Swift idiom the version supports (macros, `if` and `switch` expressions, `@Observable`, typed throws) without adopting an API above the target. An official language skill, when present, is authoritative for syntax.

## Structure

Feature folders, each with its own layers:

```
App/                     composition root: @main, environment, deep-link routing
Feature/<Name>/
  UI/                    views, view state
  Domain/                models, use cases, repository protocols
  Data/                  API clients, persistence, repository implementations
Core/                    design system, networking, analytics
```

`App` is the only place that constructs concrete services. A feature depends on protocols declared in its own `Domain`.

## UI and state

- Views are structs and stay stateless; an `@Observable` model owns screen state and is held with `@State` by the screen that creates it (do not expect recomputed parent `init` arguments to replace an existing `@State` instance). Pass `@Bindable` only where two-way binding is genuinely needed. Use TCA when chosen in `docs/decisions.md`.
- Mark UI-facing models `@MainActor`, keep `Sendable` clean under Swift 6 strict concurrency, and let `async` work inherit that isolation instead of hopping back with `DispatchQueue.main`.
- Model screen state as one enum with associated values (`.loading`, `.loaded(Content)`, `.failed(Error)`).
- Use `.task` for work tied to view lifetime; it cancels on disappear for free—catch `CancellationError` so disappearing views do not flash an error state.

## Navigation

- `NavigationStack(path:)` with a typed route enum. Deep links parse into the same enum the UI pushes, so there is one route vocabulary.
- Put the path in an `@Observable` router when several screens drive it; keep it out of individual views.
- Do not present a screen and also push it; pick one presentation per state.

## Dependencies and data

- Composition root in `App`: constructor injection for feature dependencies (or Factory/Swinject when chosen in `docs/decisions.md`), `@Environment` for cross-cutting services such as analytics or a clock.
- SwiftData for new persistence (with explicit migration plans); keep Core Data where it already exists and migrate deliberately. Keychain for secrets, `UserDefaults` for small preferences, files for large payloads.
- Privacy and permissions: include `Info.plist` usage descriptions, maintain `PrivacyInfo.xcprivacy` for Required Reason APIs, and keep App Transport Security enabled (no global arbitrary loads).
- `URLSession` with `Codable`.
- Structured concurrency: `async let` and task groups for parallel work. `Task.detached` escapes actor isolation and is rarely what you want.

## Testing

- Swift Testing (`@Test`, parameterized tests) for new unit tests; target boundaries, overflow/underflow, invalid inputs, cancellation, and failure paths rather than obvious happy paths (and skip tests for throwaway/experimental code per rule 9). XCTest for UI and performance tests (use `accessibilityIdentifier` for stable selectors).
- Verify accessibility with VoiceOver and Accessibility Inspector.
- Snapshot tests for design-system components; do not snapshot whole screens that change weekly.

## Format and lint

- SwiftFormat owns layout and SwiftLint owns the rules. Keep `.swiftformat` and `.swiftlint.yml` at the repository root, and run both as a pre-commit hook and in CI.
- CI runs `swiftformat --lint .` and `swiftlint --strict`; strict mode turns warnings into failures so they cannot accumulate.
- Enable "Treat Warnings as Errors" for new targets and keep Swift concurrency warnings on rather than downgrading them.
- A `// swiftlint:disable` needs a reason and the narrowest scope: the next line, not the file.
- Follow universal rule 15 for toolchain and dependency versions (never add `// swiftlint:disable` or lower Xcode warning levels to mask deployment-target or dependency skew).

## Build and verify loop

```bash
# inner loop (use a booted simulator from xcrun simctl list devices booted)
xcodebuild -quiet build -scheme App -destination 'platform=iOS Simulator,name=<booted-simulator>'
swift test --filter HomeViewModelTests

# gate, once per batch (add CODE_SIGNING_ALLOWED=NO in unsigned CI jobs)
swiftformat --lint . && swiftlint --strict
xcodebuild -quiet test -scheme App -destination 'platform=iOS Simulator,name=<booted-simulator>'
```

- `swift test` covers local Swift Package logic without a simulator; modularize `Feature/<Name>` or `Core` as SPM packages if you want fast simulator-free unit tests. `xcodebuild test` is the gate for app and UI targets.
- Use a simulator that is already installed and booted (`xcrun simctl list devices booted`). Do not download a runtime or create a device without asking, and name the size first.
- `xcodebuild` is noisy; `-quiet` leaves the errors and warnings. Point `-derivedDataPath` at a local cache to keep repeat builds warm.
- Check `xcodebuild -showsdks` and the deployment target before adding an API. A newer SDK than the target fails at compile or review time.

## Gotchas

- `@Observable` requires iOS 17+. Below that, use `ObservableObject` with `@StateObject`, and do not mix the two models in one feature.
- Fixed frames and single-line text break under Dynamic Type; use `ViewThatFits` or a layout that reflows.
- The keyboard covers content unless the scroll view handles it; test with the keyboard up, not just dismissed.
- Background work is scheduled, not guaranteed; a `BGTaskScheduler` request can be dropped, so the app must reconcile on foreground (`scenePhase`).
