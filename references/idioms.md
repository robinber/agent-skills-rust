# Idiomatic and modern Rust

Use this reference when writing, restructuring, or porting Rust code. It lists
the idioms coding agents most often get wrong; it does not restate the
language.

Contents: 1. Modern std over legacy crates · 2. Ownership in signatures ·
3. Types, control flow, and pure core · 4. Porting from other languages ·
5. Performance and memory

## 1. Modern std over legacy crates

Prefer the std facility when it preserves the required behavior and fits the
declared `rust-version`. Clippy's `incompatible_msrv` flags many
too-new library items, but not syntax, trait bounds, or test code; only a
build on the MSRV toolchain proves compatibility. Modernize code you touch,
not unrelated code.

| Instead of | Prefer | Since |
|---|---|---|
| `lazy_static!`, `once_cell::sync::Lazy` (with std; `no_std` keeps `once_cell`) | `std::sync::LazyLock` | 1.80 |
| `once_cell::sync::OnceCell` with infallible init (`get_or_try_init` is unstable) | `std::sync::OnceLock` | 1.70 |
| `once_cell::unsync::Lazy` | `std::cell::LazyCell` | 1.80 |
| `atty` | `std::io::IsTerminal` | 1.70 |
| `crossbeam::scope` | `std::thread::scope` when an automatically joined child's panic may propagate to the parent. If the caller handles the error returned by Crossbeam, join explicitly and preserve that contract. | 1.63 |
| `num_cpus::get` when sizing a worker pool | `std::thread::available_parallelism()` returns a fallible estimate. Preserve the caller's error or fallback policy. | 1.59 |
| `memoffset` | `std::mem::offset_of!` | 1.77 |
| `home`, `dirs::home_dir` for the home directory only | `std::env::home_dir` | 1.87 |
| `as_any()` / `as_super()` helper methods | trait upcasting (`&dyn Sub` to `&dyn Super`) | 1.86 |
| `unwrap()` on `Result<T, Infallible>` | `let Ok(v) = result;`, or `result.into_ok()` inside an expression | 1.82 (`let`), 1.101 (`into_ok`) |
| `std::convert::Infallible` or an empty enum as the "cannot happen" type in new code | the never type `!`, including `Result<T, !>` (`Infallible` is its alias) | 1.100 |
| `scopeguard::guard`, `defer!` (cleanup that always runs) | `std::mem::DropGuard` (`core::mem::DropGuard` in `no_std`) | 1.100 |
| parsing or unwrapping inside an arm after a guard | `if let` guards (`Some(s) if let Ok(n) = s.parse() =>`) | 1.95 |
| `retain` plus clones or index loops to remove and collect | `extract_if` | 1.87 (`Vec`, `LinkedList`), 1.88 (hash collections), 1.91 (B-tree collections) |
| `windows(N)` with manual slice-to-array conversion or indexing | `<[T]>::array_windows::<N>()` | 1.94 |
| `Atomic*::fetch_update` (deprecated in 1.99) | `try_update`, or `update` when the closure cannot fail | 1.95 |
| `parking_lot::Mutex` chosen only for speed, not for fairness, timed or mapped guards, or the absence of poisoning | `std::sync::Mutex` (futex-based on Linux since 1.62 and on Windows since 1.78) | 1.62 |
| `parking_lot::RwLock` chosen only for write-to-read lock downgrading | `std::sync::RwLock` with `RwLockWriteGuard::downgrade(guard)` | 1.92 |
| `crossbeam-channel` with a single consumer and no `select!`, timer channels, or send timeouts | `std::sync::mpsc` | 1.67 |
| `async-trait` with static dispatch only | native `async fn` in traits | 1.75 |
| `F: Fn() -> Fut` bounds, unless the future must be `Send` (that needs unstable return type notation) | async closures and `AsyncFn*` bounds | 1.85 |
| `ptr::addr_of!` | `&raw const`, `&raw mut` | 1.82 |
| the `Captures` lifetime trick | `use<..>` precise capturing | 1.82 |
| `match` that only binds or returns early | `let ... else` | 1.65 |
| nested `if let` | let chains (edition 2024) | 1.88 |
| `#[allow(lint)]` plus a comment | `#[expect(lint, reason = "...")]` | 1.81 |
| `std::error::Error` in `no_std` code | `core::error::Error` | 1.81 |
| `os_pipe` | `std::io::pipe` | 1.87 |
| `fs2` / `fs4` file locks | `File::lock`, `File::try_lock` | 1.89 |
| `cfg-if` | `cfg_select!` | 1.95 |
| `assert!(matches!(..))` | `assert_matches!` (not in the prelude: `use std::assert_matches;`; the value must implement `Debug`) | 1.96 |
| `structopt` | `clap` with derive | — |

For retired or RustSec-flagged third-party crates (`bincode`, `backoff`,
`paste`, `instant`, `derivative`, and others) and ecosystem trade-offs, see
`references/dependencies-release.md`.

Keep `async-trait` or boxed futures when the trait must be usable as
`dyn Trait`. Native `async fn` in a public trait does not promise `Send`; see
`references/api-design.md`.

`DropGuard` covers only cleanup that always runs. Keep `scopeguard` for
`guard_on_unwind`, `guard_on_success`, and their `defer_*` macros; the guard
contract is in `references/ownership-raii.md`.

From Rust 1.100, an unconstrained diverging expression falls back to `!` in
every edition, not only 2024. This follows the compiler, not `rust-version`:
edition 2021 or older code that relied on the old `()` fallback, typically
`f()?;` where `f` is generic over its return type, fails on a 1.100 toolchain
with a `!: Trait` error. Name the type (`f::<()>()?;`), which compiles on every
toolchain. Do not pin an older compiler to avoid the error. Once the type is
named, an `#[allow(dependency_on_unit_never_type_fallback)]` has nothing left
to silence on any toolchain; remove it with the fix (1.100 removed the lint).

## 2. Ownership in signatures

- Borrow what you only read (`&str`, `&[T]`, `&Path`); take ownership of what
  you store (`String`, `Vec<T>`, `PathBuf`). Use `impl Into<String>` or
  `impl AsRef<Path>` for ergonomic constructors, not on every function.
- Return `&str` or `&[T]` rather than `&String` or `&Vec<T>`.
- Do not `clone()` to silence the borrow checker. Shorten the borrow, borrow
  disjoint fields separately, use `std::mem::take` or `replace`, the entry API,
  `get_disjoint_mut` (1.86), or indices. A clone is fine when the value is
  cheap or truly needs a second owner.
- Use `Rc` and `Arc` for real shared ownership, not as a borrow-checker escape.
- Prefer `&mut self` over interior mutability (`Cell`, `RefCell`, `Mutex`)
  unless the value is genuinely shared.
- Use `Cow<'_, str>` when a function usually borrows but sometimes allocates.

## 3. Types, control flow, and pure core

- Keep state machines, planners, protocol framing, and policy rules in pure
  functions or a core module/crate free of filesystem, network, ambient clock,
  and async-runtime dependencies. Pass time, randomness, and external effects
  as values or narrow domain ports (`Clock`, `impl Read`/`Write`), leaving
  runtimes, sockets, and OS APIs in outer adapters so core invariants are
  deterministically testable (`references/testing.md`).

- Match exhaustively on enums you own and avoid `_ =>` arms, so a new variant
  fails to compile at every decision point. Reserve `_` for foreign
  `#[non_exhaustive]` types or genuinely uniform cases.
- Model states as enums carrying their data, not as combinations of `bool` and
  `Option` fields that permit invalid states.
- Use iterator adaptors for transformations and a `for` loop when the body has
  side effects, complex early exits, or many `?` steps. Do not `collect()` into
  a temporary `Vec` only to iterate it again.
- Implement `From` only for lossless, infallible conversions and `TryFrom` for
  fallible ones. Never write a `From` that panics or silently truncates.
- Provide `Default` (derived when possible) when `new()` takes no arguments.
- Mark functions whose return value is the point (pure computations, builder
  methods returning `Self`, guard constructors) `#[must_use]`.
- Keep process exit at the CLI boundary. It skips destructors. If an existing
  CLI library offers a documented, exiting convenience method, use its
  fallible counterpart in reusable code and preserve both caller contracts.

## 4. Porting from other languages

Translate the design, not the syntax:

- Model data and its owner first; do not reproduce class hierarchies.
- Avoid `Manager`, `Service`, `Factory`, and `Helper` types that exist only to
  hold functions; use modules, free functions, and types named for what they
  are.
- Do not create a trait per struct with `Arc<dyn Trait>` just for mocking.
  Start concrete, move to generics when a second implementation exists, and use
  `dyn` when heterogeneity or code size requires it. In the report, name every
  new trait or generic parameter that has a single implementation and say why
  it exists.
- Do not implement `Deref` to simulate inheritance; `Deref` is for smart
  pointers.
- Hide internal storage and synchronization behind the owning type's methods
  when callers do not need access to its `Arc<Mutex<T>>` or `Rc<RefCell<T>>`.
  Expose `Box<T>` when boxed ownership is part of the contract. For example,
  returning `Box<dyn Trait>` lets the caller own the chosen implementation
  and invoke a consuming `self: Box<Self>` method.
- Replace exceptions with `Result`, null with `Option`, and runtime type checks
  with enums.

## 5. Performance and memory

- Write correct, clear code first; optimize only with a measurement in the
  release profile (a benchmark harness or a profiler).
- Avoid accidental allocation on hot paths: `Vec::with_capacity` when the size
  is known, reused buffers, `clone_from(&source)` when overwriting an existing
  owned `String` or `Vec` in loops, and `write!` into an existing `String`
  instead of repeated `format!`.
- Prefer `Box<str>` and `Box<[T]>` over `String` and `Vec<T>` when storing many
  long-lived, immutable heap sequences where spare capacity is wasted.
- For hot internal maps or sets whose keys are trusted (not attacker-controlled
  against hash-DoS), a fast non-cryptographic hasher (`rustc-hash` or `ahash`)
  can outperform the default SipHash.
- Prefer static dispatch on hot paths; use `dyn Trait` where heterogeneity or
  code size matters more.
- Add `#[inline]` only to small cross-crate functions with a measured benefit.
- Treat `#[optimize(..)]` (1.101) as a per-function hint, after the profile
  settings and only with a measurement:
  - `#[optimize(size)]` fits a large, rarely called function in a binary whose
    size matters. It can disable vectorization, so keep it off hot loops.
  - `#[optimize(speed)]` changes nothing at `opt-level` 2 or 3, and may not
    restore vectorization in an `s` or `z` build. There, raise the level of the
    hot package with `[profile.release.package.<name>] opt-level = 3`.
  - `#[optimize(none)]` is not an optimization barrier. Use
    `std::hint::black_box` in benchmarks.
  - Below MSRV 1.101 the attribute is a compile error, which
    `incompatible_msrv` does not report.
- In allocation-heavy binary crates, benchmark an alternative global allocator
  (`mimalloc` or `tikv-jemallocator`) on realistic workloads before adopting it;
  libraries never declare `#[global_allocator]`.
- Treat profile settings (`lto`, `codegen-units`, `panic = "abort"`) as
  deliberate repository choices; `panic = "abort"` changes cleanup guarantees
  (see `references/ownership-raii.md`).
- Never claim a speedup you did not measure.
