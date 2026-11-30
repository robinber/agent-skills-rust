# Dependencies and release

Use this reference when adding, upgrading, or removing dependencies, changing
`deny.toml`, or verifying a crate intended for publication.

Contents: 1. Choosing and adding · 2. Ecosystem traps and trade-offs ·
3. Resolution and lockfile · 4. Advisory checks · 5. Build scripts and generated
code · 6. Publication

## 1. Choosing and adding

- Verify the crate name, source, features, and version in the workspace
  manifest, lockfile, resolved source, or upstream docs. Inherit an existing
  workspace dependency when appropriate. For a new registry dependency,
  `cargo add <name>[@<version>] -F <features>` updates the manifest.
  For a local path, vendored crate, or offline workspace (`--offline`), read the
  resolved versions from `[workspace.dependencies]`, `Cargo.lock`, and the
  vendored source directly instead of guessing older major versions from memory.
- For a registry crate, inspect `cargo info <name>@<version>` (Cargo 1.82+):
  a `+deprecated`
  version suffix, the features, and `rust-version`. It does not print the
  README; follow its documentation and repository links for that. `cargo add`
  does not warn about deprecated or tombstone releases.
- Check RustSec even when the repository configures nothing
  (`cargo deny check advisories` or `cargo audit`). Do not silently add or pin
  a crate flagged unmaintained, unsound, or deprecated; report it.
- Write calls against the documentation of the resolved version. When it is a
  newer major version than you know, read the breaking section of its
  changelog first.

Before adding or upgrading, answer proportionally to impact:

- why the dependency is necessary, and whether std or an existing dependency
  already suffices;
- which default features it activates, and whether `default-features = false`
  with explicit features is the better contract;
- whether its types appear in the public API, making its semver part of yours;
- whether the lockfile delta is larger than expected or duplicates major
  versions of significant crates (`cargo tree -d --target all`;
  `cargo tree -i <crate> -e features` shows who enables what);
- whether its license, source, and provenance satisfy repository policy;
- whether it raises the effective MSRV;
- whether a git or wildcard dependency is truly indispensable (approval rule in
  `SKILL.md`).

## 2. Ecosystem traps and trade-offs

Standard-library facilities that fit the declared MSRV come first (see
`references/idioms.md`), and established repository dependencies win. When
selecting a new third-party crate, avoid deprecated, archived, or
RustSec-flagged packages commonly recalled from older code:

| Avoid in new code | Prefer | Reason |
|---|---|---|
| `bincode` | `postcard` (compact / `no_std`), `wincode`, or `rkyv` (zero-copy) | Permanently unmaintained (`RUSTSEC-2025-0141`) |
| `backoff` | `backon` | Unmaintained (`RUSTSEC-2025-0012`) |
| `paste` | `pastey` | Archived and unmaintained (`RUSTSEC-2024-0436`) |
| `instant` | `web-time` | Archived and unmaintained (`RUSTSEC-2024-0384`) |
| `derivative` | `derive_more` or manual impls | Unmaintained (`RUSTSEC-2024-0388`) |
| `async-std` | `tokio` or `smol` | Discontinued |
| `tempdir` | `tempfile` | Deprecated; insecure temporary directory creation |
| `failure`, `error-chain` | `thiserror` (`2` targets `core::error::Error` in `no_std`) or `anyhow` | Superseded by standard error traits |

When the repository has not already chosen a crate, weigh these structural
trade-offs before adding one:

- **HTTP clients**: prefer blocking `ureq` in synchronous CLIs and tools so
  they do not pull in an async runtime; in async services (`reqwest`), prefer
  `rustls` with platform root verification over implicit OpenSSL unless native
  platform TLS is required.
- **TOML configuration**: use `toml` for Serde parsing and serialization, and
  `toml_edit` whenever editing user-owned files whose comments and formatting
  must survive.
- **Dates and time**: prefer `jiff` over `chrono` in greenfield code without
  existing ecosystem coupling, for explicit civil vs zoned types and DST-safe
  arithmetic.
- **Secrets in memory**: use `secrecy` (`SecretString`, `SecretBox`) when
  credentials cross module boundaries so `Debug` redaction and zeroize-on-drop
  hold by default.
- **Parsers and builders**: prefer `winnow` over `nom` for new combinator
  parsers, and a hand-written builder (or `bon` when macro generation pays off)
  over `derive_builder`.

## 3. Resolution and lockfile

- Never run a bare `cargo update` inside a change; update only what the change
  needs with `cargo update <crate> --precise <version>`.
- Resolve within the declared MSRV: `resolver = "3"` (edition 2024 default) or
  `resolver.incompatible-rust-versions = "fallback"` makes Cargo 1.84+ prefer
  dependency versions compatible with `rust-version`.
- Keep version requirements honest. A lockfile can hide that `"1.0"` actually
  needs a later 1.x API; published libraries can check lower bounds with
  `cargo +nightly update -Zdirect-minimal-versions` followed by a build.
- Respect a configured dependency cooldown (`registry.global-min-publish-age`
  or `registries.<name>.min-publish-age`, Cargo 1.100): the resolver ignores
  versions published inside the window unless `Cargo.lock` already holds them.
  Without approval, never reach a fresher version by lowering the age, setting
  `resolver.incompatible-publish-age = "allow"`, editing `Cargo.lock` by hand,
  or switching to a git source. When the only fix for an advisory is still
  inside the window, report it and let the user decide (approval rule in
  `SKILL.md`). An approved bypass covers one command and leaves the
  configuration unchanged:
  `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update <crate> --precise <version>`.
- A repository without a cooldown is a candidate for the setup in
  `references/project-setup.md`; suggest it rather than adding it unasked.
  Never present a cooldown as proof that a dependency is safe: older Cargo
  ignores it, and it does not cover versions without a recorded publish time
  or git, path, and vendored sources.
- Remove dependencies that are no longer used. On Cargo 1.100 or newer the
  built-in `cargo::unused_dependencies` lint is the first signal, because it
  comes from the build itself rather than from a scan of the source. It
  covers `[dependencies]` and `[build-dependencies]` of the selected packages
  only, so keep `cargo machete`, `cargo shear`, or the
  `unused_crate_dependencies` lint for `[dev-dependencies]` and for older
  Cargo. Before removing a flagged dependency, check every feature and target
  row: one used only behind a feature or a `cfg` becomes optional or
  target-specific instead, and one listed only to enable a feature or pin the
  version of a transitive dependency is a documented false positive (for a
  pin, Cargo's documentation suggests moving it under
  `[target."cfg(false)".dependencies]`).

## 4. Advisory checks

Run every configured supply-chain gate (`cargo deny`, cargo-vet's
`supply-chain/`, cargo-audit configuration) and treat it as necessary
evidence, not proof of a sound dependency decision. Do not overstate coverage:
cargo-deny ignores `unsound` advisories in transitive dependencies unless
`advisories.unsound = "all"`, and `cargo audit` only warns about unsound,
unmaintained, and yanked crates unless run with `-D`.

In `deny.toml`, keep `bans.multiple-versions = "warn"` unless strict
single-version lockstep is required. Hard `"deny"` breaks whenever upstream
proc-macro ecosystems migrate gradually (such as `syn` major transitions),
forcing brittle `=x.y.z` pins on direct dependencies that block patch and
security updates; audit duplicate runtime crates with `cargo tree -d --target
all` instead.

## 5. Build scripts and generated code

- Keep `build.rs` minimal, deterministic, and hermetic. Write generated files
  only under `OUT_DIR`, never into tracked source directories.
- Emit Cargo 1.77+ double-colon directives (`println!("cargo::rerun-if-changed=...")`,
  `cargo::rerun-if-env-changed`, `cargo::rustc-cfg`, `cargo::metadata`); fall
  back to single-colon `cargo:` lines only when the declared MSRV is below 1.77.
- Declare every custom `cfg` emitted by `build.rs` with
  `println!("cargo::rustc-check-cfg=cfg(name, values(...))")` (Cargo 1.80+) so
  `unexpected_cfgs` checks both names and values.
- Isolate generated bindings (`tonic::include_proto!`, `prost`, `bindgen`) in a
  dedicated module (such as `mod pb`) or `-sys` crate. Scope generated-code
  lint allowances (`#![allow(..., reason = "...")]`, plus
  `#![expect(clippy::allow_attributes_without_reason, reason = "...")]` when
  the generator emits bare `#[allow]`) strictly to that module, never to the
  crate root.

## 6. Publication

For a package intended for publication, validate the package artifact, not only
the workspace checkout:

- inspect the packaged file list (`cargo package --list`) for missing or
  accidental files;
- check metadata: description, license and readme paths, repository, keywords,
  and categories;
- confirm the docs.rs configuration and feature defaults produce the intended
  documentation (see `references/project-setup.md`);
- build the package as distributed with `cargo package` or
  `cargo publish --dry-run`; when crates depend on unpublished siblings, use
  `cargo package --workspace` or `cargo publish --workspace --dry-run`
  (multi-package publishing is not atomic);
- compare the public API against the latest published release with the
  compatibility review in `references/api-design.md`;
- confirm the changelog and version follow the repository's release
  convention.

Publish from CI with crates.io trusted publishing
(`rust-lang/crates-io-auth-action`), granting `id-token: write` to the publish
job only, instead of a long-lived token secret. The first publish of a crate is
still manual.

A required release row that cannot run follows the unavailable-tool rules in
`references/workflow.md`.
