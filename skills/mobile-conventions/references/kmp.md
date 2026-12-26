# Kotlin Multiplatform conventions

Shared Kotlin with either Compose Multiplatform or native UI. Pair with the universal rules in [`../SKILL.md`](../SKILL.md).

## Language level

Read the Kotlin `languageVersion` and toolchain from the shared build; `commonMain` uses the same level as every target. Use the current Kotlin idiom it supports, not the older Java-shaped form. An official language skill, when present, is authoritative for syntax.

## Structure

```
shared/
  commonMain/            domain models, use cases, repository interfaces, networking, persistence
  androidMain/           actuals, Android-only clients
  iosMain/               actuals, Darwin clients
composeApp/              Compose Multiplatform UI, if shared UI is chosen
iosApp/                  SwiftUI shell, if native UI is chosen
```

`commonMain` is the contract; platform source sets are adapters. A file in `commonMain` that imports `android.*`, `java.*`, or `platform.*` is in the wrong source set.

Kotlin Toolchain projects use `project.yaml` and `module.yaml` instead of Gradle and name modules differently. Keep the same layering, follow the generator's module names, and run `kotlin build` and `kotlin test` in place of the Gradle tasks.

## What to share

- Share domain models, validation, use cases, repository interfaces, serialization, and data clients.
- Choose shared UI or native UI once, record it in the README, and do not drift screen by screen. A half-shared UI carries both costs. With Compose Multiplatform, use multiplatform resources (`Res`), lifecycle/ViewModel, and navigation; keep desktop/web targets out unless requested.
- Keep UI, navigation, permissions, and platform services on the platform, unless the product has chosen Compose Multiplatform for shared UI.
- Expose state and intent across the boundary; never expose widgets, view controllers, or platform types.

## expect/actual and interop

- Keep `expect`/`actual` to one capability per declaration. When more than one implementation is plausible, declare an interface in `commonMain` and bind it with DI (constructor default, Koin, or `kotlin-inject`) instead.
- The Swift-facing API is the public API. Keep it small, name it for Swift call sites, and annotate throwing functions with `@Throws`.
- Suspend functions surface to Swift as completion-handler calls and `Flow` does not cross cleanly (Swift also loses `sealed` exhaustiveness without tooling): either wrap them in a Swift `async` / `AsyncSequence` adapter or adopt SKIE / KMP-NativeCoroutines as a recorded decision.
- Choose static vs. dynamic framework linking (and XCFramework/SPM vs. CocoaPods integration) once and keep the Kotlin, Compose, and AGP version matrix aligned.

## Concurrency and data

- `kotlinx.coroutines` in `commonMain`; `Dispatchers.Default` for CPU work, `Dispatchers.Main` from the platform for UI-bound state.
- State exposed to UI is a `StateFlow`; the platform layer collects it on the main thread.
- Ktor client with platform engines, `kotlinx.serialization` for payloads, SQLDelight or Room KMP for persistence.

## Testing

- `commonTest` with `kotlin.test`; it runs on every target, so it catches platform divergence early. Target boundaries, overflow/underflow, invalid inputs, and failure paths rather than obvious happy paths (and skip tests for throwaway/experimental code per rule 9).
- Test `actual` implementations and SQLDelight/Room KMP schema migrations in their own source sets; run `iosSimulatorArm64Test` in CI on a macOS runner, not only `testDebugUnitTest`.
- Keep one end-to-end test per platform for the shared flow; that is where linkage and threading bugs appear.

## Format and lint

- `ktlint` and `detekt` cover Kotlin in every source set; the Android UI adds Android Lint, and the iOS UI adds SwiftLint and SwiftFormat.
- Keep one `.editorconfig` and one `detekt.yml` at the repository root. Per-source-set overrides are a last resort, not the first fix.
- CI runs `ktlintCheck`, `detekt`, and both platform linters; a change that passes on Android can still fail the iOS lint step.
- `@Suppress` in `commonMain` hides the problem on every platform. Fix it, or scope the suppression to the file with a comment.
- Follow universal rule 15 for toolchain and dependency versions across common and platform targets.

## Build and verify loop

```bash
# inner loop: the source set that changed
./gradlew :shared:compileDebugKotlinAndroid
./gradlew :shared:testDebugUnitTest --tests '*HomeViewModelTest'
# (if a jvm() target is configured, :shared:compileKotlinJvm and :shared:jvmTest are faster)

# gate, once per batch
./gradlew ktlintCheck detekt :shared:allTests :composeApp:assembleDebug
```

- `allTests` compiles and runs every target, including the iOS ones; it is a gate, not an inner-loop command. Target the changed source set instead.
- Keep the Gradle daemon and use `--offline` once dependencies are cached. Kotlin/Native downloads per target on the first build; expect that once.
- Toolchain projects: `kotlin build` and `kotlin test` replace the Gradle tasks with the same split.
- iOS tests need an installed simulator. Do not download a runtime or create a device without asking, and name the size first.

## Gotchas

- Old freezing and `@ThreadLocal` advice predates the current memory model; do not reintroduce it.
- `commonMain` cannot see JVM-only libraries (`java.util.*`, `String.format`, and similar). Use multiplatform equivalents (`kotlinx-datetime`, `kotlin.uuid.Uuid`) and check KMP support before adding any dependency.
- Framework export settings decide what Swift sees; a missing `export` produces "unresolved identifier" at the Swift call site, not a Kotlin build error.
- Shared code compiles per target; a change that builds on Android can still fail `iosMain` in CI.
