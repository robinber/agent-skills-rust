# Documentation

## 1. What to document

- Document every public crate, module, type, function, trait, and method meant
  for others. Under `missing_docs`, a short sentence is enough for obvious
  items, but it must say something the name and signature do not (the unit,
  the invariant, when the value is absent); `/// Returns the text.` is noise.
- Start with a one-line summary of about 15 words, then explain the contract:
  what it is for, how to use it, and the caveats that affect callers. Explain
  parameters in prose; do not add `# Arguments`, `# Parameters`, or `# Returns`
  sections.
- Add `# Errors`, `# Panics`, and `# Safety` sections whenever the item can
  fail, panic, or carries unsafe preconditions.
- Document the end state only. No design journals, "we chose X over Y",
  "previously...", or guideline-compliance notes in rustdoc, READMEs, or
  comments.
- Comment private code only where the reason is not obvious from the code.
  Generated code and internal organizing modules need little documentation.

## 2. Examples

- Write examples as if they will be copied into another crate: short, runnable,
  and showing the behavior the reader needs. Hide only compile scaffolding.
- Use `?` in examples, with a hidden `fn main() -> Result<...>` or a trailing
  `# Ok::<(), Error>(())`, never `.unwrap()`.
- Doctests are part of the correctness surface. A rustdoc build does not run
  them; run `cargo test --doc` when runnable examples change.

## 3. Gates

Use the scoped rustdoc command in `references/workflow.md` for content
rendered by rustdoc, including an embedded README. Set
`RUSTDOCFLAGS="-D warnings"` to catch warnings such as broken intra-doc
links. Run doctests when a runnable example changes. For a standalone guide,
exercise the changed command or check the changed link directly. Apply any
additional checks required by the repository.
