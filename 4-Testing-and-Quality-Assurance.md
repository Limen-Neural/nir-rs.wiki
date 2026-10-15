<!-- Wiki Keeper (Grok Bot): refreshed against nir-rs main f2d6177 (0.4.5) on 2026-10-15 -->

# Testing and Quality Assurance

<details>
<summary>Relevant source files</summary>

Source files for this page:

- [TESTING.md](https://github.com/Limen-Neural/nir-rs/blob/main/TESTING.md)
- [tests/common/mod.rs](https://github.com/Limen-Neural/nir-rs/blob/main/tests/common/mod.rs)
- [tests/common/synfire_manifest.rs](https://github.com/Limen-Neural/nir-rs/blob/main/tests/common/synfire_manifest.rs)
- [fuzz/Cargo.toml](https://github.com/Limen-Neural/nir-rs/blob/main/fuzz/Cargo.toml)
- [scripts/quality-bar.sh](https://github.com/Limen-Neural/nir-rs/blob/main/scripts/quality-bar.sh)

</details>

Testing rests on four pillars: in-memory invariants, wire fidelity against real Python-written files, hostile-input robustness, and CI on three operating systems. No Python runs anywhere. Compatibility is proven by reading vendored `.nir` bytes [TESTING.md:87-99](https://github.com/Limen-Neural/nir-rs/blob/main/TESTING.md#L87-L99).

## Test inventory at `f2d6177`

| File | Feature gate | `#[test]` fns | Focus |
|------|--------------|:---:|-------|
| `tests/prop_invariants.rs` | default (+ `serde` cases) | 12 + proptests | Tensor shape/data, graph insert/validate, link-name preflight |
| `tests/validation.rs` | default | 9 | `validate_parameters` / `ParameterError` |
| `tests/hf_fixture_checksums.rs` | default | 1 | Hugging Face fixture SHA-256s vs manifest |
| `tests/hf_fixture_attribution.rs` | default | 1 | Hugging Face license notice |
| `tests/synfire_fixture_checksums.rs` *(new)* | default | 5 | Synfire SHA-256s, pinned model list, provenance fields, no orphan `.nir` |
| `tests/synfire_fixture_attribution.rs` *(new)* | default | 2 | BSD-3-Clause notice and creator credits |
| `tests/serde_debug.rs` | `serde` | 5 | Debug JSON round-trips |
| `tests/prop_hdf5.rs` | `hdf5` | 4 + proptests | Write → read fidelity, illegal-name preflight, nested count budgets |
| `tests/hdf5_fixtures.rs` | `hdf5` | 14 | Paper corpus (neuromorphs/NIR @ `7883c3c`) |
| `tests/hdf5_huggingface.rs` | `hdf5` | 6 | Hugging Face corpus |
| `tests/hdf5_synfire.rs` *(new)* | `hdf5` | 8 | Synfire corpus structure and read → write → read |
| `tests/hdf5_roundtrip.rs` | `hdf5` | 17 | Every node family round-trip |
| `tests/hdf5_read_errors.rs` | `hdf5` | 14 | Malformed-but-benign files |
| `tests/hdf5_write_errors.rs` | `hdf5` | 20 | Writer rejections, all before `File::create` so an existing file survives |
| `tests/hdf5_read_limits.rs` | `hdf5` | 8 | Exact count budgets, nested accumulation, aliases |
| `tests/hdf5_version_policy.rs` | `hdf5` | 10 | `VersionPolicy` behaviors |
| `tests/hdf5_untrusted.rs` | `hdf5` | 20 (7 new) | External links/storage, VDS, soft links, byte budgets, **0.4.5 extent and allocation overflow** |
| `tests/hdf5_filter_policy.rs` *(new)* | `hdf5` | 7 | **0.4.5 dataset filter allowlist** |
| `src/io/hdf5_read.rs` (unit) | `hdf5` | 8 + proptest | Budget ledger arithmetic, checked shape product, per-buffer allocation limit |
| `fuzz/src/lib.rs` (unit) *(new)* | fuzz crate | 1 | UTF-8 truncation regression |

The `#[test]` counts were measured with `grep -c '#[test]'` and do not include `proptest!` cases.

`tests/common/mod.rs` is no longer gated on `hdf5` as a whole. It now exposes `pub mod synfire_manifest`, a hand-written, feature-independent parser for `tests/fixtures/synfire/MANIFEST.toml` (AGENTS.md forbids adding a TOML dependency), plus `decode_hex_fixture` for hex-encoded HDF5 regression fixtures [tests/common/synfire_manifest.rs:1-20](https://github.com/Limen-Neural/nir-rs/blob/main/tests/common/synfire_manifest.rs#L1-L20).

```mermaid
graph TD
    subgraph "default features (no libhdf5)"
        P1["prop_invariants.rs"]
        V["validation.rs"]
        CK["hf_ / synfire_fixture_checksums.rs"]
        AT["hf_ / synfire_fixture_attribution.rs"]
    end
    subgraph "feature hdf5"
        FX["hdf5_fixtures.rs (paper)"]
        HF["hdf5_huggingface.rs"]
        SY["hdf5_synfire.rs"]
        RT["hdf5_roundtrip.rs + prop_hdf5.rs"]
        SEC["hdf5_untrusted.rs + hdf5_filter_policy.rs"]
        LIM["hdf5_read_limits.rs + hdf5_version_policy.rs"]
    end
    subgraph "local only (nightly)"
        FZ["fuzz: tensor_new, graph_structure, link_names"]
    end
    CK -->|"SHA-256 vs MANIFEST"| FIX["tests/fixtures/**"]
    FX --> FIX
    HF --> FIX
    SY --> FIX
    SEC -->|"hostile files built at runtime + overflowing_extents.nir.hex"| R["nir_rs::io::read / read_with"]
    FX --> R
```

## Sub-pages

| Page | Covers |
|------|--------|
| [4.1 Property-Based and Unit Tests](4.1-Property-Based-and-Unit-Tests) | `proptest` suites and in-module unit tests |
| [4.2 Fixture-Based Interoperability Tests](4.2-Fixture-Based-Interoperability-Tests) | The three corpora and how they are kept separate |
| [4.2.1 Hugging Face Fixtures and Attribution](4.2.1-Hugging-Face-Fixtures-and-Attribution) | NeuroCUDA conversions |
| [4.2.2 Synfire Registry Fixtures](4.2.2-Synfire-Registry-Fixtures) *(new)* | Five pinned registry models, manifest, checksums |
| [4.3 Error-Path and Security Tests](4.3-Error-Path-and-Security-Tests) | Read and write error tests, hostile HDF5, filter policy |
| [4.4 Fuzz Harnesses](4.4-Fuzz-Harnesses) | `cargo-fuzz` targets and the shared `nir_rs_fuzz` helper |

## Running the suite

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test                    # default, no libhdf5
cargo test --features serde
cargo test --all-features     # needs libhdf5
cargo doc --no-deps --all-features
```

`scripts/quality-bar.sh` runs fmt, clippy, `cargo test`, `cargo test --all-features`, and `cargo doc` [scripts/quality-bar.sh:1-12](https://github.com/Limen-Neural/nir-rs/blob/main/scripts/quality-bar.sh#L1-L12). Re-run property tests with more cases using `PROPTEST_CASES=1024 cargo test --test prop_invariants` [TESTING.md:29-34](https://github.com/Limen-Neural/nir-rs/blob/main/TESTING.md#L29-L34). Fuzzing is **not** part of CI [TESTING.md:84-85](https://github.com/Limen-Neural/nir-rs/blob/main/TESTING.md#L84-L85).

> [!NOTE]
> `TESTING.md` has no table entry for `tests/hdf5_filter_policy.rs` or the `fuzz/src/lib.rs` regression unit test. It also says hostile layouts are "generated at runtime in `tests/hdf5_untrusted.rs`" [TESTING.md:97-99](https://github.com/Limen-Neural/nir-rs/blob/main/TESTING.md#L97-L99), but the 0.4.5 overflow case loads the committed `tests/fixtures/overflowing_extents.nir.hex`, and the filter cases live in a separate file.

---
*Wiki Keeper (Grok Bot), 2026-10-15, from `main` @ `f2d6177`.*
