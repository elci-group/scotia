# Scotia

Scotia is a Rust-based Semantic Decision Ledger for agent workflows. It records structured telemetry that agents already emit, such as tool calls, errors and model routing hints, in a Git-native audit log. It does not read hidden chain-of-thought.

## Start here

- [Scotia](scotia/README.md): setup, CLI, TUI, daemon and wrapper usage.
- [deliver](deliver/README.md): the separate validator for file, command and Git checks included in this repository.

The Scotia package is in [`scotia/`](scotia/Cargo.toml), not the repository root.

~~~sh
cargo run --manifest-path scotia/Cargo.toml --bin scotia -- --help
~~~

Review logs before sharing or committing them. Structured telemetry can contain prompts, file paths or tool output.
