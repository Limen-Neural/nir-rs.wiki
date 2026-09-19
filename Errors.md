# Errors

![Wiki hero](assets/hero-16x9.jpg)

`src/error.rs` — `thiserror`, `#[non_exhaustive]`. `pub type Result<T> = std::result::Result<T, NirError>;` With feature `hdf5`, `From<hdf5::Error>` → `Io` (the underlying error is rendered into the message string so `NirError` stays `Clone + Eq`).

## `NirError` variants

| Variant | When |
|---------|------|
| `Unimplemented` | HDF5 API without the `hdf5` feature |
| `UnknownNodeType` | Wire type string not in `WIRE_TYPES` |
| `DuplicateNode` / `MissingNode` | Graph construction / edge lookup |
| `DuplicateEdge` | Same directed edge twice |
| `InvalidGraph` | Structure problem incl. nesting deeper than `MAX_NESTING_DEPTH` (with path context) |
| `UnsupportedVersion` | Reserved for version hard-rejects |
| `IncompatibleVersion` | Opt-in `VersionPolicy` rejected this file's `/version`; default reads never produce this |
| `MissingField` | Required wire field absent |
| `InvalidTensor` | Shape/data mismatch |
| `InvalidNodeParameters` | Opt-in `validate_parameters` conv/pool invariant failed (carries node name/path, wire type, failing invariant) — HDF5 reads never emit this |
| `ReadLimitExceeded` | Bounded read would exceed its decoded-allocation budget |
| `ReadCountLimitExceeded` | Bounded read would exceed a node/edge/nested-graph count budget (`ReadLimitResource`) |
| `Io` | Filesystem / HDF5 library failure (message string) |

## `ParameterError`

Typed conv/pool parameter failures: `WeightRank`, `Groups`, `ChannelGroupDivisibility`, `ExtentArity`, `ExtentRank`, `ExtentDType`, `ExtentPositive`, `ExtentNonNegative`, … Returned inside `NirError::InvalidNodeParameters`.

## Related

- [File I/O](File-IO)
- [NirGraph](NirGraph)
- [Nodes](Nodes)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
