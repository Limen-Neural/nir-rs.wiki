# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition |
|------|------------|
| **NIR** | Neuromorphic Intermediate Representation |
| **`.nir`** | HDF5 container for NIR graphs |
| **NirGraph** | In-memory nodes + edges + metadata |
| **NirNode** | Closed enum of computational node kinds |
| **Wire type** | Exact HDF5 `type` string (`CubaLIF`, `LIF`, …) |
| **hdf5-metno** | Maintained HDF5 Rust bindings used by this crate |
| **Round-trip fidelity** | Graph semantics preserved, not byte-identical files |
| **DEFAULT_NIR_VERSION** | `"1.0.8"` when writing without graph.version |

## See Also

- [Home](Home)
- [Nodes](Nodes)
- [Wire Format](Wire-Format)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `df72fc9` (main)*
