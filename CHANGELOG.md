# Changelog

## Unreleased

- Route Rust work by the decision at hand. Keep feature selection, MSRV,
  scoped approvals, and verification evidence in the entrypoint.
- Verify standalone guides against their commands and links. An explicit
  behavior change can update its old tests while preserving other assertions.
- Scope snapshot acceptance, constrain feature matrices to supported
  combinations, and preserve worker panic behavior when replacing Crossbeam.
- Account for Windows path prefixes and roots when confining relative input.
- Add ecosystem anti-drift replacements for unmaintained or RustSec-flagged
  crates (`bincode`, `backoff`, `paste`, `instant`, `derivative`, `async-std`),
  structural crate trade-offs (`ureq` vs `reqwest`, `toml_edit`, `jiff`,
  `secrecy`, `winnow`, `bon`), and `bans.multiple-versions = "warn"` guidance
  for `deny.toml`.
- Add modern `build.rs` (`cargo::` 1.77+, `cargo::rustc-check-cfg` 1.80+) and
  generated-code isolation guidance.
- Update starter lints to add `[workspace.lints.rustdoc]` denials, drop
  `rust_2018_idioms` on edition 2024, and document release and macOS/large-workspace
  `dev` Cargo profile tuning.
- Add Serde wire-contract and boundary-validation rules (`#[serde(try_from)]`,
  `#[serde(untagged)]` error erasure, `deny_unknown_fields` vs `flatten`),
  pure-core / deterministic-fakes testing guidance, Rust 1.92–1.94 stdlib
  additions (`RwLockWriteGuard::downgrade`, `array_windows`, `MaybeUninit`
  slice methods, `{Vec,String}::into_raw_parts`, `cargo clean --workspace`),
  and hot-path async/memory defaults (`Future` size, `yield_now`, `Box<str>`,
  `clone_from`, opaque `struct Error` option).
- Tighten procedural prose in `references/workflow.md`.
- Add Rust 1.101 guidance. `idioms.md` says when `#[optimize(size)]` helps, why
  `#[optimize(speed)]` does not replace `opt-level`, and that
  `incompatible_msrv` misses the attribute. `ownership-raii.md` records that
  `let _ = DropGuard::new(..)` no longer compiles by default
  (`let_underscore_drop_guard`). `Result::into_ok` is left out: its
  stabilization was reverted just before the release. Checked against the
  1.101.0 release notes and the Reference, and compiled on Rust 1.100.1 and
  1.101.0.
- Assume Rust and Cargo 1.99. Remove the fallbacks for older toolchains, the
  toolchain-floor table of `lints.md`, and the version labels up to 1.99, and
  keep a version only on features from 1.100 or later. `SKILL.md` says to check
  each API against the declared MSRV when it is older. Every standard library
  item that loses its label was compiled and run on Rust 1.99.1.
- State the scope of `CARGO_BUILD_WARNINGS=deny` in `lints.md` only, the limits
  of a dependency cooldown in `project-setup.md` only, and the constraints on
  `Drop`, `mem::forget`, and `AsyncDrop` once in `ownership-raii.md`.

## 2.2.3 — 2026-11-29

Corrected:

- `ownership-raii.md`: the `DropGuard` example rolls back a partial batch
  through an exclusive borrow. Normal scope exit and early return through
  `?` drop the guard even under `panic = "abort"`.
- `unsafe.md`: `catch_unwind` at a callback boundary catches only unwinding
  Rust panics. An abort build requires panic-free callbacks to keep the
  foreign caller alive.
- `concurrency.md`: a pinned future can borrow local data across `select!`
  iterations. A supervised task can keep running while a branch handler waits.
- `idioms.md`: a public `Box` can express ownership or dynamic dispatch.
  Irrefutable `Ok` patterns with `Infallible` require Rust 1.82, and spelling
  the type as `Result<T, !>` requires 1.100.
- `project-setup.md`: one package can contain a library and multiple binaries.
  Use a workspace when targets need separate packages.

## 2.2.2 — 2026-11-29

Corrected:

- `lints.md`, `workflow.md`, `project-setup.md`: `CARGO_BUILD_WARNINGS=deny`
  is not the only way Cargo's own lints fail. A lint set to `deny` in
  `[lints.cargo]` fails the build by itself; `build.warnings = "deny"` fails
  on lints left at `warn` while their warning remains, and leaves manifest
  warnings that are not lints, such as an unused manifest key, as warnings.
  Checked with `unused_dependencies` on Cargo 1.100.1.
- `lints.md`: on Clippy 1.100.1 the `allow-*-in-tests` keys cover helpers in
  a standalone package's `tests/`, but not those in a workspace member's
  `crates/member/tests/`, which still need `#![cfg(test)]`; Clippy 1.99.1
  covers neither. A helper under `#[cfg(all(test, feature = "..."))]` needs
  `#[cfg(test)]` and `#[cfg(feature = "...")]` as separate attributes.
  Checked with the four keys on Clippy 1.99.1 and 1.100.1.

Added:

- `unsafe.md`: a `Box` handed over and taken back goes through
  `Box::into_raw` and `Box::from_raw`, or `Box::into_non_null` and
  `Box::from_non_null` from MSRV 1.99, rather than `Box::leak`, whose
  documentation calls rebuilding a `Box` from the leaked reference a grey area
  to avoid. The `NonNull` pair was compiled on Rust 1.98.0 (E0658), 1.99.1,
  and 1.100.1.

## 2.2.1 — 2026-11-29

Corrected:

- `errors.md`: an error type gets the traits its consumers need, not
  `Error` and `Send + Sync + 'static` everywhere. `?` needs a `From` impl of
  the target error type, and the blanket impls of `anyhow::Error` and
  `Box<dyn Error + Send + Sync + 'a>` set their own bounds; `source()`
  chaining and sending a value to another thread keep theirs. A
  `tokio::spawn` result returns through its `JoinHandle` with
  `Send + 'static` alone. Compiled with Tokio 1.54.1 on Rust 1.100.0.
- `SKILL.md`, `workflow.md`: a required gate that fails only for an unrelated
  pre-existing cause, shown by the same check on the base tree or by
  authoritative CI for the base commit, gives `COMPLETE WITH GAPS` with the
  scoped claim, or `BLOCKED` when the contract requires the gate to pass
  before commit. A failure the change introduces, that involves its surface,
  that no baseline explains, or that leaves the requested outcome unproven
  stays `BLOCKED`.

## 2.2.0 — 2026-11-12

Corrections and additions from an audit of the references: every checkable
claim was compared with primary sources or compiled on Rust 1.99.1, and the
rules were compared with code and history written under the skill.

Corrected:

- `api-design.md`: a bound on a type definition makes adding one later
  breaking, not relaxing it; a moved item keeps a deprecated re-export in a
  published crate; the `core::range` types exist; "dyn-compatible" replaces
  "object-safe"; `cargo semver-checks` needs `--baseline-rev` for unpublished
  crates.
- `concurrency.md`: an `if let` scrutinee guard still deadlocks on edition
  2024; `significant_drop_in_scrutinee` is a nursery lint; `block_on` has a
  documented bridge from blocking threads; `Relaxed` is correct for plain
  counters.
- `errors.md`, `lints.md`, `correctness-safety.md`, `cli-systems.md`: the
  cited Clippy lints are off by default; an unfulfilled `#[expect]` warns; a
  lock is poisoned by any panic while the guard is held; operators wrap only
  without `overflow-checks`; only `init()` panics on a second logger.
- `idioms.md`: the limits of `incompatible_msrv`, and the conditions under
  which std replaces `parking_lot`, `crossbeam-channel`, `once_cell`, and
  `assert!(matches!(..))`; `extract_if` versions per collection.
- `project-setup.md`, `dependencies-release.md`: `rustfmt.toml` needs
  `edition`, not only `style_edition`; `dead_code_pub_in_binary` belongs in
  `main.rs`; `cargo info` does not print the README; `cargo update <crate>
  --precise` is the documented form.
- `ownership-raii.md`: the `Transaction` example names its state `armed`,
  explains its discarded rollback error, and states the engine assumption
  behind not rolling back after a failed commit.
- `unsafe.md`: `static mut` has a stated exception, and the example no longer
  reads as a justification for `unsafe`.

Added, each from an observed failure:

- Errors: every error type implements `Error` and is `Send + Sync + 'static`;
  the top level prints the whole chain; a denied `expect` lint never turns a
  bug into a logged fallback.
- Concurrency: a section on deadline threads and callbacks (UI run loops, OS
  callbacks, real-time audio).
- Unsafe and FFI: discharge the callee's `# Safety` clauses, bound generic
  `Send`/`Sync` impls, use `core::ffi` integer types, and give every foreign
  entry point a panic backstop.
- Tests: a test must be able to fail; removing a test, or changing docs to
  match code, needs a stated reason; an untestable fix is reported as a gap.
- Workflow: a required gate that did not run blocks the commit, and gates are
  rerun after integrating other work.
- Input and CLI: path joining and check-then-act races, `println!` on a closed
  stdout, deterministic output order, and redacting values rather than classes.
- Starter lints: `missing_debug_implementations`.

Removed duplicated text: the restraint section of `api-design.md`, the
suppression rules repeated in `drift-control.md`, and the repeated manifest
rows of `workflow.md`. `SKILL.md` and the references grow by 68 lines in total.

## 2.1.0 — 2026-11-12

Rust 1.100 and Cargo 1.100 stabilizations. Each rule names the toolchain floor
it needs and keeps the earlier guidance below that floor.

- `core::mem::DropGuard` for one-off scope cleanup: a compact example, the
  guard contract applied to its closure, `DropGuard::dismiss` instead of
  `mem::forget`, and when a named guard type is still the right tool. It
  replaces `scopeguard::guard` and `defer!` only; the on-unwind and on-success
  guards have no std equivalent.
- Cargo's own lints (`cargo::unused_dependencies`,
  `cargo::missing_lints_inheritance`): on by default, invisible to
  `-D warnings` and `RUSTDOCFLAGS`, and failed only by
  `CARGO_BUILD_WARNINGS=deny`. A new toolchain-floor row records that Cargo
  1.79 to 1.99 ignores `[lints.cargo]` with a warning and Cargo 1.78 or older
  rejects the manifest, so the starter policy adds no table by default.
  `unused_dependencies` is the first signal for unused dependencies, with its
  documented blind spots (`[dev-dependencies]`, unselected packages, narrowed
  target selection) and false positives.
- Never type: `!` for errors that cannot happen when the MSRV is 1.100 or
  newer, `Infallible` (now its alias) below, and `let Ok(v) = result;` for
  both. The fallback to `!` in every edition follows the compiler rather than
  the MSRV; the fix is a type annotation.
- Dependency cooldown: recommend `registry.global-min-publish-age = "7 days"`
  for new projects as a mitigation, not a gate, with its limits. Bypassing or
  shortening a configured cooldown now needs explicit approval.

Checked against the Rust 1.100.0 release notes, the Cargo 1.100 reference,
RFC 3923, and the standard library sources; the behavior of older Cargo was
observed on 1.99.1, where the `DropGuard` example was also type-checked and
run against a copy of its API. Nothing was compiled or run on a 1.100
toolchain.

## 2.0.0 — 2026-10-31

Core and structure:

- Rewrite `SKILL.md` as a lean core (296 → 186 lines): Rust quality defaults up
  front, one routing table, a short precedence and approval section, and a
  four-line report (State, Changed, Verified, Not covered) replacing the
  multi-section completion schema and the stop matrix.
- Let the repository contract grant standing, scoped approvals, and treat
  `CONTRIBUTING.md` and AI-contribution policies as part of that contract.
- Add `references/idioms.md`: modern std replacements for legacy crates gated
  by MSRV, ownership in signatures, exhaustive matching, porting from
  object-oriented languages, and performance defaults.
- Add `references/project-setup.md`: workspace layout, MSRV and toolchain
  choices, a verified starter lint table and `clippy.toml`,
  `style_edition = "2024"`, lockfile and `deny.toml` policy, a CI baseline
  with `CARGO_BUILD_WARNINGS=deny`, and docs.rs `doc_cfg` setup.
- Consolidate duplicated rules, remove the contradictory third-copy
  duplication rule, add contents blocks to long references, and use "user"
  consistently.
- Remove the `evals/` suites, command-fixture markers, and phrase pinning; the
  validator now checks only frontmatter, links, reference routing,
  placeholders, and release consistency.

Rules agents commonly miss:

- Tests: never edit, ignore, or weaken a test to get green; confirm a filtered
  test actually ran; observe snapshot mismatches before accepting them;
  stress-run flaky fixes; no `env::set_var` in tests.
- Errors: never swallow a failure to avoid a panic, put context in error
  variants instead of bare `#[from]`, report each cause once, and treat
  poisoned locks as invariant panics.
- Dependencies: never write crate names, versions, features, or APIs from
  memory; read `cargo info` for deprecated or tombstone releases; check
  RustSec even when unconfigured; never run a bare `cargo update`; resolve
  within the MSRV; use `cargo package --workspace` and crates.io trusted
  publishing; know cargo-deny's transitive `unsound` default and
  `[bans.std-replacements]`.
- API and ownership: additive features, one public path per item,
  `impl RangeBounds` for range parameters, compile-time `Send` assertions,
  `#[must_use]` guards and the `let _ =` pitfall.
- Concurrency and observability: lock guards in `match` scrutinees, no runtime
  inside a runtime, `select!` cancellation and futurelock, concurrent-map
  references as lock guards, `Span::enter()` across `.await`, secrets in
  `#[instrument]`, and escaping control characters in terminal and log output.
- Correctness and unsafe: `floor_char_boundary`, `strict_*` arithmetic,
  `cast_signed`/`cast_unsigned`, float comparison and casts, provenance APIs,
  unsafe soundness as a module property, `extern "C"` panics abort since 1.81,
  Miri many-seeds and strict provenance, and stable sanitizer targets.
- Modern idioms verified on Rust 1.99.1, including `if let` guards, trait
  upcasting, `get_disjoint_mut`, `extract_if`, `try_update` instead of the
  deprecated `fetch_update`, and `let Ok(v)` for infallible results.

Short compiled examples cover an error enum with context, a commit/rollback
guard, and a `SAFETY` comment.

## 1.4.0 — 2026-08-16

- Make divergence, not copy count, the duplication trigger: two copies of a rule
  that must agree are already a defect once nothing forces them to agree, and a
  second copy needs either one owner or a test that pins both and fails if they
  drift.
- Treat copies that have already diverged as a finding in their own right:
  establish the correct behavior, state why, and pin it with a regression test
  that fails against the rejected one, rather than preserving both behind a flag.
- Add a verification-selection step for checks no scoped command can reach —
  recorded identity or hash sets, generated files, cross-crate surface scans, and
  documentation mirroring a computed value — with an explicit gap report when the
  repository does not enumerate them.
- Add a `drift-control` behavior eval suite and two verification-scoping cases
  covering the new rules, including the already-diverged and
  similar-code-different-reasons boundaries.

## 1.3.0 — 2026-08-04

- Add a routed ownership and RAII reference covering when scope-bound cleanup
  fits, exactly-once guard ownership, skipped destructors, and the limits of
  `Drop`.
- Require explicit fallible finalization for observable errors, explicit async
  shutdown, and explicit business commits, with RAII limited to safe fallback
  cleanup.
- Add activation and adversarial behavior evals for infallible guards,
  fallible finalization, commit/rollback, and async shutdown, plus validator
  contract checks that keep the lifecycle rules discoverable.
- Model fallible finalization by retained, consumed, or indeterminate effects
  instead of assuming every `Err` preserves ownership.
- Move evals to a plural task-class schema and validate the union of mandatory
  references so additive classification is mechanically enforced.

## 1.2.0 — 2026-08-03

Cross-review hardening (Codex technical axis, Grok operational axis):

- Bind `COMPLETE` to the decision-table minimum verification of every
  applicable task class; "never invent blocking conditions" applies only
  beyond that floor.
- Define the approved unsafe surface as the minimal set of FFI entrypoints,
  types, and operations the task names or necessarily implies.
- Split nested-rule resolution into cumulative, narrower-scope, and
  relaxation cases; a nested relaxation on the same scope and concern is a
  conflict, never a specificity override.
- Require baseline evidence (pre-change tree or CI history) before labeling a
  failure pre-existing; without it the classification is indeterminate.
- Treat panics reachable from untrusted input without prior fallible
  validation as boundary errors regardless of local invariant comments, and
  panics in private helpers reachable from public APIs as caller-visible.
- Correct the FFI layout rule (`repr` attributes do not make nested fields
  FFI-safe; require `improper_ctypes*` to pass), the Windows argv caveat for
  `cmd.exe`/batch files, continuous draining of piped child streams, the
  atomicity-versus-crash-durability split for file replacement, and the
  allocator-exhaustion scope of the typed-error rule.
- Map bare imperatives to normative levels, make the `todo!`/`unimplemented!`
  ban explicit, and close the review-output versus completion-schema ordering
  contradiction.
- Add five adversarial behavior evals and validator contract-phrase checks so
  the new enforcement semantics cannot silently rot.
- Align activation fixtures with additive routing (review, dependency, and
  arithmetic scenarios load their new references) and validate every eval's
  reference list against the decision table parsed from `SKILL.md`.

Initial normative-semantics rework:

- Add explicit HARD / DEFAULT / ADVISORY normative levels and forbid promoting
  defaults into hard gates.
- Make task classification additive across decision-table rows.
- Resolve same-level policy disagreements by applicability and specificity;
  block only on genuinely incompatible outcomes for the same scope.
- Define objectively when a gate is required and classify observed failures as
  introduced, affected pre-existing, unrelated pre-existing, or indeterminate.
- Add a mandatory final diff audit and a per-command verification schema with a
  baseline-failures section.
- Rework the panic contract semantically: recoverable boundary conditions never
  panic, policy-permitted internal invariant panics need no separate approval,
  and the implicit panic surface (indexing, arithmetic, borrows) is audited.
- Scope unsafe approval: a task naming an FFI/unsafe surface counts as approval
  for that exact surface; add an FFI ABI/ownership contract checklist.
- Correct the atomic-ordering rule (no default ordering; justify success and
  failure orderings separately) and clarify that async-aware lock guards may
  cross `.await`.
- Separate the Rust 1.81 suppression-syntax floor from the Cargo 1.74 manifest
  lint-table floor in `SKILL.md`.
- Preserve deliberate repository lint-group policy instead of declaring it
  unacceptable; forbid only newly enabling whole `nursery`/`restriction`.
- Make `thiserror` conditional on repository convention and unify the
  fallibility-naming rule with idiomatic constructor names.
- Extend the semver checklist (`#[non_exhaustive]`, `repr`, re-exported
  dependency types, macros) and defer to the Cargo SemVer chapter as
  authoritative.
- Add `references/review.md` (finding standard, review passes, output order),
  `references/correctness-safety.md` (arithmetic, conversions, untrusted
  input, resource bounds), and `references/dependencies-release.md`
  (dependency hygiene, publication verification).
- Extend `references/cli-systems.md` with filesystem and child-process I/O
  rules and `references/testing.md` with compile-fail, snapshot, benchmark,
  and fuzzing escalation rows.
- Turn size thresholds into analysis triggers, distinguish knowledge from
  syntactic duplication, and add an anti-overengineering policy.
- Accept standard source-checkout directory names while keeping the
  `rust-strict` install-directory contract in discovery validation.
- Allow a release version to be prepared before its matching Git tag exists;
  still reject tags newer than `VERSION`.
- Align the README pin example with the current release so `main` validation
  remains green after tagging.

## 1.1.0 — 2026-08-03

- Define deterministic policy precedence, exact approval semantics, stop
  conditions, and mandatory `COMPLETE` / `COMPLETE WITH GAPS` / `BLOCKED`
  reporting.
- Make the error reference the sole panic-contract source and add task-based
  reference routing.
- Reduce `SKILL.md` to the always-loaded core; add concurrency, semver,
  target/feature-matrix, and unavailable-tool guidance.
- Replace divergent multi-tool clones with one canonical checkout, a
  version-scoped Claude symlink, and Grok reuse of Claude skills.
- Add static validation, command-shape fixtures, behavioral evaluation cases,
  a Kira native-discovery matrix for Codex/Claude/Grok, and pull-request CI.

## 1.0.2 — 2026-08-03

Fixes from independent Claude Code review of the public v1.0.1 tree.

- Remove project jargon ("the slice"); require operator sign-off for new `unsafe`.
- Install: prefer real checkouts over symlinks; document silent Claude Code
  symlink discovery failures; require directory name `rust-strict`; Windows note.
- Correct pre-Cargo-1.74 lint fallback (crate attributes / CLI flags, not
  package `[lints]`).
- Align fallible-`new` / `try_new` guidance (convention-dependent throughout).
- README: published URL; drop hardcoded "currently" version line.
- Docs: `private_intra_doc_links` is warn-by-default under `-D warnings`.
- Quality floor wording: "different, explicitly scoped policy".
- Template: mention `CLAUDE.md` alongside `AGENTS.md`.

## 1.0.1 — 2026-08-03

Operability and portability fixes from independent Codex review.

- Install: Codex / Claude Code / Grok path matrix and GitHub URL.
- Verification: derive toolchain, package scope, and feature rows; no hardcoded
  `+nightly` / `--all-features` baseline.
- Fix malformed canonical `cargo clippy` template (feature/target before `--`).
- Supply chain: full `cargo deny check` (includes bans).
- MSRV vs toolchain separation; Rust 1.81 skill-syntax floor and fallbacks.
- Docs: scoped `cargo test --doc` when runnable examples change.
- Unsafe: Edition 2024 checklist; secret-safe Debug; async Send decision table.
- Drift: default strict profile overridable via `AGENTS.md`.
- Metadata: `--locked` only with a committed lockfile; dual rustfmt filenames;
  LICENSE copyright holder.

## 1.0.0 — 2026-08-03

Initial portable release.

- Base: most robust project-local skill (range-replay lineage).
- Portable rules from moe-sim and kira.
- References: workflow, lints, testing, docs, api-design, errors, unsafe,
  cli-systems, drift-control.
- Install docs + `AGENTS.md` snippet template for consuming projects.
