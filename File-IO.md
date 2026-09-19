# File I/O

![Wiki hero](assets/hero-16x9.jpg)

`src/io/` — public always; implementation behind feature **`hdf5`**.

## API

| Function | Behavior |
|----------|----------|
| `io::read(path)` | Load `.nir` → `NirGraph`; **permissive** `/version` handling |
| `io::read_with(path, opts)` | Read with `ReadOptions` (budgets, version policy) |
| `io::read_version(path)` / `io::read_version_with` | Read `/version` only |
| `io::write(path, graph)` | Default options |
| `io::write_with(path, graph, opts)` | Compression, version override, validate flag |

Without the feature, all return `NirError::Unimplemented(...)`.

## `WriteOptions`

| Field | Default | Notes |
|-------|---------|-------|
| `compression` | `Some(4)` | Deflate 0..=9 for numeric arrays; None = uncompressed |
| `version` | None | Overrides `graph.version`; else `DEFAULT_NIR_VERSION` = `"1.0.8"` |
| `validate` | `true` | Runs structure + wire checks before truncating the file |

Scalars, empty arrays, and string datasets are **never** compressed (HDF5 limits / no benefit).

## Untrusted-read hardening (#23)

HDF5 reads against hostile files are bounded:

- **Decoded-allocation budget** (`ReadOptions::max_bytes` / `with_max_bytes`): caller-sized budget charged before collections materialize; exceeding it is `NirError::ReadLimitExceeded`
- External links are rejected; VLEN buffers are pre-checked (no scalar-VLEN crash)
- Writes are staged in the destination directory before **atomic replacement**, so a bad write never leaves a truncated model

## Read budgets (#53)

`ReadOptions` also carries count budgets charged globally before collections are materialized:

| Builder | Resource |
|---------|----------|
| `with_max_nodes` | Total nodes across root + nested graphs |
| `with_max_edges` | Total edges across root + nested graphs |
| `with_max_nested_graphs` | Total `NIRGraph` groups decoded, including the root |

Exceeding one is `NirError::ReadCountLimitExceeded`, identifying the exhausted `ReadLimitResource` and graph path. Defaults stay unbounded.

## NIR version compatibility policy (#51)

Default reads are **permissive** (match Python `nir.read`): a missing `/version` or any present string is stored verbatim on `graph.version`. Opt in via `ReadOptions::with_version_policy`:

| `VersionPolicy` | Behavior |
|-----------------|----------|
| `Permissive` (default) | Accept missing or any string, store verbatim |
| `RequirePresent` | Reject a missing `/version` |
| `CompatibleMajor` | Parse `MAJOR.MINOR.PATCH` and accept only caller-supplied majors (typically `[0, 1]`); prerelease/build suffixes parsed then ignored |

Policy failures are `NirError::IncompatibleVersion` and run before the graph body is decoded.

## Read policy

- Permissive by default: does **not** auto-`validate_structure` (callers decide)
- Graph-level round-trip fidelity, not byte-identical to h5py (node order stable in-memory via `IndexMap`; wire order may differ)

## Write safety

Pre-checks names, compression range, string NULs, usize extents **before** `File::create` so a bad graph does not wipe an existing model.

## Related

- [Wire Format](Wire-Format)
- [Testing and Fixtures](Testing-and-Fixtures)
- [Errors](Errors)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
