# ccb (legacy Rust build)

Legacy Rust build of **Claude Codex Bridge** — kept under the original `ccb`
naming (binary `ccb`, daemon `ccbd`, config `.ccb/ccb.config`, crates `ccb-*`,
tmux `@ccb_*`, env `CCB_*`). Maintained on the `ccb` branch for backward
compatibility alongside the rebranded `ccbr` (on `master`).

## Build / Run
```bash
cargo build --release
```

## Test
```bash
cargo test --workspace -- --test-threads=1
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --check
```

This branch tracks the pre-rebrand snapshot; new forward development happens on
`master` (`ccbr`).
