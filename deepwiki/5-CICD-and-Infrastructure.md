<!-- DeepWiki source=Limen-Neural/nir-rs branch=main locale=en commit=b4dc7835 generated_at=2026-09-19T01:06:25.190115 -->

# CI/CD and Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](.github/workflows/ci.yml)
- [.gitignore](.gitignore)
- [AGENTS.md](AGENTS.md)

</details>



This section provides a high-level overview of the automation, containerization, quality enforcement, and packaging infrastructure used by the `nir-rs` project. The system is designed to ensure strict cross-platform compatibility, enforce semantic versioning across releases, maintain high test coverage, and provide reproducible development environments for contributors. The project enforces a strict Rust toolchain pin (`1.98.1`) across all environments [AGENTS.md:54](), [.github/workflows/ci.yml:33]().

Sources: [AGENTS.md:1-156](), [.github/workflows/ci.yml:1-197]()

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

    subgraph "Environments"
        DC[".devcontainer/devcontainer.json"]
        CUR[".cursor/environment.json"]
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
Sources: [.github/workflows/ci.yml:1-197](), [.github/workflows/package.yml:1-129](), [AGENTS.md:118-126]()

---

## CI Workflow

The primary quality gate is defined in `ci.yml`. It handles code formatting via `cargo fmt --check`, lints via `cargo clippy --all-targets --all-features`, documentation checks, and multi-platform testing (`ubuntu-latest`, `macos-latest`, `windows-latest`) for both default and HDF5-enabled feature sets.

For detailed information on job configurations, system library workarounds for Ubuntu and conda-forge HDF5 pins on macOS/Windows, see **[CI Workflow](#5.1)**.

Sources: [.github/workflows/ci.yml:20-197](), [AGENTS.md:124]()

---

## Packaging, Semver Gate, and Docker

The packaging and distribution pipeline ensures that artifacts published to registries conform to strict rules:
*   **Packaging**: The `package.yml` workflow asserts that necessary fixtures and configuration files are present in the crate archive, executing a packaged-crate smoke test [AGENTS.md:60-64]().
*   **Semver Enforcement**: Uses `cargo-semver-checks` against crates.io baselines to catch unintended public API breakage [AGENTS.md:65]().
*   **Environments**: Development environments are standardized via `.cursor/environment.json`, `.devcontainer/devcontainer.json`, and `scripts/agent-bootstrap.sh` [AGENTS.md:118-122]().

For details on packaging assertions, semver policies, developer containers, and bootstrapper scripts, see **[Packaging, Semver Gate, and Docker](#5.2)**.

Sources: [.github/workflows/package.yml:1-129](), [AGENTS.md:58-126]()

---

## Coverage, Static Analysis, and Quality Bar

Code quality and test adequacy are continuously monitored through dedicated integration workflows and static analysis rules:
*   **Coverage**: The `coverage.yml` workflow and integration configurations track code coverage metrics [AGENTS.md:124]().
*   **Static Analysis**: DeepSource configuration and `cubic.yaml` review rules enforce style, bug prevention, and repository standards [AGENTS.md:123]().
*   **Local Gate**: Developers and agents use `scripts/quality-bar.sh` alongside `CLAUDE.md` / `AGENTS.md` guidelines to run the local verification suite before submitting pull requests [AGENTS.md:3-132]().

For detailed configuration of coverage tracking, review rules, and local quality gates, see **[Coverage, Static Analysis, and Quality Bar](#5.3)**.

Sources: [.github/workflows/ci.yml:1-197](), [AGENTS.md:3-132]()
