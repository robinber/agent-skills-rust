# Workflow and verification

Contents: 1. Execution row · 2. Command shapes · 3. Minimum evidence ·
4. Manifest edits · 5. Feature and platform widening · 6. Required gates and
failures · 7. Scope escalation · 8. Final diff audit

## 1. Execution row

Read the repository sources that exist before choosing commands:

- `Cargo.toml` and inherited workspace package and lint tables;
- `rust-toolchain.toml` for the execution toolchain;
- package or inherited `rust-version` for the declared MSRV;
- `rustfmt.toml` or `.rustfmt.toml`, `clippy.toml`, `.cargo/config.toml` and
  any files it `include`s;
- `deny.toml`, cargo-vet's `supply-chain/`, CI workflows, and documented
  `justfile` or `Makefile` gates.

Record package, target, feature row, platform, toolchain, and MSRV separately.
Cargo aliases and task runners are conveniences; report the underlying command
when it matters to the evidence.

## 2. Command shapes

Adapt placeholders from repository evidence. Put package, target, and feature
selection before `--`; put rustc or Clippy lint flags after it.

```bash
cargo fmt --all --check
cargo clippy -p <package> <target-selection> <feature-selection> -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc -p <package> --no-deps <feature-selection>
cargo deny check
cargo metadata --no-deps --format-version 1
cargo +<msrv> check -p <package> <target-selection> <feature-selection>
cargo check -p <package> --target <target-triple> <feature-selection>
```

Use `--all-targets` for Clippy when tests, examples, or benches changed. Add
`--locked` when a committed lockfile exists and the repository expects locked
resolution. Test commands are in `references/testing.md`.

On Cargo 1.97 or newer, `CARGO_BUILD_WARNINGS=deny` denies rustc, Clippy, and
rustdoc warnings in one setting; older Cargo ignores it, so keep `-D warnings`
on MSRV rows. From Cargo 1.100 it also fails on Cargo's own `cargo::*` lints
left at `warn`, which `-D warnings` never reaches (scope and blind spots are in
`references/lints.md` and `references/dependencies-release.md`). When a clean
rebuild of local packages is needed without wiping cached dependencies, use
`cargo clean --workspace` (Cargo 1.93+).

Make mass or mechanical rewrites with syntax-aware tools (`cargo fix`,
`cargo clippy --fix -p <package>`, rust-analyzer renames), then audit the
diff.

## 3. Minimum evidence

Each touched surface adds its row. These rows are the floor for `COMPLETE`
whenever the needed tools are available.

| Surface | Minimum evidence |
|---|---|
| Formatting only | rustfmt check |
| Private logic | Focused test exercising the change, scoped Clippy |
| Bug fix | Regression test that fails before the fix and passes after, scoped Clippy |
| New package or workspace member | rustfmt, Clippy on all targets, tests, rustdoc for the new package |
| Public API | Scoped Clippy, behavior tests, rustdoc, changed doctests; `cargo semver-checks` for published libraries when available |
| Guards, `Drop`, finalization | The lifecycle tests in `references/ownership-raii.md` |
| Async, threads, locks, atomics | Deterministic tests including cancellation and shutdown paths (`references/concurrency.md`) |
| `unsafe` or FFI | Safe-API tests plus Miri, a sanitizer, or a documented fallback |
| Public rustdoc, including a README embedded as crate docs | Scoped rustdoc build and doctests for changed runnable examples |
| Standalone README or contributor guide | Check the changed command, link, or example where readers will use it. Run its repository documentation gate when one exists. |
| Manifest, lint, feature, toolchain, or dependency edit | The row for its class in section 4 |
| MSRV-sensitive change | Repository MSRV job or an explicit MSRV check |
| Generated or vendored code | Regenerate or patch upstream, then build the affected row |
| Cross-package behavior | Affected package and direct dependents; workspace when policy or reach requires it |
| Code review | Inspect contract, diff, tests, and claimed evidence; run risk-scoped checks when execution is allowed; list unrun checks |
| Release verdict | Every repository-required release row |

A behavior claim needs a test that exercises the touched behavior. Formatting,
prose, lint-only, and metadata changes need no new tests.

## 4. Manifest edits

| Edit class | Examples | Minimum evidence |
|---|---|---|
| Metadata-only | description, readme, authors, keywords | `cargo metadata` |
| Lint, toolchain, or feature policy | `[lints]`, features, `rust-version`, profiles | Affected static baseline and relevant rows |
| Dependency or supply chain | dependency source, version, features, lockfile, `deny.toml` | Affected build and test row plus configured deny checks |
| Target wiring | `[[bin]]`, examples, proc macros, build scripts, path dependencies | Checks and tests for each affected host or target boundary |

When an edit could be metadata-only or policy-changing, inspect its effect
through `cargo metadata`; if doubt remains, treat it as policy-changing.

## 5. Feature and platform widening

Run, or explicitly report as uncovered, every row the change can affect:

| Trigger | Required widening |
|---|---|
| `cfg(...)` or target-specific dependency | Relevant target triple and feature row |
| `no_std` or `alloc` boundary | `--no-default-features` and the supported target or build mode |
| Mutually exclusive features | One valid invocation per supported combination; never force `--all-features` |
| Optional runtime or backend | Each changed backend row and the shared default row |
| Proc macro | Host compilation plus a consumer or expansion test |
| Build script | Host execution, `cargo::` directives (1.77+) and `cargo::rustc-check-cfg` (1.80+), emitted code, environment inputs, `rerun-if-*` behavior (`references/dependencies-release.md`) |
| Platform FFI | Supported target build plus boundary tests, or a documented unavailable target |
| Shared workspace policy | Every inheriting member or the canonical workspace gate |

Use the repository's supported rows first. For an additive feature set,
`cargo-hack` can enumerate rows:

```bash
cargo hack check -p <package> --each-feature --no-dev-deps
cargo hack check -p <package> --feature-powerset --depth 2 --no-dev-deps
cargo hack check -p <package> --rust-version
```

For mutually exclusive backends, run the explicit CI rows or pass
`--feature-powerset --mutually-exclusive-features a,b --exclude-all-features`
(plus `--at-least-one-of a,b` when one is required); `--each-feature` and
`--depth` alone do not exclude invalid pairs. `--rust-version` targets the
package MSRV. Run `--no-dev-deps` only in an isolated checkout because
`cargo-hack` temporarily edits manifests.

Cross-compilation proves compilation, not runtime behavior on the target.

## 6. Required gates and failures

A gate is required when the user, the repository, or the requested verdict
requires it, or when it is the only check covering an affected configuration.
When a check is unavailable, record the diagnostic, run the closest fallback,
and name what remains unverified: a missing optional tool unrelated to the
change still allows `COMPLETE`; a relevant gap or pending CI allows at most
`COMPLETE WITH GAPS`; a missing outcome-critical proof is `BLOCKED`.

Classify failures before assigning a state. Calling one pre-existing requires
matching evidence from the base tree or authoritative base CI.

| Failure | Effect on a required gate |
|---|---|
| Introduced by the change | `BLOCKED`. Fix it and rerun the gate. |
| Pre-existing and affected | `BLOCKED`. If not worsened, report any narrower claim independent evidence supports. |
| Pre-existing and unrelated | `COMPLETE WITH GAPS` when independent evidence covers the change, or `BLOCKED` if the contract requires a green pre-commit gate. Leave unrelated fixes out of scope. |
| Indeterminate | Obtain a baseline or narrower proof; until established, `BLOCKED`. |

When execution is restricted, deliver the static review or uncommitted diff.
If the user explicitly requests a commit with skipped checks, name them in the
commit message while honoring mandatory pre-commit gates. Rerun applicable
gates after any rebase, merge, or cherry-pick that integrates other work.

## 7. Scope escalation

Start narrow and widen only as evidence requires: focused test → affected
package and feature row → direct dependents or adjacent targets → workspace or
release matrix. Widen immediately when policy mandates a broader gate or when
public contracts, shared build policy, or cross-package behavior change.

## 8. Final diff audit

Before choosing a state:

1. Inspect the full diff and changed-file list; every file must belong to the
   requested or necessary scope.
2. Inspect manifest, feature, lockfile, visibility, public-API,
   lint-suppression, generated-file, and dependency deltas.
3. Remove debug output, secrets, placeholder code, stale comments, accidental
   formatting churn, and unrelated refactors.
4. Write comments, commit messages, and PR text for readers who never saw the
   session: no references to prompts, iterations, or discarded attempts.
5. Make sure the report describes the final diff, not an intermediate state.
