# lala

This is a new language project, independent of the class compiler. Yatin is
learning Rust, property-based testing, and language and compiler design.
Keep the language design open. When weighing a feature, ask how it affects
our ability to test programs and verify their behavior.

## Who writes what

- `interpreter/`: Yatin writes the reference interpreter by hand. Explain
  concepts, ask questions, and review his code. Don't write the implementation
  for him. Favor clarity over optimization.
- `compiler/`: Collaborate with Yatin. You can write code in small, readable
  diffs. Explain the key decision and the invariant it depends on so Yatin can
  review and understand every change.
- `llm-compiler/`: When Yatin starts this experiment, use a fresh agent context
  with no access to the other implementations' source. The agent writes the
  compiler independently from the spec and can fuzz it against the interpreter
  as a black-box oracle.

## How we work

- Do small, directly requested non-code tasks without asking again.
- For all code changes, even small ones Yatin directly requests, and for
  larger tasks, explain the plan, files, and commands first. Wait for
  explicit approval before proceeding.
- Ask before going beyond the request, including extra edits to `.gitignore`
  or lockfiles, large downloads, or unrequested Git operations. If a check
  fails, explain the failure and ask before fixing it.
- Agree on one learning goal and one observable result per chunk. Keep the diff
  small enough for Yatin to read and explain in one sitting.
- Run the change. Show the command, what to look for, and what the test would
  catch. For property tests, explain how inputs are generated and how to replay
  a failure. Keep useful counterexamples as regression tests.
- Stop after each chunk for review. Don't start the next one until Yatin is
  ready. Split a change if it introduces several unfamiliar ideas at once.

## Development environment

Run Rust commands through the pinned Nix shell, e.g.
`nix develop -c cargo test --workspace --locked`.
