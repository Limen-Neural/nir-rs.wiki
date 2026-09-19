<!-- DeepWiki source=Limen-Neural/nir-rs branch=main locale=en commit=b4dc7835 generated_at=2026-09-19T01:06:25.190115 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [COMPATIBILITY.md](COMPATIBILITY.md)
- [src/io/mod.rs](src/io/mod.rs)
- [src/lib.rs](src/lib.rs)
- [src/nodes.rs](src/nodes.rs)
- [src/types.rs](src/types.rs)

</details>



This page provides definitions for the domain-specific terminology, architectural concepts, and data structures used throughout the `nir-rs` codebase. It serves as a bridge between the neuromorphic engineering domain and the Rust implementation details.

## Core Concepts

### NIR (Neuromorphic Intermediate Representation)
A framework-agnostic graph format designed for Spiking Neural Networks (SNNs). It allows models to move between simulators (like Norse, Sinabs, or Rockpool) and neuromorphic hardware without manual rewriting [COMPATIBILITY.md:3-4](). The Rust implementation provides a typed, high-performance representation [src/lib.rs:3-8]().

### The Graph Model
The top-level container in `nir-rs` is the `NirGraph`. It represents a directed graph where nodes are computational primitives and edges represent the flow of data or spikes [src/lib.rs:12-16]().

| Entity | Code Type | Description |
| :--- | :--- | :--- |
| **Graph** | `NirGraph` | Holds a map of nodes, a list of edges, and global metadata [src/lib.rs:123-123](). |
| **Node** | `NirNode` | A variant in a closed enum representing a specific SNN operation [src/nodes.rs:45-55](). |
| **Edge** | `(String, String)` | A directed identity link between a source node name and a destination node name [src/lib.rs:12-16](). |
| **Tensor** | `Tensor` | An N-dimensional array holding parameters like weights, biases, or time constants [src/types.rs:104-110](). |

Sources: [src/lib.rs:3-16](), [src/nodes.rs:45-55](), [src/types.rs:104-110]()

## Structural Mapping: Natural Language to Code

The following diagram maps high-level NIR concepts to their specific implementations in the `nir-rs` crate, bridging Natural Language Space to Code Entity Space.

**Diagram: Concept to Entity Mapping**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["TheModel"]
        B["NeuronLayer"]
        C["Connection"]
        D["Parameters"]
    end

    subgraph "Code Entity Space"
        A1["NirGraph"]
        B1["NirNode"]
        C1["EdgesVec"]
        D1["Tensor"]
    end

    A --- A1
    B --- B1
    C --- C1
    D --- D1

    A1 -->|contains| B1
    A1 -->|defines| C1
    B1 -->|parameterizedBy| D1
```
Sources: [src/lib.rs:123-125](), [src/nodes.rs:45-55](), [src/types.rs:104-110]()

## Data Representation Terms

### C-Order (Row-Major)
Tensors in `nir-rs` are stored in C-order (row-major), where the last dimension is contiguous in memory [src/types.rs:83-85](). This matches the default layout of NumPy, ensuring compatibility with the Python NIR reference.

### DType
The `DType` enum specifies the scalar type of data within a `TensorData` buffer [src/types.rs:11-24]().
*   `F32`: 32-bit float [src/types.rs:15-17]().
*   `F64`: 64-bit float [src/types.rs:17-19]().
*   `I64`: 64-bit signed integer [src/types.rs:19-21]().
*   `Bool`: Boolean [src/types.rs:21-24]().

### MetadataMap
A type alias used to store free-form key-value pairs associated with nodes or the graph itself [src/lib.rs:125-125]().

Sources: [src/types.rs:11-85](), [src/lib.rs:123-125]()

## Computational Primitives (`NirNode`)

The `NirNode` enum is a closed set of computational nodes mirroring upstream HDF5 `type` strings [src/nodes.rs:45-55]().

### Node Families
*   **Ports**: `Input` and `Output` define the graph boundary [src/nodes.rs:55-61]().
*   **Linear Transforms**: `Affine`, `Linear`, and `Scale` [src/nodes.rs:62-70]().
*   **Spatial**: `Conv1d`, `Conv2d`, `SumPool2d`, `AvgPool2d`, and `Flatten` [src/nodes.rs:71-106]().
*   **Neuron Models**:
    *   `Li`: Leaky Integrator [src/nodes.rs:95-97]().
    *   `Lif`: Leaky Integrate-and-Fire [src/nodes.rs:98-100]().
    *   `CubaLif`: Current-based LIF [src/nodes.rs:80-82]().
    *   `I` / `If`: Integrator / Integrate-and-Fire [src/nodes.rs:89-94]().
*   **Structural**: `Delay`, `Threshold`, and nested `Graph` [src/nodes.rs:83-112]().

Sources: [src/nodes.rs:45-113]()

## I/O and Wire Format

### Wire Type
The exact string used in the HDF5 node structures to identify a node type [src/nodes.rs:116-140](). These must match the Python reference exactly (e.g., `CubaLIF`) [src/nodes.rs:128-128]().

### Decoded-Allocation Budget
A safety mechanism in `ReadOptions` controlled by resource budgets like `max_bytes` [src/io/mod.rs:119-155](). It tracks the cumulative memory required to decode an HDF5 file into a `NirGraph` to prevent denial-of-service vectors from malicious files [src/io/mod.rs:125-155]().

### Staging Protocol
The process of writing a `.nir` file by staging writes securely before promoting them to the destination path [COMPATIBILITY.md:10-12]().

**Diagram: I/O Data Flow and Entity Mapping**
```mermaid
graph LR
    subgraph "Storage Space"
        FILE["HDF5File"]
    end

    subgraph "Code Entity Space"
        READ["io::read"]
        WRITE["io::write"]
        GRAPH["NirGraph"]
        ERR["NirError"]
    end

    FILE -->|H5Dread| READ
    READ -->|constructs| GRAPH
    READ -.->|onFailure| ERR
    GRAPH -->|serializesTo| WRITE
    WRITE -->|atomicRename| FILE
```
Sources: [src/io/mod.rs:3-9](), [src/lib.rs:123-125]()

## Error Taxonomy

The `NirError` enum categorizes all failures within the crate [src/lib.rs:122-122]().

| Variant | Context | Meaning |
| :--- | :--- | :--- |
| `DuplicateNode` | `NirGraph` | A node name is already taken in the graph map [src/lib.rs:123-123](). |
| `MissingNode` | `NirGraph` | An edge points to a name not found in the nodes collection [src/lib.rs:123-123](). |
| `InvalidTensor` | `Tensor` | The product of the `shape` dimensions does not match the `data` length [src/types.rs:152-157](). |
| `Unimplemented` | `io` | The `hdf5` feature is disabled, but an I/O function was called [src/io/mod.rs:91-107](). |

Sources: [src/lib.rs:122-125](), [src/types.rs:152-157](), [src/io/mod.rs:91-107]()
