<!-- Wiki Keeper (Grok Bot): refreshed against nir-rs main f2d6177 (0.4.5) on 2026-10-15 -->

# CI/CD and Infrastructure

<details>
<summary>Relevant source files</summary>

Source files for this page:

- [.github/workflows/ci.yml](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/ci.yml)
- [.gitignore](https://github.com/Limen-Neural/nir-rs/blob/main/.gitignore)
- [AGENTS.md](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md)

</details>



This section provides a high-level overview of the automation, containerization, quality enforcement, and packaging infrastructure used by the `nir-rs` project. The system is designed to ensure strict cross-platform compatibility, enforce semantic versioning across releases, maintain high test coverage, and provide reproducible development environments for contributors. The project enforces a strict Rust toolchain pin (`1.99.0`) across all environments [AGENTS.md:54](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md#L54), [.github/workflows/ci.yml:32](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/ci.yml#L32).

Sources: [AGENTS.md](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md), [.github/workflows/ci.yml:1-238](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/ci.yml#L1-L238)

---

## What changed in 0.4.5

- **`ci.yml` did not change** between `b4dc783` and `f2d6177`.
- **`package.yml`**: new required packaged files (Synfire manifest, license and 5 `.nir` files, plus the overflow hex fixture), and a third semver check `serde,hdf5` against crates.io 0.4.4 under patch rules (PR #65).
- **Cursor cloud image** (`.cursor/Dockerfile`, `.cursor/environment.json`): the image's Rust toolchain is no longer hidden behind a per-user `CARGO_HOME`, and the install step now prefetches and builds tests with `--locked` (PRs #64, #66).
- **No Docker release image.** The root release image and the Docker Hub/GHCR workflow were retired in PR #58 [CHANGELOG.md:38-42](https://github.com/Limen-Neural/nir-rs/blob/main/CHANGELOG.md#L38-L42). Only editor/agent dev containers remain.

---

## Infrastructure Overview

The `nir-rs` infrastructure is orchestrated primarily via GitHub Actions workflows, static analysis configurations, container environments, and local shell scripts. 

### Automation and Code Space Mapping

The following diagram maps the CI/CD system components to their respective code entities and output targets.

**CI/CD Pipeline Architecture**
```mermaid
graph TD
    subgraph "Workflows"
        CI[".github/workflows/ci.yml"]
        PKG[".github/workflows/package.yml"]
        COV[".github/workflows/coverage.yml"]
    end

    subgraph "Code Entities and Scripts"
        FMT["cargo fmt"]
        CLP["cargo clippy"]
        TST["cargo test"]
        SEM["cargo-semver-checks"]
        BAR["scripts/quality-bar.sh"]
    end

    subgraph "Dev environments (no release image)"
        DC[".devcontainer/devcontainer.json"]
        CUR[".cursor/environment.json + Dockerfile"]
        BS["scripts/agent-bootstrap.sh"]
    end

    CI --> FMT
    CI --> CLP
    CI --> TST
    PKG --> SEM
    PKG --> TST
    COV --> TST
    BAR --> CLP
    BAR --> TST
    DC -.-> TST
    CUR -.-> TST
    BS -.-> TST
```
Sources: [.github/workflows/ci.yml:1-238](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/ci.yml#L1-L238), [.github/workflows/package.yml:1-187](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/package.yml#L1-L187), [AGENTS.md:118-126](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md#L118-L126)

---

## CI Workflow

The primary quality gate is defined in `ci.yml`. It handles code formatting via `cargo fmt --check`, lints via `cargo clippy --all-targets --all-features`, documentation checks, and multi-platform testing (`ubuntu-latest`, `macos-latest`, `windows-latest`) for both default and HDF5-enabled feature sets.

For detailed information on job configurations, system library workarounds for Ubuntu and conda-forge HDF5 pins on macOS/Windows, see **[CI Workflow](5.1-CI-Workflow)**.

Sources: [.github/workflows/ci.yml:19-238](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/ci.yml#L19-L238), [AGENTS.md:124](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md#L124)

---

## Packaging, Semver Gate, and Dev Environments

The packaging and distribution pipeline ensures that artifacts published to registries conform to strict rules:
*   **Packaging**: The `package.yml` workflow asserts that the required fixtures and files are in the crate archive (in 0.4.5 this includes the Synfire corpus and `overflowing_extents.nir.hex`), that `.deepsource.toml` is not, and it tests the packaged crate with default, `serde`, and static-HDF5 features [.github/workflows/package.yml:42-125](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/package.yml#L42-L125).
*   **Semver Enforcement**: Uses `cargo-semver-checks` 0.50.0 against crates.io **0.4.4** with `--release-type patch`, in three configurations (default, `serde`, and `serde,hdf5`; the last is new in 0.4.5) [.github/workflows/package.yml:127-187](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/package.yml#L127-L187). The baseline has not been bumped to the published 0.4.5.
*   **Environments**: Development environments are standardized via `.cursor/environment.json`, `.devcontainer/devcontainer.json`, and `scripts/agent-bootstrap.sh` [AGENTS.md:118-122](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md#L118-L122).

For details on packaging assertions, semver policies, developer containers, and bootstrapper scripts, see **[Packaging, Semver Gate, and Dev Environments](5.2-Packaging-Semver-Gate-and-Dev-Environments)**.

Sources: [.github/workflows/package.yml:1-187](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/package.yml#L1-L187), [AGENTS.md](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md)

---

## Coverage, Static Analysis, and Quality Bar

Code quality and test adequacy are continuously monitored through dedicated integration workflows and static analysis rules:
*   **Coverage**: The `coverage.yml` workflow and integration configurations track code coverage metrics [AGENTS.md:124](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md#L124).
*   **Static Analysis**: DeepSource configuration and `cubic.yaml` review rules enforce style, bug prevention, and repository standards [AGENTS.md:123](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md#L123).
*   **Local Gate**: Developers and agents use `scripts/quality-bar.sh` alongside `CLAUDE.md` / `AGENTS.md` guidelines to run the local verification suite before submitting pull requests [AGENTS.md](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md).

For detailed configuration of coverage tracking, review rules, and local quality gates, see **[Coverage, Static Analysis, and Quality Bar](5.3-Coverage-Static-Analysis-and-Quality-Bar)**.

Sources: [.github/workflows/ci.yml:1-238](https://github.com/Limen-Neural/nir-rs/blob/main/.github/workflows/ci.yml#L1-L238), [AGENTS.md](https://github.com/Limen-Neural/nir-rs/blob/main/AGENTS.md)

---
*Wiki Keeper (Grok Bot), 2026-10-15, from `main` @ `f2d6177`.*
