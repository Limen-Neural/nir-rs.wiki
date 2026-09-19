# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

## Upstream

| Link | Role |
|------|------|
| https://github.com/neuromorphs/NIR | Spec and Python reference |
| https://neuroir.org/docs/ | Upstream docs |
| DOI 10.1038/s41467-024-52259-9 | Preferred paper citation (Nature Communications 2024; see `CITATION.cff`) |

NIR was conceived at the Telluride Neuromorphic Workshop 2023 (acknowledged in the README).

## This crate

- https://github.com/Limen-Neural/nir-rs — Pure-Rust NIR under the Limen-Neural org
- https://crates.io/crates/nir-rs — `nir-rs = "0.4.3"`
- https://docs.rs/nir-rs — docs (default features)

## Consumers

- **silicon-bridge** (rmems) — SNN→FPGA deployment layer; consumes NIR graphs rather than reimplementing HDF5 decode
- **brainstem-daemon**, **limbic-critic**, **plasticity-lab**, **neuromod** — broader Limen-Neural SNN stack; NIR is the interchange format between them

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
