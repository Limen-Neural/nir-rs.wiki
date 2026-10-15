<!-- Wiki Keeper (Grok Bot): refreshed against nir-rs main f2d6177 (0.4.5) on 2026-10-15 -->

# Glossary

<details>
<summary>Relevant source files</summary>

Source files for this page:

- [src/graph.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/graph.rs)
- [src/nodes.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/nodes.rs)
- [src/types.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/types.rs)
- [src/error.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/error.rs)
- [src/io/mod.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs)
- [src/io/hdf5_read.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs)
- [src/io/version.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/version.rs)
- [src/io/wire.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/wire.rs)

</details>

Terms are listed alphabetically. Each one links to code at `f2d6177` and to the wiki page that covers it in depth.

| Term | Meaning | Code / page |
|------|---------|-------------|
| **Allocation size check** *(0.4.5)* | Each decoded buffer must be ≤ `isize::MAX` bytes. Overflow fails closed with `ReadLimitExceeded` (bounded) or `InvalidTensor` (unbounded) | `allocation_bytes`, `charge_allocation` [src/io/hdf5_read.rs:1361-1389](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L1361-L1389). See [3.6](3.6-Untrusted-Files-and-HDF5-Read-Hardening) |
| **Alias / hard-link cycle** | One `NIRGraph` group reachable twice. Rejected by `LocationToken` tracking that is never popped | [src/io/hdf5_read.rs:317-349](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L317-L349) |
| **C-order** | Row-major element layout of `Tensor` data | `Tensor` [src/types.rs:104-110](https://github.com/Limen-Neural/nir-rs/blob/main/src/types.rs#L104-L110) |
| **`CompatibleMajor`** | `VersionPolicy` variant that accepts listed SemVer majors | [src/io/version.rs:49-70](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/version.rs#L49-L70). See [3.5](3.5-Version-Policy-and-Resource-Budgets) |
| **CountLedger** | Internal checked, monotonic counter behind `max_nodes`, `max_edges`, and `max_nested_graphs` | [src/io/hdf5_read.rs:54-107](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L54-L107) |
| **Cuba (CubaLI / CubaLIF)** | Current-based leaky integrator, with or without fire. Rust variants `NirNode::CubaLi` / `CubaLif`, wire types `CubaLI` / `CubaLIF` | [src/nodes.rs:55-113](https://github.com/Limen-Neural/nir-rs/blob/main/src/nodes.rs#L55-L113) |
| **Decoded-allocation budget** | `ReadOptions::max_bytes`, a cap on bytes the reader allocates. It is not a file-size limit | [src/io/mod.rs:120-155](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L120-L155) |
| **`DEFAULT_NIR_VERSION`** | `"1.0.8"`, written when no version is set | [src/io/mod.rs:110-115](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L110-L115) |
| **DType** | `F32`, `F64`, `I64`, `Bool`, the in-memory element types. Narrower on-disk integers widen to `I64` | [src/types.rs:13-24](https://github.com/Limen-Neural/nir-rs/blob/main/src/types.rs#L13-L24) |
| **Edge** | `(String, String)` source → destination. Order is significant and preserved | `NirGraph::edges` [src/graph.rs:27-36](https://github.com/Limen-Neural/nir-rs/blob/main/src/graph.rs#L27-L36) |
| **Extent overflow** *(0.4.5)* | A dataset whose shape product doesn't fit `usize`. Detected by `dataset_element_count` and `checked_shape_product` | [src/io/hdf5_read.rs:1391-1449](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L1391-L1449) |
| **Field synthesis** | Filling absent `v_reset` (zeros like `v_threshold`, for LIF/CubaLIF/IF) and `w_in` (ones like `v_leak`, for CubaLI/CubaLIF) on read | [src/io/hdf5_read.rs:968-997](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L968-L997). See [3.3](3.3-Read-Pipeline-Decoding-and-Field-Synthesis) |
| **Filter allowlist** *(0.4.5)* | Only deflate, shuffle, and Fletcher32 dataset filters may be read. Others give `InvalidGraph` | [src/io/hdf5_read.rs:1108-1189](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L1108-L1189) |
| **Fixture corpus** | Vendored real `.nir` files: paper, Hugging Face, and Synfire (0.4.5) | [4.2](4.2-Fixture-Based-Interoperability-Tests) |
| **Hard cap** | `MAX_NESTED_GRAPHS = 1024` graph groups per file, enforced on read and write | [src/io/hdf5_read.rs:36-43](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L36-L43) |
| **I / IF / LI / LIF** | Integrator, integrate-and-fire, leaky integrator, leaky integrate-and-fire. Rust variants `I`, `If`, `Li`, `Lif` | [src/nodes.rs:55-113](https://github.com/Limen-Neural/nir-rs/blob/main/src/nodes.rs#L55-L113) |
| **Link name** | An HDF5 group member name. `wire::check_link_name` rejects empty names, `.`/`..`, `/`, and NUL | [src/io/wire.rs:117-145](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/wire.rs#L117-L145) |
| **`MAX_NESTING_DEPTH`** | `NirGraph::MAX_NESTING_DEPTH = 1024`, the in-memory nesting bound for the validators | [src/graph.rs:101](https://github.com/Limen-Neural/nir-rs/blob/main/src/graph.rs#L101) |
| **MetadataMap / MetadataValue** | `HashMap<String, MetadataValue>`. The variants are `String`, `StringList`, `F64`, `I64`, `Bool`, and `Tensor` | [src/types.rs:291-316](https://github.com/Limen-Neural/nir-rs/blob/main/src/types.rs#L291-L316) |
| **NIR** | Neuromorphic Intermediate Representation, the cross-framework SNN graph format from neuromorphs/NIR | [1](1-Overview) |
| **`NIRGraph`** | Wire type of a (sub)graph. `/node` must be one. In Rust it is `NirNode::Graph(Box<NirGraph>)` | [src/nodes.rs:110-112](https://github.com/Limen-Neural/nir-rs/blob/main/src/nodes.rs#L110-L112) |
| **NirGraph** | The graph container: `nodes: IndexMap`, `edges: Vec`, `metadata: HashMap`, `version: Option<String>` | [src/graph.rs:27-36](https://github.com/Limen-Neural/nir-rs/blob/main/src/graph.rs#L27-L36) |
| **NirNode** | Closed enum of 19 node kinds (18 leaves plus `Graph`) | [src/nodes.rs:55-113](https://github.com/Limen-Neural/nir-rs/blob/main/src/nodes.rs#L55-L113) |
| **Padding** | `Padding::Same`, `Padding::Valid`, or `Padding::Explicit(..)` for convolutions. The symbolic forms are strings on the wire | [src/nodes.rs:18-29](https://github.com/Limen-Neural/nir-rs/blob/main/src/nodes.rs#L18-L29) |
| **ParameterError** | Why `validate_parameters` failed (weight rank, groups, extents, bias, …) | [src/error.rs:14-109](https://github.com/Limen-Neural/nir-rs/blob/main/src/error.rs#L14-L109) |
| **Preflight (filter header)** *(0.4.5)* | Raw `H5Pget_nfilters` / `H5Pget_filter2` check of filter IDs and parameter counts (at most 32) before hdf5-metno parses them | [src/io/hdf5_read.rs:1119-1189](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L1119-L1189) |
| **ReadOptions** | Budgets and version policy for `read_with` / `read_version_with` | [src/io/mod.rs:171-195](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L171-L195) |
| **ReadLimitResource** | `Nodes`, `Edges`, or `NestedGraphs`, carried by `ReadCountLimitExceeded` | [src/error.rs:116-126](https://github.com/Limen-Neural/nir-rs/blob/main/src/error.rs#L116-L126) |
| **Sorted node order** | The reader inserts nodes in sorted-name order, not file or producer order | [src/io/hdf5_read.rs:371-374](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L371-L374) |
| **Staging protocol** | The writer encodes into a private `0700` staging directory, flushes, and atomically renames. No fsync | [3.4](3.4-Write-Pipeline-Staging-Compression-and-Atomic-Rename) |
| **Synfire** | The model registry (`synfire.rpd-34.dev`) that supplied the five pinned 0.4.5 fixtures | [4.2.2](4.2.2-Synfire-Registry-Fixtures) |
| **Tensor / TensorData** | Shape plus contiguous data (`F32`, `F64`, `I64`, or `Bool` vectors). `Tensor::new` checks that the shape product equals the data length | [src/types.rs:40-50](https://github.com/Limen-Neural/nir-rs/blob/main/src/types.rs#L40-L50), [src/types.rs:146-160](https://github.com/Limen-Neural/nir-rs/blob/main/src/types.rs#L146-L160) |
| **`VersionPolicy`** | `Permissive` (default), `RequirePresent`, or `CompatibleMajor { majors }` | [src/io/version.rs:29-70](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/version.rs#L29-L70) |
| **VDS** | HDF5 virtual dataset. Always rejected on read | [src/io/hdf5_read.rs:1076-1106](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L1076-L1106) |
| **Wire type** | The exact HDF5 `type` string, for example `CubaLIF`, `Conv2d`, or `SumPool2d`. All of them are listed in `WIRE_TYPES` | [src/io/wire.rs:40-73](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/wire.rs#L40-L73) |
| **WriteOptions** | `compression` (default gzip 4), `version`, `validate` (default true) | [src/io/mod.rs:243-327](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L243-L327) |

## Error taxonomy (quick reference)

| Variant | Typical source |
|---------|----------------|
| `DuplicateNode`, `MissingNode`, `DuplicateEdge` | `NirGraph::insert_node`, `validate_structure` |
| `InvalidGraph` | structure problems, illegal link names, read-side container and filter guards |
| `InvalidTensor` | `Tensor::new`, element types with no DType, overflowing extents and allocations |
| `InvalidNodeParameters { node, node_type, kind }` | `validate_parameters` only |
| `MissingField`, `UnknownNodeType`, `Io` | read path |
| `IncompatibleVersion`, `ReadLimitExceeded`, `ReadCountLimitExceeded` | `read_with` options |
| `Unimplemented` | `io` stubs without the `hdf5` feature |

Full detail: [2.5 Error Handling](2.5-Error-Handling).

---
*Wiki Keeper (Grok Bot), 2026-10-15, from `main` @ `f2d6177`.*
