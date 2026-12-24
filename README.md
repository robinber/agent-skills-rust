# rust-strict

`rust-strict` gives coding agents instructions for changing and reviewing Rust crates. The agent reads the project's `Cargo.toml`, CI, and contributor instructions before it chooses which APIs to use and which tests to run.

A change behind a Cargo feature can go untested even when `cargo test` passes. The skill tells the agent to enable the feature, check that the affected test actually ran, and report the command it used.

## What the skill covers

- **Rust versions, dependencies, and build scripts.** The skill assumes Rust 1.99 or newer. Before using a newer API, check the crate's minimum supported Rust version (MSRV) in `Cargo.toml`. Before adding a dependency, check std first, avoid retired or RustSec-flagged crates, and use `cargo::` / `check-cfg` directives in `build.rs`. [Dependencies](references/dependencies-release.md)
- **Lint exceptions.** Scope a Clippy suppression to the item that needs it and explain why. `#[expect]` flags the exception for removal when the warning disappears. [Lints](references/lints.md)
- **Public APIs, Serde, and errors.** Give callers distinct error variants or an opaque error struct when they need to recover in different ways. Keep Cargo features additive and validate deserialized types at the boundary. [Errors](references/errors.md) · [API design](references/api-design.md)
- **Ownership and cleanup.** A guard can release a lock in `Drop`. A file writer whose final flush can fail needs an explicit operation that returns the error to its caller. [Resource lifetimes and RAII](references/ownership-raii.md)
- **Async work and cancellation.** Give spawned tasks an owner. If a future updates shared state before an `.await`, work out what the next caller will see if that future is cancelled there. [Concurrency](references/concurrency.md)
- **Input and `unsafe` code.** Check arithmetic on sizes supplied by callers before allocating. When a block dereferences a raw pointer, explain what keeps it valid and aligned at that point. [Input safety](references/correctness-safety.md) · [Unsafe Rust](references/unsafe.md)
- **Tests and review.** Choose checks for the crates, targets, and features the diff touches. Before calling a CI failure pre-existing, verify that the same check failed the same way on the base commit. [Verification](references/workflow.md) · [Review](references/review.md)

The [full instructions](SKILL.md) also link to guides on starting a workspace, writing CLI tools, and testing documentation examples.

## Use it in a project

From the root of a consuming Git repository, install the skill at the name its metadata declares. A submodule records the revision used by that project.

```sh
git submodule add https://github.com/robinber/agent-skills-rust.git .agents/skills/rust-strict
```

On an existing clone of a project that already tracks this submodule, run `git submodule update --init -- .agents/skills/rust-strict`. The [project template](templates/AGENTS.snippet.md) shows how to reference the same checkout from other agents and where to put project-specific CI commands.

> Use $rust-strict to review this diff. Which crates and features does it affect, and which tests cover the change?

## Working on the skill

To check a change to the skill, run the validator from this repository in a Python 3 virtual environment.

```sh
python3 -m pip install -r requirements-dev.txt
python3 scripts/validate_skill.py
```

It checks the skill metadata, local links, reference index, and version numbers. See the [changelog](CHANGELOG.md) for past changes. Clarifications get a patch release, changes to default thresholds can ship in a minor release, and breaking a documented guarantee requires a major release.

[MIT license](LICENSE)
