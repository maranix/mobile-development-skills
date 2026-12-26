---
name: mobile-conventions
description: Use when changing, reviewing, or planning Android, iOS, Flutter, or KMP apps (architecture, state, DI, testing, docs). Do NOT use for scaffolding new projects.
metadata:
  author: maranix
  version: "1.0.0"
  tags:
    - mobile
    - android
    - ios
    - flutter
    - kmp
---

# Mobile app conventions

Four stacks, one spine: Android (Kotlin + Compose), iOS (Swift + SwiftUI), Flutter (Dart), and Kotlin Multiplatform (shared Kotlin, platform UI). Each stack reference supplies the idiom for these shared rules.

The **seam** is the organising idea: every UI/logic/data/platform boundary must be a cut you can substitute. Keep seams narrow and test at them. Most mobile design bugs are a missing seam (UI reaching into the database) or a leaky one (a DTO in a composable).

Apply these rules directly; do not restate them in the response. Read only the matching stack reference and the checklist or planning file the task needs; the other stacks are noise.

## Identify the stack

Read the matching reference before proposing structure or APIs:

| Stack | Signals | Read |
| --- | --- | --- |
| Android | `build.gradle.kts`, `AndroidManifest.xml`, `@Composable` | [`references/android.md`](references/android.md) |
| iOS | `Package.swift`, `*.xcodeproj`, `import SwiftUI` | [`references/ios.md`](references/ios.md) |
| Flutter | `pubspec.yaml`, `lib/main.dart`, `package:flutter` imports | [`references/flutter.md`](references/flutter.md) |
| Kotlin Multiplatform | `commonMain`, `expect`/`actual`, `kotlin { }`, or `project.yaml`/`module.yaml` | [`references/kmp.md`](references/kmp.md) |

KMP has a platform UI too: read the KMP reference, then the Android or iOS reference for the UI layer. When the stack is ambiguous, the build file decides.

Reviewing rather than building? Walk [`references/review-checklist.md`](references/review-checklist.md) after the stack reference.

## Preflight

Do this before the first code edit, including a small snippet:

1. **Read the language level from the build file.** `environment.sdk` in `pubspec.yaml` (Dart), `jvmToolchain` and `languageVersion` in Gradle (Kotlin), `swift-tools-version` or `SWIFT_VERSION` (Swift). The declared level is the ceiling; the installed toolchain can be newer. Record it in the plan (when a plan entry exists) or in review/final notes.
2. **Use the newest form that level enables for every added line.** An older form is a defect, not a style preference. The matching stack reference maps language versions to the forms they enable; official language skills and versioned docs are authoritative for syntax.
3. **Never depend on a language skill being present.** If an official language or framework skill exists, load it and treat it as authoritative for syntax. If not, use the stack reference, and for a form it does not name, consult the official docs for that language version. Never fall back to the surrounding code's older syntax.

## Universal rules

1. **Layer by knowledge, not file type.** UI renders and forwards intent; logic owns rules and state; data owns I/O. DTOs, rows, and JSON become domain models at the data seam. A type importing both a UI framework and a network client marks a crossed seam.
2. **One source of truth per state.** State lives in logic; UI renders a snapshot. Exclusive states are one type, not parallel flags; derive values at read time, never store a second copy that can drift.
3. **Flow one way.** Events down, state up. Siblings never call each other; route through the owner.
4. **Inject at the edge.** Build dependencies at the entry point; logic depends on interfaces, not globals. A static accessor hides the seam and leaks state between tests.
5. **Failure is a value.** Data returns a result or typed error; logic maps it to UI state; UI renders it. Exceptions are programmer error.
6. **Navigation is data.** Typed routes carry identifiers, not strings or object graphs built at call sites, so deep links and back stacks stay testable.
7. **Platform owns platform UX.** Back, permissions (rationale and permanent-denial fallback), keyboard/IME, safe areas, localization/RTL (externalized strings, locale-aware formatting), and share sheets follow the host, even when shared code could imitate them. A foreign back button is noticed faster than a shared abstraction saves code.
8. **Accessibility is done.** Label interactive elements, give 44–48 dp/pt targets, maintain contrast, respect reduced motion, avoid color as the sole indicator, keep focus order logical, and survive the largest text size; verify with the platform inspector named in the stack reference.
9. **Test with intent, never waste effort.** Skip tests for throwaway, exploratory, spike, PoC, and temporary experimental code (keep it isolated or clearly marked); once it graduates to shipped code, add seam tests before merging. Skip low-value, low-effort, and obvious tests: trivial pass-throughs, plain data holders, generated code, and tautological happy paths (like `add(2, 2) == 4` for a function that sums two ints). Test to break shipped code: target boundaries, overflow/underflow, empty/malformed inputs, failure paths, cancellation/concurrency, and invariants (use property-based or fuzz tests where the input space warrants it). Unit-test logic with fakes, contract-test data against a fake server or database, and keep one or two end-to-end UI flows per feature. Snapshots belong to the design system, not every screen.
10. **Format and lint are automated.** The formatter owns layout and the linter owns rules, so review attention goes to design. Wire both into build and CI; fix a wrong rule, not the call site.
11. **Plan the work; docs are current-state.** A tracked feature or behavior change gets a short `docs/plan.md` entry before code; a rename, dependency bump, internal refactor, one-line fix, or throwaway experiment gets none. `docs/architecture.md`, any design doc, and `README.md` describe what exists now: edit the affected section in place, never append a step log or change history. Delete what the change made false before adding anything. If existing docs are an archive or name things that no longer exist, reconcile them before starting; a stale doc misleads the next agent as much as missing code. Docs disagreeing with code means not done.
12. **Match structure; write added code in the current idiom.** Follow existing structure, architecture, and API choices unless told otherwise. In brownfield or legacy codebases, keep untouched modules as-is and introduce clean seams at the boundary of new or touched code (strangler seam) instead of folding a wide migration into a small task. Every line you add uses the newest syntax the language level supports, including sugar; that changes expression, not behavior. Prefer the simplest established approach for logic, error handling, and dependencies, not for syntax. Edited code keeps its surrounding style unless the edit touches the construct; deleted code is not modernized. The language level is the ceiling: never use an older form than necessary, and never propose an upgrade just to use newer syntax. If the current form cannot be used, mark `TODO` and record why. Comment unhandled errors and edge cases (what fails, why); comments state intent, not a transcript, so a reader does not have to simulate the code to find them.
13. **Edit surgically.** Any edit—code, config, docs—is the smallest precise diff that fixes the cause. Touch only the lines the task owns; do not reformat, reorder, rename, or refactor untouched code, and keep drive-by fixes out of the change. Preserve unrelated behavior, public APIs, and surrounding style. If the correct fix needs a wider diff, say why and confirm first. A reviewer should read the intent from the diff alone.
14. **Verify in proportion.** Inner loop: compile or analyze only what changed, plus one filtered test, so it costs seconds. Gate: format check, lint, full tests, and build once per batch, not per file. Keep the daemon warm, batch edits, skip the gate for prose. Probe SDK, JDK, and tool versions before build config; never provision an emulator, runtime, or large SDK without asking. If the gate runs more than a handful of times for one change, the loop is too expensive; fix it. Commands: stack reference.
15. **Keep the generator's toolchain and dependencies.** Keep the provisioned SDK, platform target, compiler, build tool, and dependency versions across all variants; never downgrade for a tool, linter, or library. Surface a conflict as a decision (tool/package, required versions, provisions replaced); the user chooses upgrade/replace, omit, or accept downgrade. Never silently pin older versions or suppress to hide skew. A silent downgrade forks the project from its generator. Record it in `docs/decisions.md`; repeat unresolved conflicts in the result.
16. **Commit small, atomic, and often.** Small commits keep rollbacks safe and history readable. Target ±200 lines, ±500 max; split larger as `summary (1/x)`. Exclude lockfiles, generated files, golden images, and exported schemas from the line budget. Exceptions: fresh scaffolds (commit intact) and inseparable changes.
17. **Read intent, not just words.** Names, flows, and steps are sketches unless the user says they are fixed. Understand the problem and outcome first, then plan the shape that serves them; if the literal request yields a worse design, follow intent and say what and why.
18. **Name for context and purpose.** Give every class, interface, variable, constant, feature, and module the domain term that describes its role in this codebase. A name from the request or a reference is a hint, not a mandate: use it only when it fits the context and purpose. Overstated, understated, or wrong names are defects that outlive the task; rename before they spread into routes, tests, and docs.
19. **Features and modules are independent.** Depend on core utilities, repositories, shared contracts, and the design system, never another feature. No shared screens or view models. A boundary you cannot cut is one you cannot test or replace.
20. **Siblings through contracts, not imports.** Repository for data, service for behavior; contract in shared code, the consumer depends on it, and the provider implements it at the composition root; feature A never names feature B.
21. **Side effects with the caller.** Navigation and sharing are callbacks (`onOpenB: () -> Unit`), not calls the screen makes. The screen stays unaware of feature B, so it can be tested, kept, or replaced alone.
22. **Interfaces for everything injected.** Feature entry points and constructors take interfaces or function types for repositories, services, data sources, platform and navigation adapters, and features; build the concrete instance once at the edge. A test can pass a fake, and another build can pass a different implementation. A test needing a real database, network, or navigator has a leaked seam.
23. **Do not over-federate or over-split.** Split only when a separate entity earns its keep: a distinct responsibility, state, lifecycle, or seam. Do not scatter one concern across many classes, files, or modules; every extra hop makes maintenance and data flow harder to follow. The right granularity depends on the context, responsibilities, new state, and new entities—prefer the fewest moving parts that keep the seam clear.
24. **Documentation is proportional and pruned.** Start every doc update by deleting stale, duplicated, completed, or dropped-work text; an all-additive diff for removed or replaced work is a log, not documentation. Describe each change once: goal and acceptance in the plan, choice and reason in the decision, shape in architecture, usage in the README. Deleting work deletes its traces instead of adding a removal entry. A rename or small fix touches at most about ten doc lines total, a feature about thirty, and a scaffold one page per doc; exceed it only for a real design change and say why. Plan entries are summaries, not transcripts. If the docs grow faster than the code, cut them.
25. **Security and privacy by default.** Keep secrets, signing keys, and tokens out of source control and client bundles (client-side defines and `BuildConfig` values are extractable). Store sensitive local data in platform-secured storage, request only needed permissions, avoid cleartext traffic, and scrub PII from logs and crash reports.
26. **Design for lifecycle and offline reality.** Persist state that must survive process death, backgrounding, or cancellation, and never surface intentional cancellation as an error. When data is cached or synced, define the source of truth, retry/idempotency behavior, and conflict handling; test database schema migrations before shipping.

## Rule conflicts

When rules compete, apply them in this order: user intent, correctness, seams and architecture, current language idiom for added code, local consistency. Local consistency never licenses superseded syntax in new code. If a rule cannot be met, name it and say why.

## Shared or platform code

For KMP and Flutter, decide what crosses the boundary before writing:

- Share domain models, validation, use cases, repository interfaces, and data contracts: anything without UI.
- Keep UI, navigation, permissions, and platform services native unless shared UI (Compose Multiplatform, Flutter) is an explicit product choice.
- Share a feature only when two platforms ship it; expose state and intent, never widgets or view controllers.

## Project documents

Keep each file to its job; link instead of copying.

| File | Holds | Update when |
| --- | --- | --- |
| `docs/decisions.md` | durable choice, reason, rejected alternative; superseded entries compressed | a durable choice changes |
| `docs/architecture.md` | current modules, seams, dependency direction, libraries and reasons; no history | the shape changes |
| `docs/plan.md` | active and next work only; one short entry per open item; completed collapsed, dropped deleted | work starts, changes state, or is dropped |
| `README.md` | current shipped behavior, build/run/test commands, layout; planned work stays in the plan | behavior, setup, commands, or structure changes |

A small app may stop at the README and plan; add decisions at the first durable choice and architecture when the shape is non-obvious. A scaffold usually has enough choices and shape to fill all four.

A `docs/design.md` or per-feature design doc follows architecture: current state, edited in place, no step list or superseded design.

A tracked feature or behavior change gets a short `docs/plan.md` entry before code; a rename, dependency bump, internal refactor, or one-line fix does not. Architecture, design, and README move with the code; a change is not done while they disagree. Start every update by deleting what is now false. See [`references/planning.md`](references/planning.md) for the entry template, prune rules, document budget, sync matrix, and intake questions.

`AGENTS.md` is the entry point: it points an agent at these files and this skill, and stays short enough to read first. It records the stack, commands, and doc locations, not a copy of these rules.

## Instructions

1. **Reconcile the docs.** If `docs/`, `AGENTS.md`, or the README is an archive, contradicts the code, or names files, routes, or commands that no longer exist, prune it first: collapse done work, mark or delete superseded decisions, remove removed-work traces, and move unshipped capabilities into the plan. Keep decisions that still govern the code, do not rewrite prose that is still true, and make it one docs-only commit. Done when docs match the tree. See [`references/planning.md`](references/planning.md).
2. **Name the stack and language level.** Read the matching reference and the level from the build file. List the syntax that level enables in the plan (or in review/final notes when no plan entry exists). Done when the stack reference and ceiling are identified.
3. **Record only what needs tracking.** A feature or behavior change gets a short `docs/plan.md` entry; a durable choice goes to `docs/decisions.md`; a rename, internal refactor, or throwaway experiment gets neither. State intent, names, and any departure from prompt wording. Done when only trackable work is recorded. See [`references/planning.md`](references/planning.md).
4. **Place the change.** Name its layer and seam, and keep the split to the fewest entities the responsibility needs; if you cannot name the layer, the design is not settled. Done when each touched type belongs to one layer.
5. **Write in the current idiom.** Use the newest form the level supports for every added line. Re-read the diff before reporting and replace an older form you wrote; do not copy older surrounding syntax into new code. Done when no added line uses superseded syntax.
6. **Check the seam.** UI importing data, logic importing UI, shared importing platform, or feature importing feature means move the dependency behind an interface. Done when no new cross-layer or cross-feature import remains.
7. **Sync and prune the documents.** Edit architecture, design, and README in place; delete what the change made false. Done when the plan shows only current work and the docs agree with the code.
8. **Verify.** Stack inner loop, then one gate per batch; rule 14 sets the budget and rule 9 sets what earns tests (skip tests for throwaway/experimental code and obvious happy paths; target boundaries, overflow/underflow, and failures). Re-read the diff for older syntax, all-additive docs for removed or replaced work, and names that do not resolve before calling the work done. Done when the gate passes (or is legitimately skipped for prose/spikes) and the diff passes self-review.

## Examples

```text
Review: "Review this checkout screen for seam violations and tell me what to move."
Plan:   "Add offline sync to the workout app. Write the plan entry and requirements first."
```

## Prerequisites

- A mobile codebase (Android, iOS, Flutter, or KMP) with its build file (`build.gradle.kts`, `Package.swift`, `*.xcodeproj`, or `pubspec.yaml`) to determine the stack and language level.

## Troubleshooting

- **Ambiguous stack (e.g., KMP + native UI):** Read `references/kmp.md` first, then the platform UI reference (`references/android.md` or `references/ios.md`).
- **Stale docs contradicting code:** Reconcile and prune `docs/` and `README.md` in a docs-only commit before starting feature work.

## Limitations

- Does not scaffold new projects from scratch; use `mobile-scaffold` for initial project generation.
- Language syntax rules defer to official language/framework skills when present.
