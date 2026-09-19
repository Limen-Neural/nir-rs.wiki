<!-- DeepWiki source=Limen-Neural/nir-rs branch=main locale=en commit=b4dc7835 generated_at=2026-09-19T01:06:25.190115 -->

# Testing and Quality Assurance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [TESTING.md](TESTING.md)
- [tests/common/mod.rs](tests/common/mod.rs)
- [tests/hdf5_read_limits.rs](tests/hdf5_read_limits.rs)
- [tests/prop_hdf5.rs](tests/prop_hdf5.rs)

</details>



The `nir-rs` project employs a multi-layered testing strategy designed to ensure wire-format fidelity with the Python reference implementation, internal graph consistency, and resilience against malformed or hostile HDF5 inputs. The test suite spans from unit-level property verification to integration tests against real-world neuromorphic model fixtures.

### Testing Strategy Overview

The quality assurance process is divided into four primary pillars, each targeting a specific risk profile in the neuromorphic intermediate representation lifecycle:

1.  **In-Memory Invariants**: Ensuring that the `NirGraph` and `Tensor` structures maintain logical consistency (e.g., shape matching data length) regardless of I/O [TESTING.md:25]().
2.  **Wire Fidelity**: Verifying that the Rust implementation can read models produced by Python-based tools (Norse, Rockpool, Sinabs) and that `write` $\rightarrow$ `read` cycles are lossless [TESTING.md:27, 87]().
3.  **Security and Robustness**: Validating that the HDF5 parser handles corrupted files, resource exhaustion (decompression bombs), and directory traversal attempts gracefully [TESTING.md:36, 93]().
4.  **Continuous Integration**: Enforcing these checks across Linux, macOS, and Windows environments using a pinned toolchain [TESTING.md:6-15]().

#### Test Execution Flow
The following diagram illustrates how different test layers interact with the codebase entities, bridging natural language concepts to concrete code paths.

**Quality Assurance Layer Mapping**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Property Testing"]
        B["Fixture Interop"]
        C["Fuzzing"]
        D["CI Gates"]
    end

    subgraph "Code Entity Space"
        A --> E["tests/prop_invariants.rs"]
        A --> F["tests/prop_hdf5.rs"]
        B --> G["tests/fixtures/MANIFEST.toml"]
        B --> H["tests/hdf5_fixtures.rs"]
        C --> I["fuzz/fuzz_targets/graph_structure.rs"]
        C --> J["fuzz/fuzz_targets/tensor_new.rs"]
        D --> K[".github/workflows/ci.yml"]
    end

    E -- "Validates" --> L["NirGraph::validate_structure"]
    F -- "Exercises" --> M["nir_rs::io::read"]
    H -- "Verifies" --> N["NirNode Variants"]
    I -- "Stresses" --> L
```
Sources: [TESTING.md:21-34](), [tests/prop_hdf5.rs:40-63]()

---

### 4.1 Property-Based and Unit Tests

Property testing via `proptest` explores the state space of tensors and graphs more exhaustively than manual unit tests [TESTING.md:17-19](). These tests focus on internal invariants, such as ensuring that `Tensor` data matches its shape and that serialization round-trips preserve all metadata [TESTING.md:25-27]().

*   **`tests/prop_invariants.rs`**: Validates `NirGraph` insertion logic, edge management, and link-name preflight checks [TESTING.md:25]().
*   **`tests/prop_hdf5.rs`**: Performs random graph generation followed by a write and read cycle to ensure the HDF5 layer is idempotent, alongside testing nested graph count budgets (`tests/prop_hdf5.rs:135-191`) and illegal node name preflight checks (`tests/prop_hdf5.rs:99-132`).

For details, see [Property-Based and Unit Tests](#4.1).

Sources: [TESTING.md:21-34](), [tests/prop_hdf5.rs:40-191]()

---

### 4.2 Fixture-Based Interoperability Tests

Interoperability is verified using a corpus of real-world `.nir` files vendored from the upstream Python ecosystem [TESTING.md:87-90](). These fixtures cover various neuromorphic architectures, including LIF neurons from Norse and Rockpool, and CNNs from Sinabs [TESTING.md:87-92]().

*   **`tests/fixtures/`**: Contains the `.nir` binary files and a `MANIFEST.toml` with SHA-256 checksums to ensure fixture integrity [TESTING.md:87-90]().
*   **`tests/hdf5_fixtures.rs`**: The primary integration harness that iterates through the corpus, verifying that `nir-rs` can decode every node variant and edge link correctly [TESTING.md:90-95]().

For details, see [Fixture-Based Interoperability Tests](#4.2).

Sources: [TESTING.md:87-95]()

---

### 4.3 Error-Path and Security Tests

Because `nir-rs` may process models from untrusted sources, the I/O layer is hardened against malicious inputs [TESTING.md:93-95](). These tests ensure the library returns a `NirError` instead of panicking when encountering malformed HDF5 structures.

*   **Resource Limits**: `ReadOptions` enforcement is tested in `tests/hdf5_read_limits.rs` to prevent memory exhaustion from oversized datasets (`ReadCountLimitExceeded`) [TESTING.md:36-47](), [tests/hdf5_read_limits.rs:28-54]().
*   **Path Security & Error Suites**: Tests in `tests/common/mod.rs` provide shared scaffolding (`assert_err`, `write_then`) for reading malformed files, rejecting bad graphs on write, and refusing files that reach outside the container [tests/common/mod.rs:1-87]().

For details, see [Error-Path and Security Tests](#4.3).

Sources: [TESTING.md:36-47](), [tests/hdf5_read_limits.rs:1-209](), [tests/common/mod.rs:1-87]()

---

### 4.4 Fuzz Harnesses

For deep robustness testing, `cargo-fuzz` targets under `fuzz/fuzz_targets/` are provided to identify edge cases in the graph model and tensor allocation logic that property tests might miss [TESTING.md:48-59]().

*   **`tensor_new`**: Targets shape and length overflows during `Tensor::new` [TESTING.md:54-56]().
*   **`graph_structure`**: Stress tests graph insertion, edges, and `validate_structure` panic freedom [TESTING.md:54-57]().
*   **`link_names`**: Validates the `check_link_name` and `check_hdf5_string` sanitizers [TESTING.md:54-58]().

For details, see [Fuzz Harnesses](#4.4).

Sources: [TESTING.md:48-86]()

---

### Continuous Integration (CI) Gates

All tests are gated by GitHub Actions to ensure cross-platform compatibility and maintain quality bars [TESTING.md:6-15]().

| Job | Responsibility | Environment |
| :--- | :--- | :--- |
| `fmt` | Enforces `cargo fmt --check` | Ubuntu [TESTING.md:9]() |
| `clippy` | Enforces linting with all features enabled | Ubuntu + `libhdf5-dev` [TESTING.md:10]() |
| `test-default` | Core graph logic (no native deps) | Linux, macOS, Windows [TESTING.md:11]() |
| `test-hdf5` | Full I/O suite with system HDF5 | Linux, macOS, Windows [TESTING.md:13]() |
| `doc` | Builds documentation without dependencies | Ubuntu [TESTING.md:14]() |

**CI Infrastructure Overview**
```mermaid
graph LR
    subgraph "GitHub Actions"
        direction TB
        FMT["cargo_fmt"]
        CLP["cargo_clippy"]
        TD["cargo_test"]
        TH["cargo_test_hdf5"]
        DOC["cargo_doc"]
    end

    subgraph "System Dependencies"
        H1["libhdf5_dev"]
    end

    CLP --> H1
    TH --> H1
```
Sources: [TESTING.md:6-15]()
