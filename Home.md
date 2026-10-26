# nir-rs

![Banner](images/banner.jpg)

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/nir-rs?branch=main)

**Pure-Rust implementation of the Neuromorphic Intermediate Representation (NIR). It gives you a typed graph model plus opt-in HDF5 `.nir` read/write that interoperates with the Python reference package. Compatibility claims are fixture-backed.**

| | |
|--|--|
| **Version** | **0.4.5** (`Cargo.toml`; on crates.io since 2026-10-08 3:02 AM CT, `max_version` = 0.4.5) |
| **Tip (main)** | [`f2d6177`](https://github.com/Limen-Neural/nir-rs/commit/f2d6177) (2026-10-08, merge of PR #67) |
| **Latest git tag / release** | [v0.4.5](https://github.com/Limen-Neural/nir-rs/releases/tag/v0.4.5) @ `f2d6177`, release "v0.4.5 — Fixture compatibility & read hardening" (2026-10-08) |
| **MSRV / Edition** | **Rust 1.99.0** (`rust-version`, `rust-toolchain.toml`, CI) / 2024 |
| **Features** | `default = []`, `hdf5` (links native libhdf5 via `hdf5-metno` 0.14.1 / `hdf5-metno-sys` 0.12.3), `serde` (debug/export only) |
| **License** | MIT OR Apache-2.0 |
| **crates.io** | https://crates.io/crates/nir-rs |
| **docs.rs** | https://docs.rs/nir-rs |
| **Repo** | https://github.com/Limen-Neural/nir-rs |

> [!NOTE]
> **Updated 2026-10-26 to main @ `80d47c2`.** The toolchain pin moved from Rust 1.98.1 to **1.99.0** in lockstep across `rust-toolchain.toml`, `package.rust-version`, the CI, package, and coverage workflows, and the `rust:1.99.0-bookworm` Cursor image ([#68](https://github.com/Limen-Neural/nir-rs/pull/68), LIM-1512). It is listed under Unreleased in `CHANGELOG.md`; 0.4.5 on crates.io still declares 1.98.1. No library code changed. See [1.2](1.2-Project-Conventions-and-Versioning#toolchain-and-edition).

> [!IMPORTANT]
> **Wiki refreshed to main @ `f2d6177` (0.4.5).** The previous wiki was a DeepWiki mirror of `b4dc783` (0.4.4, 2026-09-18). Pages are now written from the code. DeepWiki and Notion are only cross-checks, and the code always wins.
> - **0.4.5 shipped** on 2026-10-08 (tag `v0.4.5`, crates.io, GitHub release). README install examples now say `0.4.5`.
> - **HDF5 read hardening.** Dataset filters other than gzip/deflate, shuffle, and Fletcher32 are rejected before decoding. A raw preflight caps filter count and parameter count so hdf5-metno cannot panic (PR #65). Dataset extent products and decoded allocation sizes are now checked before any read, in bounded *and* unbounded reads (PR #59). See [3.6](3.6-Untrusted-Files-and-HDF5-Read-Hardening).
> - **Untrusted-file guidance.** The README and COMPATIBILITY.md now say to use `io::read_with` with budgets and libhdf5 1.14.4 or a patched equivalent. The default `io::read` API did not change. See [3.6](3.6-Untrusted-Files-and-HDF5-Read-Hardening).
> - **Synfire registry corpus.** There are five pinned, checksummed `.nir` fixtures under `tests/fixtures/synfire/`, plus three new test files. CI never contacts the registry (PR #61). See [4.2.2](4.2.2-Synfire-Registry-Fixtures).
> - **Fuzz fix.** `link_names` now truncates at a UTF-8 character boundary through a shared `nir_rs_fuzz::check_link_name_input` helper, and that helper has its own regression unit test (PR #60).
> - **CI / env.** The semver gate now compares against crates.io **0.4.4** under patch rules, with a third `serde,hdf5` configuration. The packaged-crate check now requires the Synfire and overflow fixtures. The Cursor cloud image stopped hiding the image Rust toolchain, and its install step now runs `cargo fetch --locked && cargo test --all-features --no-run --locked` (PRs #64, #66). The Docker *release* image was retired in PR #58 (`b4dc783`), so page 5.2 is now about dev environments.

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | What the crate is, scope, features, module map |
| [2. Core Graph Model](2-Core-Graph-Model) | `NirGraph`, `NirNode`, `Tensor` / dtypes, validation, `NirError` |
| [3. HDF5 I/O Layer](3-HDF5-IO-Layer) | `io::read` / `write`, wire layout, read and write pipelines, version policy, budgets, read hardening |
| [4. Testing and Quality Assurance](4-Testing-and-Quality-Assurance) | Property tests, three fixture corpora (paper, Hugging Face, Synfire), hostile-file tests, fuzzing |
| [5. CI/CD and Infrastructure](5-CICD-and-Infrastructure) | `ci.yml`, package + semver gate, coverage and static analysis, dev environments |
| [6. Compatibility Reference](6-Compatibility-Reference) | Release matrix, fixture coverage, fidelity semantics, MSRV |
| [7. Glossary](7-Glossary) | Terms and code pointers |

<details>
<summary><b>Full index</b> (29 pages)</summary>

- [1. Overview](1-Overview)
- [1.1. Getting Started](1.1-Getting-Started)
- [1.2. Project Conventions and Versioning](1.2-Project-Conventions-and-Versioning)
- [2. Core Graph Model](2-Core-Graph-Model)
- [2.1. NirGraph: Graph Container and Validation](2.1-NirGraph-Graph-Container-and-Validation)
- [2.2. NirNode: Neuromorphic Primitives](2.2-NirNode-Neuromorphic-Primitives)
- [2.3. Tensor and Type System](2.3-Tensor-and-Type-System)
- [2.4. Structural and Parameter Validation](2.4-Structural-and-Parameter-Validation)
- [2.5. Error Handling](2.5-Error-Handling)
- [3. HDF5 I/O Layer](3-HDF5-IO-Layer)
- [3.1. Public I/O API: read and write](3.1-Public-IO-API-read-and-write)
- [3.2. Wire Format and HDF5 Layout](3.2-Wire-Format-and-HDF5-Layout)
- [3.3. Read Pipeline: Decoding and Field Synthesis](3.3-Read-Pipeline-Decoding-and-Field-Synthesis)
- [3.4. Write Pipeline: Staging, Compression, and Atomic Rename](3.4-Write-Pipeline-Staging-Compression-and-Atomic-Rename)
- [3.5. Version Policy and Resource Budgets](3.5-Version-Policy-and-Resource-Budgets)
- [3.6. Untrusted Files and HDF5 Read Hardening](3.6-Untrusted-Files-and-HDF5-Read-Hardening) *(new)*
- [4. Testing and Quality Assurance](4-Testing-and-Quality-Assurance)
- [4.1. Property-Based and Unit Tests](4.1-Property-Based-and-Unit-Tests)
- [4.2. Fixture-Based Interoperability Tests](4.2-Fixture-Based-Interoperability-Tests)
- [4.2.1. Hugging Face Fixtures and Attribution](4.2.1-Hugging-Face-Fixtures-and-Attribution)
- [4.2.2. Synfire Registry Fixtures](4.2.2-Synfire-Registry-Fixtures) *(new)*
- [4.3. Error-Path and Security Tests](4.3-Error-Path-and-Security-Tests)
- [4.4. Fuzz Harnesses](4.4-Fuzz-Harnesses)
- [5. CI/CD and Infrastructure](5-CICD-and-Infrastructure)
- [5.1. CI Workflow](5.1-CI-Workflow)
- [5.2. Packaging, Semver Gate, and Dev Environments](5.2-Packaging-Semver-Gate-and-Dev-Environments) *(renamed from "…and Docker")*
- [5.3. Coverage, Static Analysis, and Quality Bar](5.3-Coverage-Static-Analysis-and-Quality-Bar)
- [6. Compatibility Reference](6-Compatibility-Reference)
- [7. Glossary](7-Glossary)

</details>

---
*Wiki Keeper (Grok Bot), 2026-10-15, from `main` @ `f2d6177` (0.4.5).*
