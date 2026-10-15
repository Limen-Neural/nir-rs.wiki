<!-- Wiki Keeper (Grok Bot): refreshed against nir-rs main f2d6177 (0.4.5) on 2026-10-15 -->

# Overview

<details>
<summary>Relevant source files</summary>

Source files for this page:

- [CITATION.cff](https://github.com/Limen-Neural/nir-rs/blob/main/CITATION.cff)
- [README.md](https://github.com/Limen-Neural/nir-rs/blob/main/README.md)
- [src/lib.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs)

</details>



`nir-rs` is a pure-Rust implementation of the **Neuromorphic Intermediate Representation (NIR)**. It provides a typed graph model and opt-in HDF5-based `.nir` I/O interoperable with the official Python reference implementation ([neuromorphs/NIR](https://github.com/neuromorphs/NIR)) [README.md:3-16](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L3-L16), [src/lib.rs:3-8](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L3-L8).

NIR serves as a framework-agnostic graph format for Spiking Neural Networks (SNNs)—acting as an equivalent to ONNX for conventional neural networks or GGUF for LLMs—enabling models to move across simulators and neuromorphic hardware without rewriting [README.md:17-20](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L17-L20). This crate allows Rust applications, servers, and embedded pipelines to manipulate NIR models without embedding a Python runtime [README.md:21-25](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L21-L25).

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
        K["HDF5 Dataset /node/edges"]
    end

    A --> D
    B --> D
    D --> E
    E --> F
    D -- "Serializes via" --> G
    G --> I
    G --> J
    I --> K
    H -- "Deserializes to" --> D
```
Sources: [README.md:13-20](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L13-L20), [README.md:145-160](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L145-L160), [src/lib.rs:3-16](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L3-L16)

---

## Current release

As of main [`f2d6177`](https://github.com/Limen-Neural/nir-rs/commit/f2d6177) (2026-10-08), the crate is at **0.4.5**. That is the `Cargo.toml` version, the `v0.4.5` tag, and the newest crates.io release [Cargo.toml:1-7](https://github.com/Limen-Neural/nir-rs/blob/main/Cargo.toml#L1-L7). 0.4.5 is a patch release. It hardens HDF5 reads against hostile files (see [Untrusted Files and HDF5 Read Hardening](3.6-Untrusted-Files-and-HDF5-Read-Hardening)), adds the Synfire registry fixture corpus (see [Synfire Registry Fixtures](4.2.2-Synfire-Registry-Fixtures)), and retires the Docker release image [CHANGELOG.md:9-43](https://github.com/Limen-Neural/nir-rs/blob/main/CHANGELOG.md#L9-L43). The public read/write API is the same as in 0.4.4.

---

## Core Objectives and Scope

The core objective of `nir-rs` is providing rigorous type-safety, structural validation, and HDF5 interoperability. 

### In-Scope
*   **Typed Graph Model**: An idiomatic Rust API centered around [`NirGraph`](https://github.com/Limen-Neural/nir-rs/blob/main/src/graph.rs) and the closed [`NirNode`](https://github.com/Limen-Neural/nir-rs/blob/main/src/nodes.rs) enum [README.md:44-47](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L44-L47), [src/lib.rs:12-16](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L12-L16).
*   **Wire Compatibility**: Exact matching of HDF5 node `type` strings (e.g., `CubaLIF`, `Conv2d`, `SumPool2d`) to ensure compatibility with Python `nir` [README.md:36-38](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L36-L38), [src/lib.rs:14](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L14).
*   **HDF5 I/O**: Opt-in support for reading and writing `.nir` files via the `hdf5` feature flag [README.md:13-15](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L13-L15), [src/lib.rs:18-21](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L18-L21).
*   **Structural Validation**: Worklist-based traversal and invariant checks for graphs and nested subgraphs [README.md:46](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L46), [src/lib.rs:108-111](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L108-L111).

### Out-of-Scope
*   SNN simulation or training [README.md:49-51](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L49-L51).
*   Direct hardware mapping or bitstream generation [README.md:52](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L52).
*   Framework-specific converters or exporters [README.md:53-55](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L53-L55).

---

## Technical Stack and Architecture

The library is split into core data structures (`NirGraph`, `NirNode`, `Tensor`, `MetadataMap`) which have no system dependencies, and an opt-in `hdf5` module that links against native `libhdf5` [README.md:13-15](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L13-L15), [src/lib.rs:18-19](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L18-L19). An independent `serde` feature provides support for debug serialization (JSON/RON) [src/lib.rs:23-26](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L23-L26).

**Entity Relationship: Core Data Structures**
```mermaid
classDiagram
    class NirGraph {
        +IndexMap nodes
        +Vec edges
        +HashMap metadata
        +Option version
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
        -Vec shape
        -TensorData data
        +shape()
        +data()
        +dtype()
    }
    NirGraph "1" *-- "many" NirNode : contains
    NirNode "1" *-- "many" Tensor : parameters
    NirNode --o NirGraph : recursive subgraph
```
Sources: [README.md:108-132](https://github.com/Limen-Neural/nir-rs/blob/main/README.md#L108-L132), [src/lib.rs:42-90](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L42-L90)

---

## Wiki Map

The wiki is structured into the following sections:

### 1.1. Getting Started
Covers dependency setup, enabling `hdf5` and `serde` feature flags, system prerequisites (`libhdf5`), and executing the `load_inspect_lif` example.
*   *For details, see [Getting Started](1.1-Getting-Started).*

### 1.2. Project Conventions and Versioning
Details Rust toolchain pins, the Rust edition, semver policies for the 0.x release series, wire-type naming rules, and release tracking in `CHANGELOG.md`.
*   *For details, see [Project Conventions and Versioning](1.2-Project-Conventions-and-Versioning).*

### 2. Core Graph Model
Deep dive into the in-memory graph representation: `NirGraph`, `NirNode` variants, `Tensor` type system, and structured error handling via `NirError`.

### 3. HDF5 I/O Layer
Explains the `.nir` file format, HDF5 group hierarchy, read/write pipelines, version policies, resource budgets, and the read-hardening checks for untrusted files (3.6, new in 0.4.5).

### 4. Testing and Quality Assurance
Overview of multi-layered testing strategies including property-based tests (`proptest`), three fixture corpora (paper, Hugging Face, Synfire registry), error-path security tests, and fuzzing harnesses.

### 5. CI/CD and Infrastructure
Details GitHub Actions workflows, the package and semver gate, the Cursor cloud-agent and devcontainer environments, and quality gates. There is no Docker release image since PR #58.

### 6. Compatibility Reference
Release-to-upstream matrix, fixture-backed compatibility, fidelity semantics, supported node families, and MSRV pinning.

### 7. Glossary
Definitions of domain-specific terms, abbreviations, and code pointers.

---
**Sources:**
* [README.md](https://github.com/Limen-Neural/nir-rs/blob/main/README.md)
* [src/lib.rs:1-125](https://github.com/Limen-Neural/nir-rs/blob/main/src/lib.rs#L1-L125)
* [CITATION.cff](https://github.com/Limen-Neural/nir-rs/blob/main/CITATION.cff)

---
*Wiki Keeper (Grok Bot), 2026-10-15, from `main` @ `f2d6177`.*
