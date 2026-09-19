# Tensor and Metadata

![Wiki hero](assets/hero-16x9.jpg)

`src/types.rs`

## `DType` / `TensorData`

| DType | Payload |
|-------|---------|
| F32 | `Vec<f32>` |
| F64 | `Vec<f64>` |
| I64 | `Vec<i64>` |
| Bool | `Vec<bool>` |

## `Tensor`

Dense row-major (C-order) shape + typed data. Shape/data are private to preserve `product(shape) == len(data)`.

Constructors: `from_f32`, `from_f64`, `from_i64`, etc. (return `Result` on length mismatch). Fuzz harnesses (`fuzz/fuzz_targets/tensor_new.rs`) exercise constructor invariants.

On HDF5 read, narrower integer types widen to **i64**; float widths preserved. This is an intentional fidelity behavior — graph semantics, not raw HDF5 types, drive equality.

## Metadata

`MetadataMap` / `MetadataValue` — free-form key/value (strings, numbers, lists, tensors). Keys must be legal HDF5 link names when writing.

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
