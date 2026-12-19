# Working on train-planner

The Rust server lives under `train-server`. Run Cargo from the workspace root so it uses the shared lockfile.

Read [CLAUDE.md](CLAUDE.md) for the project conventions and detailed commands.

Run these checks from the repository root.

```sh
nix develop -c cargo test
nix develop -c cargo clippy
```
