# Architecture

![Wiki hero](assets/hero-16x9.jpg)

## Owns

- In-memory NIR graph model and closed node type set
- Wire-accurate type strings for HDF5 interoperability with the Python reference
- Reading/writing `.nir` (HDF5) with graph-level round-trip fidelity
- Structured errors (`NirError`, `ParameterError`) and structural validation
- Untrusted-read hardening (decoded-allocation budgets, count budgets) and atomic writes

## Does not own

- Training or simulation of SNNs
- Hardware mapping (silicon-bridge consumes graphs; this crate does not emit RTL)
- Framework converters (producer/consumer crates)
- Custom NIR nodes until upstream adopts them

## Layers

```text
┌──────────────────────────────────────────┐
│  NirGraph + NirNode + Tensor             │  always available
├──────────────────────────────────────────┤
│  io::wire (keys, WIRE_TYPES)             │  always available
├──────────────────────────────────────────┤
│  serde feature (debug/export DX)          │  opt-in
├──────────────────────────────────────────┤
│  io::read / write (hdf5 feature)          │  native libhdf5
└──────────────────────────────────────────┘
```

## Design rules

- Wire type names match neuromorphs/NIR **exactly** (`CubaLIF`, not `CurrLIF`)
- Exhaustive `NirNode` enum so consumers (e.g. silicon-bridge) match without a catch-all
- No Python in repo/CI — fixtures are vendored binaries
- Consumers depend on this crate for I/O — do not reimplement HDF5 decode elsewhere
- Default branch is `Main` (capital M) on GitHub; CI targets both `Main` and `main`
- SemVer for the 0.x line: breaking public API → minor (0.5.0), never a silent patch; additive API prefers patch if compatible; deliberate breaks must update `package.version`, the changelog, and the package workflow's semver baseline

## Upstream

- Spec: https://github.com/neuromorphs/NIR
- Docs: https://neuroir.org/docs/
- Paper: Nature Communications 2024 (DOI 10.1038/s41467-024-52259-9)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
