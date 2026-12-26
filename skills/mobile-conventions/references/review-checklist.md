# Review checklist

Read the stack reference first, then walk every applicable item.

- **Scope:** for PR or diff reviews, inspect changed lines and direct callers rather than flagging untouched legacy debt.
- **Severity:** mark **Blocking** (correctness, security/privacy, broken/leaked seams, missing migrations, silent downgrades, dropped critical state) separately from **Advisory** (naming polish, minor idiom cleanup, doc-line budget tweaks).

## Seams

- [ ] UI imports no data-layer types: DTOs, database rows, HTTP clients.
- [ ] Logic imports no UI framework.
- [ ] Shared code imports no platform APIs.
- [ ] Dependencies are injected at the entry point; logic holds no global singletons.
- [ ] Transport types become domain models at the repository boundary.

## Modularity

- [ ] No feature or module imports another; dependencies point at core utilities, repositories, shared contracts, or the design system.
- [ ] Data and behavior shared across features travel through a repository or service interface, not a direct import.
- [ ] Side effects such as navigation leave a screen as callbacks supplied by the caller, so the screen does not name the destination feature.
- [ ] Feature entry points and constructors take interfaces or function types, not concrete implementations: repositories, services, data sources, platform and navigation adapters alike.
- [ ] A feature can be tested, kept, or replaced without compiling the features around it.
- [ ] The change does not split one responsibility across more classes, files, or modules than the context needs; each new entity has a distinct responsibility, state, lifecycle, or seam.

## State

- [ ] Each piece of state has one owner; no second copy that can drift.
- [ ] Exclusive states are one type, not parallel flags.
- [ ] UI renders a snapshot; business rules live in the logic layer.
- [ ] One-shot effects are not stored as booleans in state.

## Navigation

- [ ] Routes are typed and carry identifiers, not object graphs.
- [ ] Deep links parse into the same route types the UI pushes.
- [ ] Back behavior is expressed in the back stack, not by relaunching the app.

## Failure

- [ ] Expected failures are values at the boundary; exceptions are for programmer error.
- [ ] Every failure maps to a UI state the user can act on.

## Platform fit and localization

- [ ] Back gesture, permissions (with rationale and permanent-denial fallback), keyboard/IME, and safe areas follow the host platform.
- [ ] User-facing strings are externalized, formatting is locale-aware, and RTL layout is considered where relevant.
- [ ] Shared UI is a recorded decision, not drift from screen to screen.

## Security, privacy, and resilience

- [ ] No secrets, tokens, or signing keys in source control, client defines, or logs; PII is scrubbed from logs and crash reports.
- [ ] Sensitive local data uses platform-secured storage; permissions are least-privilege; cleartext traffic stays disabled.
- [ ] State that must survive process death or backgrounding is persisted, and intentional cancellation is not surfaced as an error.
- [ ] Cached/synced data defines source of truth, retry/idempotency, and conflict handling; schema migrations are tested.

## Accessibility

- [ ] Interactive elements have labels.
- [ ] Targets meet 44–48 dp/pt.
- [ ] Contrast meets minimum ratios, reduced motion is respected, color is not the sole indicator, and focus order is logical.
- [ ] Layout survives the largest text size; verified with the platform inspector named in the stack reference.

## Quality gates

- [ ] Formatter and linter run in CI and pass.
- [ ] Verification matched the change: inner loop while editing, one gate for the batch.
- [ ] No build, lint, or test gate was spent on a documentation-only change.
- [ ] No emulator, simulator runtime, or large SDK download was provisioned without asking.
- [ ] Toolchain and dependency versions match the generator baseline; no tool forced a downgrade.
- [ ] Incompatible tools were escalated as decisions, not silently pinned, dropped, or suppressed.
- [ ] No tests were wasted on throwaway, exploratory, spike, PoC, or temporary experimental code (and promoted experimental code gained seam tests before merge).
- [ ] No low-value, low-effort, or tautological tests were added (trivial pass-throughs, plain data holders, generated code, or obvious happy paths like `add(2, 2) == 4`).
- [ ] Shipped logic has tests targeting boundaries, overflow/underflow, malformed/empty inputs, failure paths, and invariants (property/fuzz tests where warranted), with one or two end-to-end flows per feature.
- [ ] No suppression without a stated reason.
- [ ] No lint rule, ignore comment, or compiler warning was disabled to hide version skew.
- [ ] Commits are small, atomic, and frequent (under ±200 lines ideally, ±500 max, excluding lockfiles, generated files, golden images, and exported schemas), or split as (1/x) unless tightly coupled or an initial project scaffold.

## Documentation

- [ ] Any plan shown to the user was approved before code; direction was confirmed after project creation.
- [ ] The plan followed the request's intent, not its literal wording.
- [ ] Existing docs were reconciled before new work if they were an archive, contradicted the code, or named things that no longer exist; decisions that still govern the code were kept.
- [ ] A tracked feature or behavior change has a short plan entry; a rename, dependency bump, internal refactor, or trivial fix added none.
- [ ] Plan entries are at most ten lines with no file list, commit message, per-step log, or test counts; `## Done this release` has at most five one-liners, and nothing is checked under `## Next`.
- [ ] Architecture and any design doc describe only the current state: no step list, change history, file inventory, or superseded design.
- [ ] A removal or rename deleted its doc traces instead of adding a removal entry.
- [ ] No two decisions conflict without the older one marked `superseded`.
- [ ] The doc set is tiered and proportional: a small app may stop at README and plan, no doc exists without durable content, and the set does not exceed roughly a third of the source size without a stated reason.
- [ ] Every file, class, route, and command named in architecture or the README exists in the tree.
- [ ] `README.md` describes shipped behavior and how to build, run, and test it; planned capabilities are only in the plan.
- [ ] `AGENTS.md` gives only the stack, commands, and doc locations; the README owns commands and the build file owns versions, without duplication.
- [ ] Every doc update deleted or rewrote the text it made false; a diff for removed, renamed, replaced, or completed work is not all additions.
- [ ] The doc diff is proportional: a rename or small fix is about ten lines, a feature about thirty, and a scaffold one page per doc.
- [ ] No document describes a feature, command, or plan item that no longer exists.

## Language level

- [ ] The build file's language level was read before the first edit and recorded in the plan (when one exists) or review/final notes.
- [ ] Every added line uses the newest form that level supports; no older form was copied from surrounding code.
- [ ] Stack-specific syntax checks in the matching reference pass (for example, [flutter](flutter.md) for Dart).
- [ ] No form above the language level is used, and no experiment was enabled to reach one.

## Consistency

- [ ] The diff touches only the files and lines the change owns; no unrelated reformatting, reordering, renames, or refactors.
- [ ] In legacy codebases, untouched modules were left alone and new seams were placed at the touched boundary.
- [ ] New code follows the source's structure, architecture, and API choices.
- [ ] Edited code keeps its surrounding style unless the edit already touches the construct; deleted code was not modernized.
- [ ] Every class, interface, variable, constant, feature, and module is named for its role in this codebase; prompt or reference names were used only where they fit context and purpose.
- [ ] Names and flows that depart from the request's wording are explained in the plan or the result.
- [ ] Added code that could not use the current syntax has a `TODO` or a documented reason, plus a probable replacement.
- [ ] Unhandled errors and edge cases are named in a brief comment: what can fail, and why.
- [ ] Comments and documentation describe intent; they are not a scratchpad or a transcript.

## Per stack

Run the checks in the matching reference: [android](android.md) · [ios](ios.md) · [flutter](flutter.md) · [kmp](kmp.md).
