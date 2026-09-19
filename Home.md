# nir-rs

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/nir-rs?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

**Pure-Rust implementation of the Neuromorphic Intermediate Representation (NIR) — the standard interchange format for spiking neural networks.**

**Version:** 0.4.3 | **Edition:** 2024 | **rust-version:** 1.98.1 | **License:** MIT OR Apache-2.0

NIR is to SNNs what ONNX is to conventional nets: a framework-agnostic graph format. This crate provides a typed in-memory graph, wire-accurate node types, and opt-in HDF5 `.nir` read/write interoperable with the [Python reference](https://github.com/neuromorphs/NIR). The graph model is always available; HDF5 I/O is an opt-in feature because it links native libhdf5.

**Releases:** [v0.4.3](https://github.com/Limen-Neural/nir-rs/releases/tag/v0.4.3) (2026-09-10) is the current crates.io release — `nir-rs = "0.4.3"`. The 0.4.x line is: first crates.io publication (0.4.1), consumer-facing README (0.4.2), 1.98.1 toolchain packaging (0.4.3).

## Features

| Area | Capability |
|------|------------|
| Graph model | `NirGraph` — insertion-ordered nodes, directed edges, optional nesting (no nesting-depth stack growth) |
| Nodes | Closed `NirNode` enum, wire-exact type strings (`CubaLIF`, `Conv2d`, …) |
| File I/O (`hdf5` feature) | `io::read` / `write` with decoded-allocation budgets, atomic writes, opt-in version policy + read budgets |
| serde (`serde` feature) | Debug/export `Serialize` / `Deserialize` for graph types |
| Validation | `validate_structure` (heap-allocated, `MAX_NESTING_DEPTH = 1024`); opt-in `validate_parameters` (conv/pool invariants) |
| Testing | Vendored Python-produced fixtures, Hugging Face SNN→NIR corpus, proptest + cargo-fuzz |
| CI | Multi-OS matrix (Linux/macOS/Windows), `cargo package` artifact checks, public-API semver gate |

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, graph build, HDF5 feature |
| [Overview](Overview) | Wiki map |
| [Project Structure](Project-Structure) | Layout |
| [Architecture](Architecture) | Ownership and non-goals |
| [NirGraph](NirGraph) | In-memory graph API |
| [Nodes](Nodes) | Closed `NirNode` enum / wire types |
| [Tensor and Metadata](Tensor-and-Metadata) | Dense tensors, dtype |
| [File I/O](File-IO) | `io::read` / `write`, HDF5 layout, budgets, version policy |
| [Wire Format](Wire-Format) | Keys, version, type strings |
| [Errors](Errors) | `NirError` / `ParameterError` |
| [Testing and Fixtures](Testing-and-Fixtures) | Compatibility suite, fixtures |
| [CI and Quality](CI-and-Quality) | Actions, review bar |
| [Ecosystem](Ecosystem) | Upstream and consumers |
| [Glossary](Glossary) | Terms |

## Quick Commands

```bash
cargo test                 # graph only — no libhdf5
cargo test --all-features  # + HDF5 I/O, fixtures, round-trips
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
```

## Citation

If you use NIR in your work, please cite the NIR paper (Nature Communications 2024, DOI `10.1038/s41467-024-52259-9`) — preferred citation in [`CITATION.cff`](https://github.com/Limen-Neural/nir-rs/blob/main/CITATION.cff).

## License

Dual-licensed under MIT or Apache-2.0. Vendored test fixtures under `tests/fixtures/` are **BSD-3** from neuromorphs/NIR.

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main, 0.4.3) · Devin (Cognition)*

*Devin DeepWiki: [nir-rs](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/nir-rs?branch=main) @ `b4dc783`*
