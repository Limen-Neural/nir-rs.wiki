# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Definition |
|------|------------|
| **NIR** | Neuromorphic Intermediate Representation — standard interchange format for spiking neural networks (neuroir.org) |
| **`.nir`** | HDF5 file containing a NIR graph (node groups + edges + `/version`) |
| **NirGraph** | In-memory graph: insertion-ordered nodes, directed edges, optional nested graphs |
| **NirNode** | Closed enum of node kinds; wire type strings must match the Python reference exactly |
| **Wire type** | The `type` string on disk (`LIF`, `CubaLIF`, `Conv2d`, `NIRGraph`, …) — unknown strings are `UnknownNodeType` |
| **DType** | Tensor element type: F32, F64, I64, Bool |
| **VersionPolicy** | Opt-in `/version` compatibility check (`Permissive` default, `RequirePresent`, `CompatibleMajor`) |
| **Read budget** | Decoded-allocation byte budget (`max_bytes`) and node/edge/nested-graph count budgets for untrusted reads |
| **Atomic write** | Writes staged in the destination directory, then atomically swapped in |
| **Graph-level fidelity** | Round-trip equality at the node/edge level (not byte-identical to h5py) |
| **validate_structure** | Structural check (endpoints, duplicate edges; cycles allowed) |
| **validate_parameters** | Opt-in conv/pool parameter invariants producing typed `ParameterError` |
| **fixtures** | Vendored Python-produced `.nir` files proving interoperability |

## See Also

- [Home](Home)
- [NirGraph](NirGraph)
- [File I/O](File-IO)
- [Wire Format](Wire-Format)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
