# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

## Workflows (current)

| Workflow | Job | Runs on |
|----------|-----|---------|
| **CI** | Format (`cargo fmt --check`), Clippy (default + all features, `-D warnings`), Docs (`cargo doc --no-deps --all-features`, deny warnings) | ubuntu |
| **CI** | Test default (`cargo test`) | **Linux, macOS, Windows** |
| **CI** | Test hdf5 (`cargo test --all-features` + libhdf5 system deps) | **Linux, macOS, Windows** |
| **Package** | `cargo package` → inspect tarball vs required/optional/banned lists; `cargo package --list` vs `git ls-files --cached`; public API diff against tag `v0.4.0` via cargo-public-api (`RUSTDOCFLAGS=-D warnings`) | ubuntu |
| **Docker** | PR verification; on `Main`/tag: dual push to **GHCR** (`ghcr.io/limen-neural/nir-rs`) and **Docker Hub** (`$DOCKER_USER/nir-rs`), version + `latest` tags | — |
| **CI-Fuzz** | `cargo fuzz build` + short campaigns | nightly |

Dependabot covers Cargo + GitHub Actions. Docker build runs without secrets and never exposes `DOCKER_PAT` to PR code. Qodana removed from all repos; DeepSource (`.deepsource.toml`) runs **rust** and **secrets** analyzers.

## Toolchain

- `rust-version = "1.98.1"`; Docker and CI run 1.98.1
- Dual-licensed MIT/Apache-2.0; vendored fixtures BSD-3 (attributed in `tests/fixtures/README.md`)
- Docs: rustdoc deny warnings; README/CHANGELOG/COMPATIBILITY/CITATION.cff audited for shipped-vs-planned accuracy

## Conventions

- Root `Cargo.toml` pins nothing (`cargo update` safe); **fuzz** pins `cargo-fuzz` in `fuzz/Cargo.toml` only
- Doc examples must compile under the feature config that builds them
- 0.x semver: breaking public API → minor, never silent patch

## Related

- [Testing and Fixtures](Testing-and-Fixtures)
- [Project Structure](Project-Structure)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
