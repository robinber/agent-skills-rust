# AGENTS.md snippet for projects using rust-strict

Copy and adapt the sections below into the consuming repository's `AGENTS.md`
(or `CLAUDE.md`, whichever your tool loads as the project agent contract).
Do **not** paste the full skill body here — only the project contract.

Use the canonical `.agents/skills/rust-strict` checkout for Codex and a
`.claude/skills/rust-strict` symlink for Claude Code; Grok can reuse the Claude
path. The install directory name must be `rust-strict`.

---

## Load order

1. This file — repository-wide agent rules and product constraints.
2. `README.md` — product scope and non-goals (if present).
3. `.agents/skills/rust-strict/SKILL.md`
   — required before changing, reviewing, debugging, or claiming verification
   for Rust or Cargo work. Claude and Grok may load the equivalent
   `.claude/skills/rust-strict/SKILL.md` symlink.
4. Rust policy files: `Cargo.toml`, `rust-toolchain.toml`, `.cargo/config.toml`,
   `.rustfmt.toml` or `rustfmt.toml`, `clippy.toml`, and `deny.toml` when they
   exist.
5. Subsystem documentation next to the code being changed.

Apply repository rules to their stated scope. When two binding rules govern
the same decision and the requested outcome leaves the conflict unresolved,
quote both and pause the affected work.

## Package facts

Fill in for this repository:

- Layout: single package at repo root / Cargo workspace members: …
- Edition: from package / workspace package metadata in `Cargo.toml`
- MSRV (`rust-version`): from package / inherited workspace package metadata
- Default toolchain: `rust-toolchain.toml` (if present)
- Nightly: only when required (document which commands, e.g. rustfmt options)
- Feature matrix: default features / CI feature rows (do not assume
  `--all-features` unless true here)
- Lint floor: do not weaken … (point at `Cargo.toml` `[lints]` /
  `[workspace.lints]`)
- Convenience gates: cargo aliases / `just check` / CI workflow paths
- Drift profile: use rust-strict defaults, or override thresholds here

## Domain contract (project-specific)

Keep product rules here, not in the shared skill:

- Module map or crate boundaries that agents must respect
- Error types and CLI exit-code map
- Secrets / redaction / credential transport rules
- Critical surfaces that need tests when touched
- Known pressure-zone files (current large modules)
- Domain duplication hotspots (search before adding another copy)
- Standing deviations from rust-strict, each with its exact scope and reason
  (for example "git dependencies allowed in `crates/proto`"); a documented
  deviation counts as approval for that scope only

## Working rules (optional short deltas)

- Make the smallest change that satisfies the request.
- Enforced in non-test code (if true here): `unsafe`, `unwrap`, `expect`,
  `todo!`, `unimplemented!`, `dbg!`, …
- Prefer typed errors over panics in non-test code.
