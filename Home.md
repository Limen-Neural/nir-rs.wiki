# nir-rs

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Pure-Rust implementation of the Neuromorphic Intermediate Representation (NIR).**

**Version:** 0.3.0 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

NIR is to SNNs what ONNX is to conventional nets: a framework-agnostic graph format. This crate provides a typed in-memory graph, wire-accurate node types, and opt-in HDF5 `.nir` read/write interoperable with the [Python reference](https://github.com/neuromorphs/NIR).

## Status

| Milestone | Focus | Status |
|-----------|--------|--------|
| v0.1 | License, skeleton, CI | Done |
| v0.2 | Typed graph, nodes, errors | Done |
| **v0.3** | HDF5 I/O via `hdf5-metno`, fixtures | **Current** |
| v0.4 | Serde/debug DX, examples | Planned |
| v0.5 | Consumers (silicon-bridge, axon-encoder, …) | Planned |

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, graph build, HDF5 feature |
| [Project Structure](Project-Structure) | Modules and features |
| [Architecture](Architecture) | Ownership and non-goals |
| [NirGraph](NirGraph) | In-memory graph API |
| [Nodes](Nodes) | Closed `NirNode` enum / wire types |
| [Tensor and Metadata](Tensor-and-Metadata) | Dense tensors, dtype |
| [File I/O](File-IO) | `io::read` / `write`, HDF5 layout |
| [Wire Format](Wire-Format) | Keys, version, type strings |
| [Errors](Errors) | `NirError` |
| [Testing and Fixtures](Testing-and-Fixtures) | Python-vendored `.nir` files |
| [CI and Quality](CI-and-Quality) | Actions, review bar |
| [Ecosystem](Ecosystem) | Upstream and Limen stack |
| [Glossary](Glossary) | Terms |

## Quick Commands

```bash
cargo test                 # graph only — no libhdf5
cargo test --all-features  # + HDF5 I/O
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
```

## License

Dual-licensed under MIT or Apache-2.0. Vendored test fixtures under `tests/fixtures/` are **BSD-3** from neuromorphs/NIR.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `df72fc9` (main, v0.3 / PR #20)*
