# Claude Code instructions for colorimetry-plot

## Purpose and relationship with colorimetry

`colorimetry-plot` generates SVG and PNG visualisations (chromaticity gamut
charts, spectral plots, etc.) from data produced by the
[colorimetry](https://crates.io/crates/colorimetry) crate. It was originally
a workspace member of the `colorimetry` repository and was extracted in May
2026 to reduce that crate's dependency footprint.

Repositories and local paths:
- `colorimetry` — `~/Projects/colorimetry` / `https://github.com/harbik/colorimetry`
- `colorimetry-plot` — `~/Projects/colorimetry-plot` / `https://github.com/harbik/colorimetry-plot`
- `cmx` — `~/Projects/cmx` / `https://github.com/harbik/cmx`

**Dependency direction:** `colorimetry-plot` depends on `colorimetry` and
`cmx`. Neither `colorimetry` nor `cmx` depends on `colorimetry-plot`.

For local development against an unpublished `colorimetry` build, add
temporarily to `Cargo.toml` (do not commit):

```toml
[patch.crates-io]
colorimetry = { path = "../colorimetry" }
```

## Pre-release / CI checks

Whenever code is modified or tests are run, execute in order:

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo check --all-targets
cargo test
cargo doc --no-deps 2>&1 | grep -i warning
```

All must pass with zero errors and zero warnings before marking work complete.

## Coding conventions

- Prefer editing existing files over creating new ones.
- Do not add docstrings, comments, or type annotations to code that was not
  changed.
- Private helper functions must not be linked from public doc comments.

## Release process

### 1. Update CHANGELOG.md

Move entries under `## Unreleased` into a new dated section.

### 2. Bump version

Edit `version` in `Cargo.toml`. If this release tracks a new `colorimetry`
minor version, bump `colorimetry = "x.y"` in `[dependencies]` accordingly.

### 3. Run checks

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo doc --no-deps
```

### 4. Commit and tag

```sh
git add Cargo.toml Cargo.lock CHANGELOG.md
git commit -m "chore: release vX.Y.Z"
git tag vX.Y.Z
git push origin main --tags
```

### 5. Publish

```sh
cargo publish
```

## cmx dependency

`cmx` is used in `src/chart/chromaticity/xy/gamut.rs` to embed an ICC
profile in PNG output. `cmx` itself depends on `colorimetry` and pins a
specific minor version. When `colorimetry` releases a new minor version:

1. Update `cmx` to use the new `colorimetry` pin and publish a new `cmx` patch.
2. Update `cmx = "x.y.z"` here to the new version.
3. Run checks and publish.
