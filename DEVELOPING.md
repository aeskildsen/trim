# Developing trim

This document tells you how to build, test and release trim.

## Toolchain

trim needs Rust 1.95 or later (`rust-version` in `Cargo.toml`). The Nix dev shell (`flake.nix`) supplies all tools: Rust with clippy and rustfmt, git, `just`, actionlint, `gh`, hyperfine for the benchmark, and Tailor. Run each command in it, for example `nix develop -c just test`. With direnv and nix-direnv, run `direnv allow` once; the shell then loads when you go into the folder.

### Just recipes

The shared `just` recipes come from Tailor (`just/tailor.just`); `just/project/` has the commands of trim. Run `just --list` to see them all.

| Recipe | What it runs in trim |
|---|---|
| `just check` | The fast check: the tests (`just test`). The tests are fast, so there is no separate fast check |
| `just test` | `cargo test` |
| `just lint` | actionlint, `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings`. `just lint correct` runs `cargo fmt` first |
| `just build` | `cargo build --release` into `target/release/` |
| `just release <x.y.z>` | Makes the annotated tag `v<x.y.z>` (see [Release](#release)) |

`nix build` makes the Nix package into `result/bin/trim`.

## Release

trim uses [Semantic Versioning](https://semver.org/). `Cargo.toml` holds the version, and each release has a tag `v<version>`. There are no releases on crates.io and no prebuilt binaries.

1. In a pull request, set the new version in `Cargo.toml`, run `cargo check` to update `Cargo.lock`, and move the `Unreleased` items in `CHANGELOG.md` to a section for the new version.
2. Merge the pull request, then update the local `main`.
3. Run `nix develop -c just release <version>`. The recipe makes the tag only if `Cargo.toml`, `Cargo.lock` and `CHANGELOG.md` agree with the version.
4. Push the tag with `git push origin v<version>`.

## Benchmark

`bench/run.sh` measures the speed and the correctness of trim. It uses public repositories at fixed commits. `bench/repos.tsv` lists them: ripgrep, the Home Assistant frontend and core, and SuperCollider.

In each repository, the script makes test branches from real commits. The commits are 10, 100, 1,000 and 10,000 commits below the tip. For each commit, the script makes four branches:

| Branch | Content | Correct result |
|---|---|---|
| `bench/dN-merged` | The commit | `merged` |
| `bench/dN-rebased` | The change of the commit, as a new commit | `rebased` |
| `bench/dN-squashed` | The change of the commit, in two commits | `squashed` |
| `bench/dN-open` | The change of the commit, with one more line | Not found |

The script measures each repository three times: with a split commit-graph, with a single-file commit-graph and without a commit-graph.

```sh
nix develop -c bench/run.sh                  # all repositories
nix develop -c bench/run.sh ripgrep          # one repository
TRIM=path/to/other/trim BENCH_LABEL=other nix develop -c bench/run.sh
```

The first run downloads approximately 1.5 GB into `$XDG_CACHE_HOME/trim-bench`. Each run writes a TSV file into `results/` in that directory. The header of the script lists all settings.
