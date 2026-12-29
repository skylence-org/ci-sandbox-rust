# ci-sandbox-rust

Minimal Rust project used to validate the Skylence CI shape on GitHub-hosted
runners. The private product repos run the same staged pipeline (format,
clippy, cargo-deny, tests, workflow lint) on self-hosted hardware; this
sandbox exists so the hosted-runner variant has visible, public run results.

## Local git hooks (lefthook)

`lefthook.yml` checks formatting before a commit; CI runs the other gates.
Install once per clone (hooks live in `.git/hooks`, which git never
clones):

```
brew install lefthook   # or: cargo install lefthook / go install github.com/evilmartians/lefthook@latest
lefthook install
```

- **pre-commit**: `rustfmt --check` on the staged `.rs` files. Nothing compiles.

Prereqs on PATH: `lefthook` and `rustfmt`. Clippy, `cargo deny check` and
`cargo llvm-cov --fail-under-lines 100` run in CI only.

Not a product. Expect force-pushes and churn.

<!-- demo PR to exercise dependency-review + PR-title checks -->
