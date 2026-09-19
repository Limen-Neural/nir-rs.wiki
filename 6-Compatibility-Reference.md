<!-- DeepWiki source=Limen-Neural/nir-rs branch=main locale=en commit=b4dc7835 generated_at=2026-09-19T01:06:25.190115 -->

# Compatibility Reference

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [COMPATIBILITY.md](COMPATIBILITY.md)
- [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0)
- [LICENSE-MIT](LICENSE-MIT)

</details>



The purpose of this page is to document the fixture-backed compatibility philosophy of `nir-rs`, the supported NIR node families, fidelity semantics (round-trip, dtype widening, optional fields), Minimum Supported Rust Version (MSRV) pinning, upstream commit pins, licensing, and the process for updating the compatibility matrix.

## Fixture-Backed Compatibility Philosophy

The core of the compatibility strategy is the rejection of theoretical claims in favor of **test-backed claims** [COMPATIBILITY.md:14-15](). Compatibility is defined by the ability to ingest, validate, and round-trip vendored fixtures located in `tests/fixtures/` [COMPATIBILITY.md:15-16](). 

A newer upstream NIR release is **not** automatically supported until fixtures and test harnesses are updated [COMPATIBILITY.md:15-16]().

### Supported Node Families and Fixture Coverage

The following table tracks the verification status of NIR node families and their source fixtures:

| Fixture | Exercises (Node Families / Structure) | Source / Notes |
| :--- | :--- | :--- |
| `lif_norse.nir` | Input / Affine / LIF / Output; `f32`; optional `v_reset` **absent** | [COMPATIBILITY.md:22-22]() |
| `lif_rockpool.nir` | Rockpool: Input / **Linear** / LIF / Output; underscore names | [COMPATIBILITY.md:23-23]() |
| `two_lif_neurons.nir` | Linear + LIF; `f64` | [COMPATIBILITY.md:24-24]() |
| `braille_noDelay_bias_zero.nir` | CubaLIF, multi-edge, dotted names; Affine + zero bias | [COMPATIBILITY.md:25-25]() |
| `braille_noDelay_noBias_subtract.nir` | CubaLIF RNN with **Linear** (no bias) | [COMPATIBILITY.md:26-26]() |
| `braille_noDelay_bias_zero_subgraph.nir` | Nested `NirGraph` (Affine inner) | [COMPATIBILITY.md:27-27]() |
| `braille_noDelay_noBias_subtract_subgraph.nir` | Nested `NirGraph` (Linear inner) | [COMPATIBILITY.md:28-28]() |
| `cnn_sinabs.nir` | Conv2d, IF, SumPool2d, Flatten, Affine | [COMPATIBILITY.md:29-29]() |
| `huggingface/neurocuda_mlp_mnist.nir` | Affine + IF MLP; NIR `/version` **1.0.8** | [COMPATIBILITY.md:43-43]() |
| `huggingface/neurocuda_cnn_nmnist.nir` | Conv2d, IF, **AvgPool2d**, Flatten, Affine | [COMPATIBILITY.md:44-44]() |

Sources: [COMPATIBILITY.md:18-45]()

## Fidelity Semantics

`nir-rs` implements explicit behaviors to bridge the impedance mismatch between the dynamic Python/HDF5 ecosystem and static Rust typing:

* **Round-Trip Fidelity:** Guaranteed at the **graph-level**, not byte-for-byte HDF5 identity. Field values and topology match after a `read -> write -> read` sequence [COMPATIBILITY.md:52-52]().
* **Node Order:** Insertion and iteration order is stable in-memory via `IndexMap`, though wire order may differ from Python exporters [COMPATIBILITY.md:53-53]().
* **DType Widening:** Metadata is widened within documented I/O rules; equality checks rely on graph semantics rather than raw HDF5 types [COMPATIBILITY.md:54-54]().
* **Optional Fields:** Absent wire fields (such as LIF `v_reset` or Cuba `w_in`) translate to `None` or default tensors in Rust, while present fields are preserved [COMPATIBILITY.md:55-55]().
* **Wire Type Strings:** Must match upstream neuromorphs/NIR strings exactly (e.g., `CubaLIF`, `Conv2d`, `SumPool2d`). Marketing aliases are rejected [COMPATIBILITY.md:56-56]().
* **Parameter Validation:** Opt-in via `NirGraph::validate_parameters`. Default reads remain permissive and default writes do not enforce convolution/pooling invariant checks [COMPATIBILITY.md:57-57]().
* **Version Policy on Read:** Default reading is permissive. Callers can opt in using `ReadOptions::version_policy` (`RequirePresent` or `CompatibleMajor`). Failures trigger `NirError::IncompatibleVersion` [COMPATIBILITY.md:58-58]().

Sources: [COMPATIBILITY.md:46-59]()

## MSRV Pinning and Upstream Commit Pins

* **Minimum Supported Rust Version (MSRV):** Pinned to **1.98.1** across `rust-toolchain.toml`, GitHub Actions workflows, and crate metadata (`package.rust-version`) [COMPATIBILITY.md:72-74](). The project does not run a test matrix on the cargo floor; the floor is raised when dependencies or language features require it [COMPATIBILITY.md:76-77]().
* **Upstream NIR Commit Pin:** Upstream fixtures are vendored from `neuromorphs/NIR` at commit `7883c3c` (for the paper corpus) and specific Hugging Face revisions (`Krishnav1234/neurocuda-mlp-mnist-snn` @ `5a24224`, `Krishnav1234/neurocuda-cnn-nmnist-snn` @ `1ee6ba2`) [COMPATIBILITY.md:10-44]().

Sources: [COMPATIBILITY.md:10-44,70-77]()

## Licensing

`nir-rs` is dual-licensed under the MIT License and the Apache License 2.0 [LICENSE-MIT:1-19](), [LICENSE-APACHE-2.0:1-137](). Upstream fixtures and derivative works maintain their respective attribution and provenance requirements (e.g., Hugging Face subcorpus licenses).

Sources: [LICENSE-MIT:1-19](), [LICENSE-APACHE-2.0:1-137]()

## Compatibility Data Flow

The following diagram illustrates how incoming `.nir` files flow through the I/O decoder, undergo wire type checking and field synthesis, and instantiate the internal `NirGraph` model.

**Compatibility Verification Pipeline**
```mermaid
graph TD
    subgraph "ExternalSpace"
        A["PythonNIRImporter"] -- "Writes" --> B["File nirFile"]
        C["tests/fixtures/*.nir"] -- "Vendored" --> B
    end

    subgraph "nir_rs::io"
        B --> D["HDF5 Group Decoder"]
        D --> E{"Wire Type Check"}
        E -- "Unknown" --> F["NirError::UnknownNodeType"]
        E -- "Valid" --> G["Field Synthesis"]
        G --> H["DType Widening"]
    end

    subgraph "nir_rs::core"
        H --> I["NirNode Enum"]
        I --> J["IndexMap NirNode"]
        J --> K["validate_structure()"]
        K -- "Success" --> L["NirGraph Container"]
    end

    style F stroke-dasharray: 5 5
```
Sources: [COMPATIBILITY.md:33-44](), [tests/fixtures/README.md:1-7]()

## Wire Type to Code Mapping

This diagram maps official NIR wire strings to their corresponding code entities in `nir-rs`.

**Wire Type Mapping**
```mermaid
classDiagram
    class WireTypes {
        <<Constant>>
        +WIRE_TYPES : &[&str]
    }

    class NirNode {
        <<enumeration>>
        CubaLIF(CubaLIF)
        Conv2d(Conv2d)
        SumPool2d(SumPool2d)
        LIF(LIF)
        Linear(Linear)
    }

    class io_module {
        <<module>>
        +read()
        +write()
    }

    WireTypes ..> io_module : "defines vocabulary"
    io_module ..> NirNode : "deserializes into"
```
Sources: [COMPATIBILITY.md:43-43](), [tests/fixtures/README.md:24-31]()

## Process for Updating the Compatibility Matrix

When upstream [neuromorphs/NIR](https://github.com/neuromorphs/NIR) introduces changes, update the compatibility matrix using these steps:

1. **Add or refresh fixtures:** Place licensed `.nir` files under `tests/fixtures/` with complete provenance documentation [COMPATIBILITY.md:81-81]().
2. **Extend tests:** Add HDF5 and graph test coverage so claims remain strictly test-backed [COMPATIBILITY.md:82-82]().
3. **Update documentation:** Modify the release matrix and fixture tables in `COMPATIBILITY.md` and this wiki page [COMPATIBILITY.md:83-83]().
4. **Log changes:** Record modifications under the `[Unreleased]` section in `CHANGELOG.md` [COMPATIBILITY.md:84-84]().
5. **Strict verification:** Do not claim support for upstream versions without corresponding passing fixtures [COMPATIBILITY.md:85-85]().

Sources: [COMPATIBILITY.md:79-86]()
