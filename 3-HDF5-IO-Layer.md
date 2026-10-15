<!-- Wiki Keeper (Grok Bot): refreshed against nir-rs main f2d6177 (0.4.5) on 2026-10-15 -->

# HDF5 I/O Layer

<details>
<summary>Relevant source files</summary>

Source files for this page:

- [src/io/mod.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs)
- [src/io/hdf5_read.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs)
- [src/io/hdf5_write.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_write.rs)
- [src/io/version.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/version.rs)
- [src/io/wire.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/wire.rs)

</details>

`nir_rs::io` reads and writes `.nir` files. A `.nir` file is the upstream NIR interchange format: an HDF5 container whose layout is fixed by neuromorphs/NIR. Files written here load in Python `nir.read`, and Python `nir.write` output loads here [src/io/mod.rs:3-8](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L3-L8).

## Module layout

| File | Role |
|------|------|
| `src/io/mod.rs` | Public API (`read`, `read_with`, `read_version`, `read_version_with`, `write`, `write_with`), `ReadOptions`, `WriteOptions`, `DEFAULT_NIR_VERSION` = `"1.0.8"`. A private `backend` module picks the real implementation or the feature-off stubs [src/io/mod.rs:55-115](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L55-L115) |
| `src/io/hdf5_read.rs` | Reader: security checks, budgets, decoding, field synthesis. Compiled only with `hdf5` |
| `src/io/hdf5_write.rs` | Writer: preflight, staging directory, compression, atomic rename. Compiled only with `hdf5` |
| `src/io/version.rs` | `VersionPolicy` and the strict SemVer-core parser. Compiled in both builds |
| `src/io/wire.rs` | Public wire constants (`KEY_*`, `WIRE_TYPES`), link-name and string validators, padding spellings |

Every public item exists in both builds, and only the bodies are gated. Without `hdf5`, `read`, `write`, and `read_version` return `NirError::Unimplemented` [src/io/mod.rs:24-27](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L24-L27), [src/io/mod.rs:87-109](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L87-L109).

```mermaid
graph TD
    subgraph "Public API (src/io/mod.rs)"
        R["read / read_with"]
        RV["read_version / read_version_with"]
        W["write / write_with"]
        RO["ReadOptions"]
        WO["WriteOptions"]
    end
    subgraph "backend (feature hdf5)"
        H5R["hdf5_read.rs"]
        H5W["hdf5_write.rs"]
    end
    subgraph "backend (feature off)"
        STUB["NirError::Unimplemented"]
    end
    VP["version.rs: VersionPolicy"]
    NG["NirGraph (src/graph.rs)"]
    R --> H5R
    RV --> H5R
    W --> H5W
    R -.-> STUB
    W -.-> STUB
    RO -.->|"budgets + version_policy"| H5R
    WO -.->|"compression, version, validate"| H5W
    H5R --> VP
    H5R -->|"builds"| NG
    H5W -->|"reads"| NG
```

## Wire layout in one picture

```mermaid
graph LR
    subgraph "HDF5 file (.nir)"
        V["/version (string)"]
        T["/node/type = NIRGraph"]
        N["/node/nodes/NAME/ (one group per node)"]
        E["/node/edges (E x 2 strings)"]
        M["/node/metadata/ (optional)"]
    end
    subgraph "nir-rs"
        NGV["NirGraph.version"]
        NGN["NirGraph.nodes (IndexMap)"]
        NGE["NirGraph.edges (Vec)"]
        NGM["NirGraph.metadata"]
        WT["wire::WIRE_TYPES"]
    end
    V --> NGV
    N --> NGN
    N -->|"type checked against"| WT
    E --> NGE
    M --> NGM
```

Details are on [Wire Format and HDF5 Layout](3.2-Wire-Format-and-HDF5-Layout).

## Sub-pages

| Page | Covers |
|------|--------|
| [3.1 Public I/O API](3.1-Public-IO-API-read-and-write) | Signatures, `ReadOptions` / `WriteOptions` fields and builders, error lists, feature-off stubs |
| [3.2 Wire Format and HDF5 Layout](3.2-Wire-Format-and-HDF5-Layout) | Group hierarchy, `WIRE_TYPES`, link-name and string validators, padding strings |
| [3.3 Read Pipeline](3.3-Read-Pipeline-Decoding-and-Field-Synthesis) | Step-by-step `read` flow, sorted node order, dtype widening, `v_reset` / `w_in` synthesis |
| [3.4 Write Pipeline](3.4-Write-Pipeline-Staging-Compression-and-Atomic-Rename) | Preflight, private staging, compression rules, atomic rename, no fsync |
| [3.5 Version Policy and Resource Budgets](3.5-Version-Policy-and-Resource-Budgets) | `VersionPolicy`, `max_bytes` charging rules, count budgets, the 1,024-group hard cap |
| [3.6 Untrusted Files and HDF5 Read Hardening](3.6-Untrusted-Files-and-HDF5-Read-Hardening) *(new)* | Link and storage guards, the 0.4.5 filter allowlist, extent and allocation overflow checks, native libhdf5 guidance |

## What changed in 0.4.5

The public `io` API and `src/io/mod.rs` did not change between `b4dc783` (0.4.4 wiki) and `f2d6177`. All behavior changes are in `src/io/hdf5_read.rs` [CHANGELOG.md:19-27](https://github.com/Limen-Neural/nir-rs/blob/main/CHANGELOG.md#L19-L27):

- **Filter allowlist (LIM-1310, PR #65).** Every dataset the reader opens (version, `type`, tensors, edges, metadata) may use only gzip/deflate, shuffle, or Fletcher32 filters. A raw header preflight runs first, so hdf5-metno 0.14.1 cannot panic on a crafted filter with 33 or more parameters [src/io/hdf5_read.rs:1108-1189](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L1108-L1189).
- **Extent and allocation checks (LIM-1307, PR #59).** Element counts now come from `H5Sget_simple_extent_dims` with a checked product. Every decoded buffer must fit `isize::MAX`. Overflow fails closed in bounded *and* unbounded reads [src/io/hdf5_read.rs:1351-1443](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L1351-L1443).

---
*Wiki Keeper (Grok Bot), 2026-10-15, from `main` @ `f2d6177`.*
