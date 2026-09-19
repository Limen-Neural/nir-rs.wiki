<!-- DeepWiki source=Limen-Neural/nir-rs branch=main locale=en commit=b4dc7835 generated_at=2026-09-19T01:06:25.190115 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CITATION.cff](CITATION.cff)
- [README.md](README.md)
- [src/lib.rs](src/lib.rs)

</details>



`nir-rs` is a pure-Rust implementation of the **Neuromorphic Intermediate Representation (NIR)**. It provides a typed graph model and opt-in HDF5-based `.nir` I/O interoperable with the official Python reference implementation ([neuromorphs/NIR](https://github.com/neuromorphs/NIR)) [README.md:3-16](), [src/lib.rs:3-8]().

NIR serves as a framework-agnostic graph format for Spiking Neural Networks (SNNs)—acting as an equivalent to ONNX for conventional neural networks or GGUF for LLMs—enabling models to move across simulators and neuromorphic hardware without rewriting [README.md:17-20](). This crate allows Rust applications, servers, and embedded pipelines to manipulate NIR models without embedding a Python runtime [README.md:21-25]().

### System Context

The following diagram illustrates how `nir-rs` maps neuromorphic concepts and graph topologies into code entities and the underlying HDF5 wire format.

**System Architecture: NIR Graph to Wire Format**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Neuromorphic Model"]
        B["Graph Topology"]
        C["Hardware Parameters"]
    end

    subgraph "Code Entity Space (nir-rs)"
        D["NirGraph"]
        E["NirNode"]
        F["Tensor"]
        G["io::write"]
        H["io::read"]
    end

    subgraph "Wire Format (.nir)"
        I["HDF5 Group /node"]
        J["HDF5 Dataset /version"]
        K["HDF5 Dataset /edges"]
    end

    A --> D
    B --> D
    D --> E
    E --> F
    D -- "Serializes via" --> G
    G --> I
    G --> J
    G --> K
    H -- "Deserializes to" --> D
```
Sources: [README.md:13-20](), [README.md:145-160](), [src/lib.rs:3-16]()

---

## Core Objectives and Scope

The core objective of `nir-rs` is providing rigorous type-safety, structural validation, and HDF5 interoperability. 

### In-Scope
*   **Typed Graph Model**: An idiomatic Rust API centered around [`NirGraph`](src/graph.rs) and the closed [`NirNode`](src/nodes/mod.rs) enum [README.md:44-47](), [src/lib.rs:12-16]().
*   **Wire Compatibility**: Exact matching of HDF5 node `type` strings (e.g., `CubaLIF`, `Conv2d`, `SumPool2d`) to ensure compatibility with Python `nir` [README.md:36-38](), [src/lib.rs:14]().
*   **HDF5 I/O**: Opt-in support for reading and writing `.nir` files via the `hdf5` feature flag [README.md:13-15](), [src/lib.rs:18-21]().
*   **Structural Validation**: Worklist-based traversal and invariant checks for graphs and nested subgraphs [README.md:46](), [src/lib.rs:108-111]().

### Out-of-Scope
*   SNN simulation or training [README.md:49-51]().
*   Direct hardware mapping or bitstream generation [README.md:52]().
*   Framework-specific converters or exporters [README.md:53-55]().

---

## Technical Stack and Architecture

The library is split into core data structures (`NirGraph`, `NirNode`, `Tensor`, `MetadataMap`) which have no system dependencies, and an opt-in `hdf5` module that links against native `libhdf5` [README.md:13-15](), [src/lib.rs:18-19](). An independent `serde` feature provides support for debug serialization (JSON/RON) [src/lib.rs:23-26]().

**Entity Relationship: Core Data Structures**
```mermaid
classDiagram
    class NirGraph {
        +IndexMap nodes
        +Vec edges
        +MetadataMap metadata
        +insert_node(name, node)
        +add_edge(source, target)
        +validate_structure()
    }
    class NirNode {
        <<enumeration>>
        Input
        Output
        Lif
        Conv2d
        Affine
        Graph(NirGraph)
    }
    class Tensor {
        +Vec shape
        +TensorData data
        +DType dtype
    }
    NirGraph "1" *-- "many" NirNode : contains
    NirNode "1" *-- "many" Tensor : parameters
    NirNode --o NirGraph : recursive subgraph
```
Sources: [README.md:108-132](), [src/lib.rs:42-90]()

---

## Wiki Map

The wiki is structured into the following sections:

### 1.1. Getting Started
Covers dependency setup, enabling `hdf5` and `serde` feature flags, system prerequisites (`libhdf5`), and executing the `load_inspect_lif` example.
*   *For details, see [Getting Started](#1.1).*

### 1.2. Project Conventions and Versioning
Details Rust toolchain pins, the Rust edition, semver policies for the 0.x release series, wire-type naming rules, and release tracking in `CHANGELOG.md`.
*   *For details, see [Project Conventions and Versioning](#1.2).*

### 2. Core Graph Model
Deep dive into the in-memory graph representation: `NirGraph`, `NirNode` variants, `Tensor` type system, and structured error handling via `NirError`.

### 3. HDF5 I/O Layer
Explains the `.nir` file format, HDF5 group hierarchy, read/write pipelines, version policies, and resource security limits.

### 4. Testing and Quality Assurance
Overview of multi-layered testing strategies including property-based tests (`proptest`), fixture corpora interoperability, error-path security tests, and fuzzing harnesses.

### 5. CI/CD and Infrastructure
Details GitHub Actions workflows, containerized development environments, and quality gates.

### 6. Compatibility Reference
Fixture-backed compatibility philosophy, supported node families, and MSRV pinning.

### 7. Glossary
Definitions of domain-specific terms, abbreviations, and code pointers.

---
**Sources:**
* [README.md:1-190]()
* [src/lib.rs:1-125]()
* [CITATION.cff:1-65]()
