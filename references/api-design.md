# API design

Contents: 1. Shape · 2. Cargo features · 3. Serde and wire contracts ·
4. Async traits and auto traits · 5. Semver and compatibility

Follow the
[Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html);
the rules below are the ones most often missed.

## 1. Shape

- Expose the smallest surface that supports the use case. In binaries and
  application crates, default to `pub(crate)`.
- Give each public item one public path, and do not `pub use module::*`
  outside a deliberate prelude. After moving an item in unpublished code, leave
  no `pub use` alias behind; in a published or reused crate, keep a
  `#[deprecated]` re-export at the old path, because removing it is a breaking
  change.
- In an exported `macro_rules!` body, use `$crate::` for paths to items in the
  defining crate (for example, `$crate::helper()`). The path must be visible
  from the invocation site. Test the macro in a consumer crate that renames the
  dependency and defines its own `helper()` with a different return value.
  Assert that the macro returns the defining crate's value.
- Encode meaning in types: newtypes for distinct quantities and identifiers,
  enums for policy choices instead of `bool` parameters whose meaning is
  invisible at the call site. Private helpers may take a `bool` or a primitive
  when the scope is local and the intent obvious.
- Keep fields private when future layout changes should not break callers;
  expose constructors and accessors.
- Validate at construction (see `references/correctness-safety.md`). For
  fallible construction, follow the crate convention: `try_new`, `build`, or
  `TryFrom` when the crate distinguishes them from an infallible `new`; a
  fallible `new() -> Result<...>` or a domain name such as `open`, `bind`, or
  `connect` is fine when established.
- Use a builder when construction has optional knobs, validation, or
  order-sensitive setup.
- Put trait bounds on the `impl` blocks that need them, not on the type
  definition; `struct Cache<K: Hash>` spreads the bound to every use, and
  adding one later is a breaking change.
- Implement common traits when semantically correct (`Debug`, `Clone`, `Eq`,
  `Hash`, `Default`, `From`, `AsRef`). Every public type should implement
  `Debug`; for secret-bearing types, write a redacting `Debug` instead of
  deriving it.
- Mark public enums and structs expected to grow `#[non_exhaustive]` in
  published or reused crates. Downstream code must then add a wildcard arm and
  cannot use struct literals, so pair such structs with a constructor or
  builder. Leave closed sets, such as protocol states that callers must match
  exhaustively, exhaustive.
- Seal traits that downstream crates should not implement.
- Accept `impl RangeBounds<T>` when the operation has defined behavior for
  open, closed, and unbounded endpoints. Keep a concrete `Range<T>` when
  callers must supply a bounded half-open interval.

## 2. Cargo features

- Keep features additive. Enabling a feature may add items or capabilities; it
  must not remove items, change existing behavior incompatibly, or break code
  that compiles without it. Cargo unifies features across the dependency graph,
  so any dependent can enable them.
- Gate standard-library support behind a default `std` feature, never behind a
  `no_std` feature.
- Avoid mutually exclusive features; prefer runtime configuration, a trait, or
  separate crates. When exclusivity is unavoidable, fail with `compile_error!`
  naming the conflicting features and document the valid combinations.
- Use `dep:` for optional dependencies so they do not become implicit features,
  and weak `?` forwarding (`"serde?/std"`) so a feature does not force an
  optional dependency on.
- Share fixtures between integration tests under `tests/common/`. If tests
  need hooks inside the library, consider a non-default `test-util` feature
  and account for the public API it exposes.
- Feature names and defaults are public API; see section 5.

## 3. Serde and wire contracts

- In library crates whose purpose is not serialization, gate `serde` behind an
  optional `serde` feature (`dep:serde`, `serde/derive`) rather than making it
  a hard dependency.
- Treat serialized field and variant names (`rename_all`, `rename`), enum
  tagging (`tag`, `content`), and `#[serde(default)]` behavior as part of the
  compatibility contract.
- Avoid `#[serde(untagged)]` on non-trivial or user-facing inputs: Serde
  buffers the intermediate value and tries variants in declaration order,
  erasing the specific field error when every variant fails. Prefer an explicit
  tag or a custom visitor that dispatches on the input value kind.
- Never combine `#[serde(deny_unknown_fields)]` with `#[serde(flatten)]`
  (Serde does not support unknown-field rejection across flattened maps). Choose
  strictness deliberately: `deny_unknown_fields` on operator-authored config
  structs so typos fail loudly, and `#[serde(default)]` without
  `deny_unknown_fields` on external wire responses that may grow fields.
- Route invariant-bearing types through `#[serde(try_from = "...")]` (or a
  custom `Deserialize` impl) so deserialization cannot bypass validation; see
  `references/correctness-safety.md`.

## 4. Async traits and auto traits

A bare `async fn` in a public trait does not let callers require a `Send`
future, and rustc warns about it (`async_fn_in_trait`). Choose deliberately:

| Goal | Prefer |
|---|---|
| Multi-threaded executors | methods returning `impl Future<Output = T> + Send` |
| Single-threaded or embedded executors | `!Send` futures, with the executor assumption documented |
| Both | a `Send` variant generated with `trait_variant::make` |
| Dynamic dispatch | a dyn-compatible (formerly "object-safe") design with boxed futures |

`Send`, `Sync`, and `Unpin` are public contracts. An `Rc` or a non-`Send` guard
held across `.await` silently makes a future `!Send`, and only downstream code
fails. Pin the contract with compile-time assertions for key public types and
for the futures of key public `async fn`s:

```rust
const _: () = {
    const fn assert_send_sync<T: Send + Sync>() {}
    assert_send_sync::<Client>();
};

#[test]
fn fetch_future_is_send() {
    fn assert_send<T: Send>(_: &T) {}
    let client = Client::default();
    assert_send(&client.fetch("key"));
}
```

## 5. Semver and compatibility

Review compatibility for published libraries and reused workspace crates. For
internal binaries, review caller impact without semver tooling. Check for:

- removed or renamed public items, reduced visibility, changed signatures;
- removed or renamed features, changed defaults, newly invalid combinations;
- trait method additions, dyn-compatibility changes, downstream impl breakage;
- auto-trait changes (`Send`, `Sync`, `Unpin`);
- stronger generic or lifetime bounds, changed associated types;
- variants added to exhaustive public enums; `#[non_exhaustive]` added or
  removed;
- `repr`, layout, or ABI changes callers may rely on;
- dependency types re-exported or embedded in the public API;
- macro output and resolution visible downstream;
- new inherent methods or blanket impls that change method resolution;
- changes that raise the declared MSRV.

The Cargo Book's SemVer chapter is the authoritative list. Use the repository's
compatibility job when configured, otherwise `cargo semver-checks` when
practical:

```bash
cargo semver-checks --package <package>
```

It compares against the latest crates.io release by default; for an
unpublished crate, pass `--baseline-rev <rev>`. Its pass is supporting
evidence, not proof that semantic, layout, macro, or feature concerns are
covered. Breaking a published or reused API needs explicit approval (see
`SKILL.md`).
