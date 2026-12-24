---
name: rust-strict
description: >-
  Implements, debugs, ports, reviews, and verifies Rust code in a Cargo repository.
  Covers crate or workspace setup, Rust diffs, and changes to Cargo features,
  dependencies, toolchains, or release checks. Standalone Rust explanations
  do not need this skill.
---

# Rust Strict

Deliver the requested behavior in the affected crate. Preserve the contracts
its callers rely on and verify the change on the configuration that uses it.
For a review, lead with defects and their consequences for callers.

## Establish the contract

Read the applicable repository instructions, the affected manifest, and the
code, tests, or CI job that defines the behavior in question. For contributions,
check the project's contribution and AI policy. Distinguish the execution
toolchain from the package's declared `rust-version` (MSRV), including values
inherited from the workspace. The references assume Rust and Cargo 1.99 and give
a version only for features that need a later release. When the declared MSRV is
older, check each API, lint, and manifest key against it before use.

Explicit user decisions take precedence over repository conventions, then this
skill's defaults. Apply path-specific rules in their scope. Where two binding
requirements genuinely conflict and the requested outcome leaves the choice
open, quote both and pause the affected part. Continue independent work.
`must` and `never` mark requirements. `should` and `prefer` leave room for
repository evidence or a justified design choice.

Never fabricate verification, knowingly introduce undefined behavior, expose
secrets, or claim support for an untested configuration. These constraints
apply even with approval.

## Change and review

- Make the smallest coherent change. Trace the behavior through its callers.
  Keep domain logic separate from I/O where practical and validate boundary
  inputs—including deserialized data—into types that rule out invalid states.
- Borrow values you only inspect. Give stored data an owner and clone for a
  real ownership need. Keep public APIs small. Return errors from reusable
  library logic so the application controls output and process exit.
- Handle recoverable failures where a caller can act on them. Preserve useful
  causes and context. An invariant panic needs the contract in
  `references/errors.md`. Never silence a meaningful error or ship
  `todo!` or `unimplemented!`.
- When the request explicitly changes behavior, update the obsolete expectation
  and preserve assertions for unaffected cases. Never weaken tests to make a
  failure disappear. Ask when the intended behavior is ambiguous.
- Check dependency names, resolved versions, features, RustSec status, and APIs
  against the actual source rather than memory. Never add deprecated or
  unmaintained crates silently. Keep features additive and honor the declared
  MSRV.

Get scoped approval before adding or widening `unsafe`, weakening a lint or
supply-chain policy, raising or lowering the declared MSRV, breaking a published
or reused API, adding a git or wildcard dependency, or editing generated or
vendored files against repository policy. A named user decision or a documented
standing exception covers its stated scope. A request naming an FFI boundary
covers the minimum unsafe operations it requires. Each still needs a local
safety proof. Without approval, report the affected work as **BLOCKED**.
Name the scoped approval or standing exception you relied on in the report.

## Choose the relevant reference

Start with the row that answers the decision in front of you. Open additional
references when the change crosses their respective boundaries.

| Decision | Reference |
|---|---|
| Which checks establish completion for this change? | `references/workflow.md` |
| Which test, fake, feature row, filter, or oracle exercises the behavior? | `references/testing.md` |
| How should a Rust diff review prioritize and substantiate findings? | `references/review.md` |
| How should new crate, workspace, profile, or CI policy be set up? | `references/project-setup.md` |
| Which lint, check-cfg, suppression, toolchain, or MSRV policy applies? | `references/lints.md` |
| Which ownership signature, standard API, pure-core boundary, or performance idiom fits? | `references/idioms.md` |
| Do public types, traits, Serde contracts, feature flags, or caller guarantees change? | `references/api-design.md` |
| How should errors, panics, and their causes reach callers? | `references/errors.md` |
| Who owns a resource, and can cleanup, commit, or shutdown fail? | `references/ownership-raii.md` |
| Are inputs, deserialized values, offsets, sizes, or conversions checked at the boundary? | `references/correctness-safety.md` |
| What makes this unsafe operation, safe abstraction, or FFI boundary sound? | `references/unsafe.md` |
| Can cancellation, contention, future size, backpressure, or a callback break an invariant? | `references/concurrency.md` |
| How do filesystem, CLI, stream, or child-process boundaries behave? | `references/cli-systems.md` |
| Which crate choice, dependency, build script, advisory, or packaging check applies? | `references/dependencies-release.md` |
| Which public documentation, examples, or doctests changed? | `references/docs.md` |
| Does the change add conflicting logic, broad suppressions, or unrelated responsibilities? | `references/drift-control.md` |

## Verify and report

For code and manifest changes, apply the minimum evidence for the touched
surface in `references/workflow.md`. Start with the smallest check that can
fail for the requested behavior. Select the actual package, target, and
features. Check that the expected test ran. Widen for affected dependents,
platforms, or repository gates, including checks outside Cargo that consume a
changed file. Inspect the final diff.

A filtered test, a host build, and a pinned toolchain each support different
claims. Report the exact command, result, and material gaps. For a static-only
review, respect the execution limit and distinguish findings from assumptions.
For code or manifest changes, finish with **State**, **Changed**, **Verified**,
and **Not covered** when relevant.

- **COMPLETE** means the requested work, minimum evidence, and required gates
  are complete and passing.
- **COMPLETE WITH GAPS** means the work is done and the evidence supports the
  requested outcome, with a relevant check unavailable or an unrelated failure
  verified on the base revision.
- **BLOCKED** applies when a missing decision, prerequisite, or check prevents
  the requested outcome, or a required gate fails on the change or for an
  undetermined reason. A mandatory pre-commit gate also blocks the commit
  until it passes. Use the failure classification in `references/workflow.md`.
