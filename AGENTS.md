# AGENTS.md

## Project Overview

`rust-nix-template` is a minimal template repository for building and containerizing Rust applications with Nix Flakes and `naersk`. The crate currently compiles a single binary (`hello`, edition 2021) from `src/main.rs`.

- **Language & Toolchain:** Rust (edition 2021, `stable` channel via `rust-toolchain.toml`)
- **Build & Dev Environment:** Nix Flakes (`flake.nix`, `naersk`, `flake-utils`, `nixpkgs-unstable`) with optional `direnv` integration (`.envrc`)
- **Containerization:** Multi-stage `Dockerfile` (pinned `nixos/nix` -> `scratch`) driven by `Makefile`
- **CI/CD & Maintenance:** GitHub Actions (`ci.yml`, `ci-nix.yml`, `ci-flake.yml`), Dependabot (`.github/dependabot.yml`), and stale-issue config (`.github/stale.yml`)

## Repository Structure

- `src/main.rs` — Binary entry point (`hello`) with unit tests
- `Cargo.toml`, `Cargo.lock` — Rust package manifest and lockfile
- `rust-toolchain.toml` — Pins Rustup channel (`stable`)
- `flake.nix`, `flake.lock` — Nix flake defining `packages.default` (via `naersk`, following `nixpkgs`) and `devShells.default` for `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`
- `.envrc` — Activates `use flake` automatically when `direnv` and `nix` are available
- `Dockerfile`, `.dockerignore` — Runs `nix build` in a pinned `nixos/nix` image and copies the runtime Nix store closure and `result/` into a `scratch` image
- `Makefile` — Wraps `docker build` / `docker run` with Git metadata and version parsed from `Cargo.toml`
- `.github/workflows/ci.yml` — Runs `rustfmt`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` on PRs and pushes to `main`
- `.github/workflows/ci-nix.yml` — Runs `nix build` and `nix run` on PRs and pushes to `main`
- `.github/workflows/ci-flake.yml` — Weekly scheduled PR to update `flake.lock`
- `.github/dependabot.yml` — Weekly Dependabot updates with a 7-day cooldown for `github-actions`, `docker`, and `cargo`
- `.vscode/` — Recommends `rust-lang.rust-analyzer`, enables `formatOnSave`, excludes `.direnv`

## Build, Run & Verification Commands

### Nix

```sh
nix develop        # Enter dev shell (cargo, rustc, rustfmt, clippy, rust-analyzer)
nix build          # Build release binary via naersk into ./result
nix run            # Build and execute the default package
nix flake update   # Update flake.lock inputs
```

### Rust / Cargo

```sh
cargo fmt --check                        # Formatting check enforced by .github/workflows/ci.yml
cargo fmt                                # Format Rust sources
cargo clippy --all-targets -- -D warnings # Lint check enforced by .github/workflows/ci.yml
cargo check                              # Fast compile check
cargo build                              # Build locally into target/
cargo run                                # Build and run locally
cargo test                               # Run Cargo tests (enforced by .github/workflows/ci.yml)
```

### Docker & Make

```sh
make               # Alias for `make build` (runs `docker-build`)
make build         # Build Docker image tagged <repo-dir>:<Cargo.toml version>
make run           # Run the built Docker image (`docker run --rm ...`)
```

## Conventions & Important Details

- **Single source of version:** `Cargo.toml` (`version`) is parsed by `Makefile` via `grep -m 1 version Cargo.toml`. Keep `version` as the first matching line in `[package]`.
- **Coupled binary name:** Renaming `package.name` in `Cargo.toml` requires updating `CMD ["/bin/hello"]` in `Dockerfile` and regenerating `Cargo.lock`.
- **Nix flake visibility & lockfiles:** Nix flakes only evaluate Git-tracked files; untracked files are invisible to `nix build` until staged. `naersk` builds offline from `Cargo.lock`, so keep `Cargo.lock` synchronized with `Cargo.toml`.
- **Generated & ignored artifacts:** `.gitignore` ignores `.direnv`, `result`, and `target/`; `.dockerignore` excludes `.git`, `.direnv`, `result`, and `target`. Avoid committing build artifacts or manually editing `flake.lock` / `Cargo.lock`.
- **GitHub Actions hardening:** All third-party GitHub Actions in `.github/workflows/` are pinned to 40-character commit SHAs with explicit minimal `permissions:`. Maintain SHA pinning when adding or updating workflow actions.
- **Commit style:** Recent history uses Conventional Commits (`feat(ci): ...`, `fix(dependabot): ...`, `build(deps): ...`). Prefer concise, single-line Conventional Commit messages in English.

## Agent Guidelines

- Keep changes minimal, idiomatic, and aligned with this repository's template purpose.
- After Rust changes, run `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` (and `nix build` / `nix run` when Nix is available).
- After Nix or container changes, verify `nix build` / `nix run` and `make build` / `make run` when the tools are available.
- Never manually edit `flake.lock` or `Cargo.lock`; regenerate them with `nix flake update` or Cargo.
- Update this `AGENTS.md` whenever repository structure, build commands, or CI workflows change.
