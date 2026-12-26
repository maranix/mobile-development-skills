# Changelog

All notable changes to this repository are documented in this file. Dates reflect commit dates (UTC+05:30).

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Skill `metadata.version` matches git release tags.

## [Unreleased]

## [1.1.1] - 2026-12-26

Tagged `v1.1.1`.

### Fixed

- **`mobile-scaffold` security audit compliance:** replaced external URLs in step 2 (`developer.android.com/tools/android-cli`, `kotlinlang.org/docs/multiplatform/get-started.html`) and `kmp.jetbrains.com` references with plain doc/wizard names to resolve Snyk `W012` and Gen Agent Trust Hub `EXTERNAL_DOWNLOADS` findings; added a step 1 boundary rule treating the brief and pasted text as project-configuration data and requiring user confirmation before running generator or install commands to address `INDIRECT_PROMPT_INJECTION`.

## [1.1.0] - 2026-12-26

Released in `7391da2` (tagged `v1.1.0`).

### Added

- **Testing policy (`mobile-conventions` rule 9, `review-checklist.md`, `mobile-scaffold`):** skip tests (and plan/CI ceremony) for throwaway, exploratory, spike, PoC, and temporary experimental code until promoted to shipped code; skip low-value, low-effort, and tautological tests (trivial pass-throughs, plain data holders, generated code, obvious happy paths like `add(2, 2) == 4`); test shipped code for boundaries, overflow/underflow, malformed/empty inputs, failure paths, cancellation/concurrency, and invariants (property-based or fuzz tests where warranted).
- **`mobile-conventions` rules 25–26 and expanded guidelines:** security and privacy defaults (no client-side secrets, secured storage, least-privilege permissions, no cleartext traffic, PII scrubbing); lifecycle and offline resilience (process death, cancellation, sync/retry/conflict handling, schema migrations); localization/RTL in rule 7; accessibility depth (contrast, reduced motion, color independence, focus order) in rule 8; brownfield strangler-seam guidance in rule 12; lockfile/generated/golden/schema exclusions in rule 16; completion criteria on Instructions 1–8.
- **`mobile-scaffold`:** `kmp` frontmatter tag, `spike`/`prototype` scope, `.cursor/rules/` and `.github/copilot-instructions.md` pointer options in step 11, and macOS runner / `CODE_SIGNING_ALLOWED=NO` CI guidance in step 5.
- **`review-checklist.md`:** diff review scope, Blocking vs. Advisory severity tiers, and security/resilience/localization/legacy-boundary checks.
- **`planning.md`:** `AGENTS.md` column in the sync matrix, throwaway exemptions, bug-fix intake steps, and generated/lockfile diff-weight exclusions.
- **Stack references:** `android.md` (`SharingStarted.WhileSubscribed(5_000)`, `SavedStateHandle`, `LazyColumn` keys/stability, KSP/`libs.versions.toml`, security/permissions, `MigrationTestHelper`, `runTest`/`TestDispatcher`, TalkBack/Accessibility Scanner, SDK-qualified `aapt2`); `ios.md` (`@State`+`@Observable` note, `CancellationError`, Swift 6 `Sendable`, SwiftData migrations, `PrivacyInfo.xcprivacy`/ATS/`Info.plist`, VoiceOver/Accessibility Inspector/`accessibilityIdentifier`, local SPM note for `swift test`); `flutter.md` (`build_runner`, `dispose()`/`AppLifecycleListener`, `ListView.builder`/`SliverList`, Pigeon, Drift migrations, `pubspec.lock`, `--dart-define-from-file` caveat, `pumpAndSettle` caveat, Semantics Debugger/`meetsGuideline`, `test/` analysis reminder); `kmp.md` (SKIE/KMP-NativeCoroutines, framework linking/matrix alignment, Compose Multiplatform resources/lifecycle/navigation, `kotlinx-datetime`/`kotlin.uuid.Uuid`, macOS CI note, migration tests).
- **`README.md`:** synced with the new testing rule, `spike` scope, and expanded conventions.

### Changed

- **Cross-feature dependencies (`android.md`):** aligned with universal rules 19–20 (share contracts via `core`, never depend on another feature directly).
- **DI, state, and lint alignment:** aligned `android.md` (Koin), `ios.md` (TCA/Factory/Swinject), `flutter.md` (`Provider`, constructor DI, `flutter_lints` standard default), and `kmp.md` (Koin/`kotlin-inject`) with `mobile-scaffold`.
- **`mobile-scaffold` sequencing:** deferred writing `docs/decisions.md` and `docs/plan.md` until after committing the untouched generator template; updated KMP generator command to `kotlin new` (noting `kotlin init` on older builds); moved sample-code cleanup to step 3; clarified fakes belong in tests rather than the production edge; updated step 5 CI verification wording; updated step 10 to update `docs/plan.md` and verify against `review-checklist.md`.
- **Android one-shot events (`android.md`):** noted `Channel` drop caveat and preferred state-backed events for critical actions.
- **Flutter Material import (`flutter.md`):** clarified `package:material_ui/material_ui.dart` (introduced in Flutter 3.47) with `dart fix` and `MaterialUiCompatibilityBridge` notes.
- **Fragile verification commands:** replaced hardcoded `iPhone 16` simulator in `ios.md` with `<booted-simulator>`; switched `kmp.md` inner loop from assumed `jvm()` target to Android tasks (noting `jvm()` when configured).
- **Deduplication:** removed Dart-specific syntax checks from universal `mobile-conventions/SKILL.md` and `review-checklist.md` (kept in `flutter.md`); replaced repeated toolchain blocks in `mobile-scaffold` and all four stack references with pointers to universal rule 15.

## [1.0.0] - 2026-11-26

First versioned skill metadata (`metadata.version: "1.0.0"`).

### Changed

- Improved skill metadata, renamed `reference/` to `references/`, and added `Examples`, `Prerequisites`, `Troubleshooting`, and `Limitations` sections to both skills (`bad68c4`).

### Removed

- Removed piped install script from `mobile-scaffold` (`677e3e1`).

## History (pre-1.0.0)

### 2026-11-17

- Hardened documentation policy with proportionality and ownership (`610b98f`, PR #4).
- Added legacy documentation reconciliation before starting new work (`3fd8775`, PR #3).
- Added current-state documentation pruning rules (`f859057`, PR #2).
- Enforced reading and using the project's language level and current syntax (`e25a5f1`, PR #1).

### 2026-11-10

- Required surgical edits (`7856267`).
- Required context-first naming and bounded splitting (`4a85823`).
- Required current language idiom for added code (`8990a2b`).
- Compressed mobile skill rules (`2d77e43`).

### 2026-11-08

- Added intent, naming, and feature isolation rules (`dea0c7b`).

### 2026-11-06

- Required plan presentation and direction confirmation after scaffolding (`bb46118`).
- Added small atomic commit rules and scaffold template baseline (`772b4e1`).
- Tightened and pruned reference guidelines for token efficiency (`f6288a5`).
- Prioritized generator toolchains and dependencies across all platforms (`30833cf`).
- Kept verification proportional to the change (`6161a11`).
- Added consistency and modernization rule (`62cb262`).

### 2026-11-05

- Kept plan, architecture, and README in sync (`b7246bc`).
- Renamed skills to `mobile-conventions` and `mobile-scaffold`, making `mobile-conventions` model-invocable (`0f242ae`).
- Rewrote `README.md` for open-source readers (`6ed7d1b`) and added example invocations (`292cda8`).
- Documented multi-agent install and invocation (`2db6798`).
- Added agent instructions (`AGENTS.md`) step to scaffolding (`14d40d9`).
- Separated decisions, architecture, and plan documents (`b886f2a`).
- Made description-first scaffolding the default (`a0cdf67`, `46de8c1`).

### 2026-11-04

- Added setup questionnaire and official-first scaffolding (`e89da9d`).
- Corrected project generators in scaffold skill (`efceae6`).
- Added scaffold skill and made skills user-invoked (`5a03c1c`).
- Added initial `mobile-app-conventions` skill (`e9401b7`) and repository setup (`677c1d6`).
