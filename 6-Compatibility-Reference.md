<!-- Wiki Keeper (Grok Bot): refreshed against nir-rs main f2d6177 (0.4.5) on 2026-10-15 -->

# Compatibility Reference

<details>
<summary>Relevant source files</summary>

Source files for this page:

- [COMPATIBILITY.md](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md)
- [CHANGELOG.md](https://github.com/Limen-Neural/nir-rs/blob/main/CHANGELOG.md)
- [tests/fixtures/README.md](https://github.com/Limen-Neural/nir-rs/blob/main/tests/fixtures/README.md)
- [tests/fixtures/synfire/README.md](https://github.com/Limen-Neural/nir-rs/blob/main/tests/fixtures/synfire/README.md)
- [src/io/hdf5_read.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs)
- [src/io/mod.rs](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs)

</details>

`nir-rs` makes only **fixture-backed** compatibility claims. A newer upstream NIR release is not supported until fixtures and tests cover it [COMPATIBILITY.md:16-17](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L16-L17).

## Release matrix

The table combines `COMPATIBILITY.md` with the actual tags and crates.io state:

| nir-rs | Git tag → commit | crates.io | Fixture basis | Notes |
|--------|------------------|-----------|---------------|-------|
| **0.4.5** (current) | `v0.4.5` → `f2d6177` | 0.4.5 (CHANGELOG date 2026-10-08) | Paper @ `7883c3c` + Hugging Face + **five Synfire artifacts** | HDF5 read hardening, untrusted-file guidance |
| 0.4.4 | `v0.4.4` → `2d1500d` | 0.4.4 | Paper @ `7883c3c` + Hugging Face (added in 0.4.4) | Graph model, validation, HDF5 I/O, Serde, `ReadOptions` count budgets, `VersionPolicy` |
| 0.4.3 | `v0.4.3` → `bee7126` | 0.4.3 | Same paper commit | Toolchain pin 1.97.1 → 1.98.1, package `exclude` cleanup |
| 0.4.2 | `v0.4.2` → `754bbfe` | 0.4.2 | Same paper commit | Docs patch (consumer README); `rust-version` raised to 1.97.1 |
| 0.4.1 | `v0.4.1` → `9456834` | 0.4.1 | Same paper commit | First crates.io release |
| 0.4.0 | `v0.4.0` → `1a10846` | none | Same paper commit | First git-tagged consumer pin |

Sources: [COMPATIBILITY.md:6-15](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L6-L15), [CHANGELOG.md:9-178](https://github.com/Limen-Neural/nir-rs/blob/main/CHANGELOG.md#L9-L178), [CHANGELOG.md:120-123](https://github.com/Limen-Neural/nir-rs/blob/main/CHANGELOG.md#L120-L123)

> [!NOTE]
> `COMPATIBILITY.md`'s matrix has no row for **0.4.2**, which is both tagged and published, and its 0.4.1 row doesn't mention the `v0.4.1` tag, which exists [COMPATIBILITY.md:8-14](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L8-L14).

## Fixture coverage

| Corpus | Files | Highlights | Page |
|--------|:---:|-----------|------|
| Paper (neuromorphs/NIR @ `7883c3c`) | 8 | LIF (Norse/Rockpool), f64 LIF, braille CubaLIF RNNs, nested `NIRGraph`, Sinabs CNN | [4.2](4.2-Fixture-Based-Interoperability-Tests) |
| Hugging Face (NeuroCUDA, `nir==1.0.8`) | 2 | Affine + IF MLP. CNN with the only real **AvgPool2d** | [4.2.1](4.2.1-Hugging-Face-Fixtures-and-Attribution) |
| Synfire registry *(0.4.5)* | 5 | Three byte-identical to paper files. New: `ifsynfire` (recurrent IF) and `swavelet` (first real **LI**). Embedded versions 0.1.1, 0.2.0, 1.0.7 | [4.2.2](4.2.2-Synfire-Registry-Fixtures) |

Wire families covered only by synthetic round-trips: `Scale`, `Conv1d`, `I`, `CubaLI`, `Delay`, `Threshold`, and symbolic padding strings [tests/fixtures/README.md:36-56](https://github.com/Limen-Neural/nir-rs/blob/main/tests/fixtures/README.md#L36-L56).

## Fidelity semantics

| Topic | Behavior (from code) |
|-------|----------------------|
| Round-trip | Graph-level, not byte-identical HDF5. Group order and chunk layout may differ from h5py [COMPATIBILITY.md:60](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L60) |
| Node order | **Sorted by name on read**, so reading the same file twice gives the same order. `edges` order is preserved exactly [src/io/hdf5_read.rs:371-374](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L371-L374), [src/io/mod.rs:342-347](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/mod.rs#L342-L347) |
| Dtype widening | Tensors keep `f32`/`f64`. Narrower ints and `u64` (checked) become `I64`. Scalar float metadata becomes `F64` |
| Optional fields | Absent `v_reset` → `Some(zeros_like(v_threshold))` for LIF/CubaLIF/IF. Absent `w_in` → `Some(ones_like(v_leak))` for CubaLI/CubaLIF. Flatten `start_dim`/`end_dim` → 1/−1 [src/io/hdf5_read.rs:968-997](https://github.com/Limen-Neural/nir-rs/blob/main/src/io/hdf5_read.rs#L968-L997) |
| Wire type strings | Exact upstream strings. `Identity` is not on the wire |
| Parameter validation | Opt-in `validate_parameters`. Reads never run it, and default writes don't either |
| `/version` | Permissive by default. Opt-in `RequirePresent` / `CompatibleMajor`, checked before body decode |
| Untrusted files *(0.4.5 guidance)* | Use `read_with` budgets. Only unfiltered, deflate, shuffle, and Fletcher32 datasets are read. Use libhdf5 ≥ 1.14.4 or a patched equivalent (guidance, not enforced) [COMPATIBILITY.md:78-87](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L78-L87) |

> [!NOTE]
> Two fidelity rows in `COMPATIBILITY.md` don't match the reader. "Optional fields … absent on the wire means default / `None` in Rust" [COMPATIBILITY.md:63](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L63): the reader always synthesizes `Some(..)`, so `None` never comes out of a read. "Node order: Insertion / iteration order is stable in-memory (`IndexMap`)" [COMPATIBILITY.md:61](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L61): true, but it leaves out that the reader *sorts* names, which the `read` rustdoc says explicitly.

## Features

| Feature | Default | Requires | Provides |
|---------|:---:|----------|----------|
| none | yes | nothing native | Graph model, validation, errors |
| `serde` | no | none | `Serialize` / `Deserialize` (debug/export) |
| `hdf5` | no | system libhdf5 or the static recipe | `.nir` read/write and the HDF5 tests |

Sources: [COMPATIBILITY.md:68-76](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L68-L76)

## Toolchain (MSRV)

There is a single pin, **Rust 1.99.0**, in `rust-toolchain.toml`, GitHub Actions, and `package.rust-version`. CI does not test older compilers [COMPATIBILITY.md:89-96](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L89-L96).

## Updating claims

Add licensed fixtures with provenance, extend the tests, update the matrix and fixture list, and note the change in the changelog. Never claim an upstream version without fixtures [COMPATIBILITY.md:98-104](https://github.com/Limen-Neural/nir-rs/blob/main/COMPATIBILITY.md#L98-L104).

## License

The crate is MIT OR Apache-2.0. Vendored fixtures keep their own licenses: paper `.nir` files are BSD 3-Clause [tests/fixtures/README.md:94-101](https://github.com/Limen-Neural/nir-rs/blob/main/tests/fixtures/README.md#L94-L101), the Hugging Face files are MIT (`tests/fixtures/huggingface/LICENSE-NeuroCUDA`), and the Synfire files are BSD 3-Clause (`tests/fixtures/synfire/LICENSE-Synfire`).

---
*Wiki Keeper (Grok Bot), 2026-10-15, from `main` @ `f2d6177`.*
