# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

```text
nir-rs/
├── src/
│   ├── lib.rs            # re-exports (error, graph, io, nodes, types)
│   ├── error.rs          # NirError, ParameterError, ReadLimitResource
│   ├── graph.rs          # NirGraph (insertion order, nesting, validation)
│   ├── nodes.rs          # closed NirNode enum + per-node structs
│   ├── types.rs          # DType, Tensor, MetadataMap/MetadataValue
│   ├── validation.rs     # structural + conv/pool parameter checks
│   └── io/
│       ├── mod.rs        # read/write API, ReadOptions, WriteOptions
│       ├── wire.rs       # keys, WIRE_TYPES (always built)
│       ├── version.rs    # VersionPolicy
│       ├── hdf5_read.rs  # feature hdf5
│       └── hdf5_write.rs # feature hdf5 (atomic)
├── examples/
│   └── load_inspect_lif.rs   # LIF load → inspect → save (hdf5 feature)
├── tests/
│   ├── fixtures/             # real .nir from Python NIR (BSD-3), MANIFEST.toml
│   ├── fixtures/huggingface/ # checksummed SNN→NIR conversions, README
│   ├── common/mod.rs
│   ├── hdf5_fixtures.rs / hdf5_huggingface.rs / hf_fixture_checksums.rs
│   ├── hdf5_roundtrip.rs / prop_hdf5.rs / prop_invariants.rs
│   ├── hdf5_untrusted.rs / hdf5_read_errors.rs / hdf5_read_limits.rs / hdf5_version_policy.rs
│   ├── hdf5_write_errors.rs / serde_debug.rs / validation.rs
│   └── …
├── fuzz/fuzz_targets/       # graph_structure, link_names, tensor_new
├── .github/workflows/
│   ├── ci.yml               # fmt, clippy, docs, multi-OS default + hdf5 tests
│   ├── package.yml          # cargo package checks + public-API semver gate
│   └── docker.yml           # PR verify; dual push GHCR + Docker Hub on main/tag
├── .deepsource.toml         # rust + secrets analyzers
├── CITATION.cff             # NIR paper preferred citation
├── COMPATIBILITY.md         # release ↔ upstream NIR matrix, fidelity, features
├── CHANGELOG.md
├── AGENTS.md / REVIEW.md / TESTING.md
└── Cargo.toml
```

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Graph model, validation, errors — no system deps |
| `hdf5` | off | Links maintained `hdf5-metno` (not abandoned `aldanor/hdf5`) |
| `serde` | off | `Serialize` / `Deserialize` for graph types (debug/export DX only) |

docs.rs builds with default features (no libhdf5 on their image).

## Core deps

| Dep | Role |
|-----|------|
| `indexmap` | Insertion-ordered nodes |
| `thiserror` | `NirError` / `ParameterError` |
| `hdf5-metno` (opt) | HDF5 bindings |

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
