---
name: mobile-scaffold
description: Use when scaffolding a new Android, iOS, Flutter, or KMP app from an official generator. Do NOT use for modifying existing apps.
disable-model-invocation: true
metadata:
  author: maranix
  version: "1.0.0"
  tags:
    - mobile
    - scaffold
    - android
    - ios
    - flutter
---

# Scaffold a mobile app

One-time recipe. The output is a skeleton that builds; the steps add structure, tests, documentation, one navigable screen, and optional lint.

**Generate, don't hand-write.** Start from the stack's recommended CLI or canonical wizard, then modify its output. Generated files are the baseline, so the project keeps upstream structure and fixes.

Run step 1, then read [`../mobile-conventions/SKILL.md`](../mobile-conventions/SKILL.md) and the stack reference it routes to. Each step ends with a check; do not proceed until it passes. Use the stack reference's inner loop; save the full gate for the end.

## Instructions

Follow steps 1–11 in order. Each step ends with a check; do not proceed until it passes.

### 1. Read the request and fill the gaps

The prompt is the brief. Extract what it states, infer the rest, ask only what remains; never re-ask what it answers.

**Extract:** purpose and audience; framework or SDK when named; app name, application/bundle ID, and organization when present; features; stated constraints such as offline use, permissions, or target devices.

**Infer and state:**
- **Scope:** a request for an app means scaffold; "template", "starter", or "boilerplate" means vanilla, stopping after step 2.
- **Dependencies:** from features. Offline means local persistence; camera and object detection mean a camera permission and an on-device inference library; sync means networking. Take the smallest set the first feature needs.
- **Defaults:** platform state, navigation, DI, and standard lint (table).
- **Identity:** no name means propose 3–5 with lowercase reverse-DNS IDs derived from the organization, and let the user pick. Availability is unverified unless asked.
- **Agent instructions:** if the prompt asks for agent support or names Claude, Gemini, Copilot, or similar, create `AGENTS.md` without asking.

**Ask for the gaps in one batch:** identity (name, IDs, organization, platforms, minimum OS; KMP also shared vs native UI and Gradle vs Kotlin Toolchain); framework only if unclear; license from a short menu (MIT, Apache-2.0, GPL-3.0, proprietary) with one recommendation and reason; extras only if a feature needs a library the defaults do not cover or the user overrides; lint only if non-standard; agent instructions for scaffold scope unless already asked (recommended, since the next agent finds the docs and skill).

| Concern | Android | iOS | Flutter | KMP |
| --- | --- | --- | --- | --- |
| State | ViewModel + StateFlow (default) | `@Observable` (default), TCA (The Composable Architecture) | Riverpod (default), Bloc, Provider | StateFlow (default) |
| Navigation | Navigation 3 (default), type-safe Navigation Compose | NavigationStack (default) | go_router (default) | platform navigation (default) |
| DI | constructor (default), Hilt, Koin | constructor (default), Factory, Swinject | constructor (default), Riverpod, get_it | constructor (default), Koin, kotlin-inject |
| Persistence | Room (default), DataStore (prefs) | SwiftData (default), Core Data | drift (default), sqflite; shared_preferences (prefs) | SQLDelight (default), Room KMP |
| Networking | Retrofit/OkHttp (default), Ktor | URLSession (default), Alamofire | http (default), dio | Ktor (default) |

Lint levels: **standard** (the stack's formatter and linter per its reference, warnings failing CI), **strict** (`very_good_analysis`, SwiftLint `--strict`, a larger detekt config), or **none** (skip step 5). Android and Xcode templates ship without a lint config; Flutter ships `analysis_options.yaml` with `flutter_lints`; KMP templates usually ship none.

**Record** a one-page `docs/decisions.md` before generating: the request in one paragraph and a compact table of the choices that are expensive to reverse—stack, name and IDs, platforms and minimum OS, state, navigation, DI, persistence, lint, license, language level. Do not record the exploration, defaults you did not change, or the build steps. Add a one-paragraph architecture sketch linking to `docs/architecture.md`, which step 10 fills in.

Example: "Create a new app for workout tracking which works offline and uses camera and object detection to recognize my workouts automatically" fixes purpose and features; remaining gaps are stack, name and ID, organization, platforms, and license. Offline means local persistence; camera and inference mean the camera permission and an on-device model; state, navigation, and DI take defaults.

**Check:** every gap has an answer, and decisions record the request and agreed choices.

## 2. Create and commit the project template

Use the official generator, kept current (`flutter upgrade`, `kotlin update`, current Xcode and `android` CLI):

- **Android:** prefer `android create empty-activity --name="My App" --application-id=com.example.myapp --output=./my-app`. Check that `android create` exists first; if missing, recommend installing it (it covers creation, devices, screenshots, and SDK management) and ask before installing per https://developer.android.com/tools/android-cli. Only if declined, fall back to Android Studio > New Project. `gradle init` does not create an Android app.
- **iOS:** Xcode > File > New > Project > App. If the agent cannot drive the GUI, ask the user to run the wizard, then take over. No third-party generator unless asked.
- **Flutter:** `flutter create --empty --org com.example --platforms=android,ios my_app`. Record `environment.sdk` from the generated `pubspec.yaml`; it sets the Dart syntax floor for every file you add.
- **KMP:** `kotlin init` (install per https://kotlinlang.org/docs/multiplatform/get-started.html). If unavailable, recommend the Kotlin Toolchain and ask before installing; if declined, use the Gradle path via `kmp.jetbrains.com` or IDE > New Project > Kotlin Multiplatform. The Toolchain is pre-1.0; choose Gradle when the project must stay on the standard build.

Generate the smallest app the tool offers. Keep the versions the generator chose (see [Keep the generator's toolchain](#keep-the-generators-toolchain-and-dependencies)).

**Check:** the empty app builds on the generator's toolchain and dependencies (JDK, Gradle, Xcode, SDK, Flutter, Dart, packages) and the language level is recorded. It launches if a device or simulator is already attached; never provision one without asking.

**Commit the template:** commit the freshly generated template intact as its own commit (no split) to establish the clean upstream baseline.

**Pause, plan, and confirm direction:** do not modify the template.
1. **Present the plan:** goal, architecture, dependencies, and at most five sub-steps in `docs/plan.md`.
2. **Ask for direction:** *full scaffold* (steps 3–11), *targeted setup* (specific dependencies, build logic, or design system first), or *direct feature work* (a specific feature or domain module).
3. **Wait for approval**, then invoke `mobile-conventions` and proceed with small atomic commits.

## 3. Apply the folder structure

Create the feature-first tree from the stack reference, one shared core module, no features yet. The composition root constructs services.

**Check:** the tree matches the reference and each module declares its dependency direction.

## 4. Wire dependency injection

Construct the graph at the entry point and pass dependencies down. Start with constructor injection; add the framework (Hilt, SwiftUI environment, Riverpod, Koin) only for what the skeleton needs.

**Check:** one repository interface has a real implementation and a fake, both constructed at the edge.

## 5. Add formatting, lint, and CI

Skip if None. Use the chosen level: the stack's formatter and linter with root config, then a CI job running format-check, lint, and tests on every push, failing on warnings.

**Check:** a deliberately misformatted line fails locally (revert it), and CI is green on the empty app.

## 6. Add the navigation skeleton

Two typed routes and one screen moving between them; a deep link resolves to the second route.

**Check:** the deep link opens the right screen and back returns to the first.

## 7. Add the test harness

One unit test for logic, one UI test for the screen, both in CI. Add the CI job here if step 5 was skipped. Use fakes at the seams; no live network.

**Check:** a failing assertion fails locally (revert it), and the suite runs in CI.

## 8. Add the accessibility baseline

Label interactive elements, set the minimum target size, and check the screen at the largest text size.

**Check:** the inspector reports no missing labels, and the layout does not clip at the largest scale.

## 9. Add the README and license

Write `README.md` from the original description and the verified commands: purpose, platforms, prerequisites, configuration, build/run/test commands, layout, and license. Describe only what the scaffold ships; future capabilities belong in the plan. Do not copy decisions or architecture into it; link instead. Add the chosen `LICENSE`, or an "All rights reserved" notice for proprietary. Treat it as living: step 10 checks it against the architecture; future work updates it in place. Write it after commands and versions settle.

**Check:** a newcomer can build and run from the README alone, and the license matches decisions.

## 10. Record the decisions and architecture

Keep each doc to one page at scaffold time; if a document would say nothing durable, skip it and say why. Update decisions with the actual package name, added dependencies, and lint config, not a build log. Write architecture as current state: feature and module tree, seams, dependency direction, libraries and reasons, platform split; no scaffold chronology, step list, or file inventory; name only paths that exist and link to the README for commands. Create plan with `## Next` and one line under `## Done this release` for the scaffold. Re-read README and align names, commands, and dependencies. Do this after the build settles; future work reads the existing docs first.

**Check:** the README and plan exist, every doc that exists is one page or less and agrees, and a contributor can name every choice and dependency from them alone.

## 11. Add agent instructions

If agreed or asked, write a short `AGENTS.md` with only what the skill cannot know:

- the stack and language level, read from the build file;
- the build, lint, and test commands;
- where the docs live, and the instruction to invoke `mobile-conventions` before changing code.

Do not restate the conventions, plan workflow, or documentation policy; the copy drifts, and a stale `AGENTS.md` misleads the next agent first.

If the prompt named a tool, add `CLAUDE.md` or `GEMINI.md` as a one-line pointer to `AGENTS.md`. Vanilla: skip unless asked; then point only at decisions and the skill.

**Check:** a fresh agent finds the stack, commands, docs, and skill pointer from `AGENTS.md` alone; it does not restate policy the skill owns.

## Keep the generator's toolchain and dependencies

- Treat the generator's toolchain, compiler, SDK, deployment targets, and dependencies across all variants (Android, iOS, Flutter, KMP) as the baseline; a generated project that builds is the reference. Do not replace or downgrade versions for a secondary tool, linter, formatter, or library.
- The generated `environment.sdk`, Kotlin `languageVersion`, and Swift version set the language level. Keep them; never lower a constraint to make older syntax valid.
- If a tool cannot support them, stop and report a decision: name the package or tool, the versions it demands, what was provisioned, and the three options (upgrade/replace, omit, accept downgrade). Ask before choosing.
- Never silently pin an older runtime, SDK, compiler, or dependency, and never add a suppression whose only job is to hide version skew. Record dropped packages or accepted downgrades in decisions.
- Repeat unresolved conflicts in the final result.

Done when the project runs on the provisioned versions, or the user chose an exception and it is recorded.

## Keep the loop cheap

- **Probe before config:** in one command, list installed SDK platforms and Build-Tools, the JDK, and generator, wrapper, linter, and plugin versions. Choose installed, compatible versions and record why.
- **Warm once:** let the generator and first build download the wrapper, dependencies, and sometimes a JDK once; keep the daemon alive; no `--no-daemon`.
- **Inner loop while writing:** compile the touched target, run one filtered test, or analyze one directory (commands in the stack reference).
- **Gate once per batch:** format check, lint, full tests, and build after a group of edits. Prose changes need no code gate; check them against the code and links.
- **Batch before the gate:** fix all known import, lint, and formatting problems in one pass, then verify once.
- **Check for a device, don't create one:** probe `adb devices`, `xcrun simctl list devices booted`, or `flutter devices`; never download an image, runtime, or platform pack, or create a device, without asking and naming the size.
- **Write commands last:** README and architecture commands and versions after the build stops changing.

Done when the scaffold needed one cold build, a few inner-loop checks, and one final gate.

## Keep the skeleton small

- One navigation example, not a feature.
- Recommend the platform's built-in option first; a package earns its place when the first feature needs it.
- Write every new file at the recorded language level; leave generated template files as the generator wrote them. At Flutter 3.13+, sample models and widgets use primary constructors, layout uses dot shorthands, and state renders through a `switch` expression.
- Delete generator sample code, counter state, and placeholder TODOs in the first commit after the template commit.

## Examples

```text
"Scaffold a Flutter app for tracking expenses. Bundle ID com.acme.expenses."
"Scaffold a KMP app with Compose Multiplatform, Koin, SQLDelight, and strict lint."
```

## Prerequisites

- The target stack's official CLI or IDE installed (`android` CLI / Android Studio, Xcode, `flutter`, or `kotlin` / Gradle).
- `mobile-conventions` available for steps 3–11.

## Troubleshooting

- **Generator CLI missing:** Ask before installing the CLI (`android` CLI or Kotlin Toolchain), or fall back to the IDE wizard / `kmp.jetbrains.com`.
- **Tool/linter version skew:** Surface the conflict and three options (upgrade/replace, omit, accept downgrade) instead of silently downgrading the generated project.

## Limitations

- One-time project creation workflow; do not use on existing codebases.
- Does not provision emulators, simulators, or system images without explicit user confirmation.
