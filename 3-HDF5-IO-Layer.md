<!-- DeepWiki source=Limen-Neural/nir-rs branch=main locale=en commit=b4dc7835 generated_at=2026-09-19T01:06:25.190115 -->

# HDF5 I/O Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/io/mod.rs](src/io/mod.rs)

</details>



The `io` module provides the implementation for reading and writing `.nir` files, the official HDF5-based interchange format for Neuromorphic Intermediate Representation (NIR). This layer ensures interoperability between `nir-rs` and the upstream Python `nir` package [src/io/mod.rs:5-8]().

The I/O implementation is feature-gated behind the `hdf5` flag to keep the core graph model dependency-free for users who do not require file access [src/io/mod.rs:12-18](). When the feature is disabled, the API remains available but returns `NirError::Unimplemented` [src/io/mod.rs:24-27]().

### System Integration
The following diagram illustrates how the public API interacts with the HDF5 backend and the core `NirGraph` model, bridging the natural language system concepts to code entities.

**I/O Module Architecture**
```mermaid
graph TD
    subgraph "Public API [src/io/mod.rs]"
        read["pub fn read()"]
        write["pub fn write()"]
        ReadOptions["pub struct ReadOptions"]
        WriteOptions["pub struct WriteOptions"]
    end

    subgraph "Feature Gated Backend [src/io/backend]"
        H5R["hdf5_read.rs"]
        H5W["hdf5_write.rs"]
    end

    subgraph "Core Model [src/graph/mod.rs]"
        NG["NirGraph"]
    end

    read -->|delegates| H5R
    write -->|delegates| H5W
    H5R -->|constructs| NG
    H5W -->|inspects| NG
    ReadOptions -.->|configures| H5R
    WriteOptions -.->|configures| H5W
```
Sources: [src/io/mod.rs:55-108]()

---

### Public I/O API: read and write
The public API provides high-level functions to load and save graphs. It uses `ReadOptions` to enforce security boundaries, such as a `max_bytes` decoded-allocation budget to prevent zip-bomb-style attacks from malformed HDF5 files [src/io/mod.rs:118-155](). `WriteOptions` allow for tuning HDF5-specific parameters like gzip compression levels and atomic staging.

For details on function signatures, option builders, and the feature-gating stub pattern returning `NirError::Unimplemented`, see [Public I/O API: read and write](#3.1).

Sources: [src/io/mod.rs:24-118]()

---

### Wire Format and HDF5 Layout
The `.nir` format follows a specific HDF5 hierarchy. Graphs are stored under a `/node` group, with individual nodes in `/node/nodes/<name>/` and connectivity defined in the `/node/edges` dataset [src/io/wire.rs](). The `WIRE_TYPES` constant defines the exact strings used to identify neuromorphic primitives (e.g., `"LIF"`, `"Conv2d"`) on the wire.

For details on the group hierarchy (`/version`, `/node/nodes/<name>/`, `/node/edges`, metadata), `WIRE_TYPES`, link name/string validators, and padding wire strings, see [Wire Format and HDF5 Layout](#3.2).

Sources: [src/io/mod.rs:55](), [src/io/wire.rs]()

---

### Read Pipeline: Decoding and Field Synthesis
Reading a `.nir` file involves more than just loading data; the pipeline performs node ordering, **DType widening** for scalar metadata, and **field synthesis** for optional parameters. For example, if a node is missing optional fields like `v_reset` or `w_in` on the wire, the reader synthesizes them to match the expected in-memory model.

For details on the decoding logic, nested subgraph decoding, and allocation budgeting, see [Read Pipeline: Decoding and Field Synthesis](#3.3).

Sources: [src/io/mod.rs:118-155](), [src/io/hdf5_read.rs]()

---

### Write Pipeline: Staging, Compression, and Atomic Rename
To prevent file corruption, the write pipeline uses an **atomic staging protocol**. Data is first written to a temporary file in a secure directory (mode `0700` via `secure_staging_base`) before being flushed and promoted to the destination. The pipeline also applies selective gzip compression rules to optimize storage and performance.

For details on the staging lifecycle, untrusted-parent-directory detection, preflight checks, and compression rules, see [Write Pipeline: Staging, Compression, and Atomic Rename](#3.4).

Sources: [src/io/hdf5_write.rs]()

---

### Version Policy and Resource Budgets
The I/O layer handles upstream version compatibility via `io::VersionPolicy` (`RequirePresent`, `CompatibleMajor`) gating `/version` in `src/io/version.rs`. Additionally, `ReadOptions` provides byte and count budgets (`max_nodes`, `max_edges`, `max_nested_graphs`) that raise `ReadLimitExceeded` or `ReadCountLimitExceeded` when exceeded.

For details on version policies and budget enforcement, see [Version Policy and Resource Budgets](#3.5).

Sources: [src/io/mod.rs:31-48](), [src/io/version.rs]()

---

### Data Mapping: HDF5 to Code Entities
The following diagram maps HDF5 file structures to the corresponding internal Rust types and validation constants, bridging the wire format to code entity space.

**HDF5 Wire Mapping**
```mermaid
graph LR
    subgraph "HDF5 File (.nir)"
        V["/version"]
        E["/node/edges"]
        N["/node/nodes/my_lif/"]
        T["/node/nodes/my_lif/type"]
    end

    subgraph "Code Entities [src/io/wire.rs]"
        NGV["NirGraph.version"]
        NGE["NirGraph.edges"]
        NN["NirNode"]
        WT["WIRE_TYPES"]
    end

    V -->|Read into| NGV
    E -->|Decoded to| NGE
    N -->|Deserialized as| NN
    T -->|Validated against| WT
```
Sources: [src/io/mod.rs:31-48](), [src/io/wire.rs]()
