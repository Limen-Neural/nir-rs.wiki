# Testing and Fixtures

![Wiki hero](assets/hero-16x9.jpg)

```bash
cargo test                  # default features (graph only)
cargo test --all-features   # + hdf5 I/O and all fixtures
cargo test --release --all-features  # heavy HDF5 suites (roundtrips + property tests) gated here
```

Heavy HDF5 suites (roundtrips + property tests) run only in `--release --all-features` to keep the developer loop fast.

## Fixture corpus

- **Vendored Python-produced fixtures** (BSD-3, `tests/fixtures/` + `MANIFEST.toml`): Rockpool/noBias/nested/CNN variants, from upstream NIR commit `7883c3c`
- **Hugging Face corpus** (`tests/fixtures/huggingface/`): `neurocuda_mlp_mnist.nir` and `neurocuda_cnn_nmnist.nir`, checksummed (`hf_fixture_checksums`), README with exact Hugging Face model/dataset refs, converted with upstream `nir==1.0.8`. `hdf5_huggingface` asserts structural integrity (node/edge counts, wire keys); `CNN→NIR` coverage is structural only — **no inference/numerical parity claimed**
- Corpus provenance documented in COMPATIBILITY.md; claims are fixture-backed only

## Test suites

| Area | Suites |
|------|--------|
| Fixtures | `hdf5_fixtures`, `hdf5_huggingface`, `hf_fixture_checksums` |
| Round-trips | `hdf5_roundtrip`, `prop_hdf5` (proptest) |
| Untrusted input | `hdf5_untrusted` (read-limit hardening), `hdf5_read_errors`, `hdf5_read_limits`, `hdf5_write_errors`, `hdf5_version_policy` |
| Invariants | `prop_invariants` (proptest), `serde_debug`, `validation` |
| Unit | inline `#[cfg(test)]` modules |

Heavy HDF5 suites gate on `--release --all-features`; the default test job stays fast.

## Fuzzing

```bash
cargo fuzz build              # compile targets (nightly, CI-fuzz)
cargo fuzz run <target> -- -max_total_time=30  # campaign, opt-in
```

- Targets: `graph_structure`, `link_names`, `tensor_new` (fuzz/fuzz_targets/)
- Zero-panic goal; runs in CI (`CI-Fuzz` workflow)
- `cargo-fuzz` is pinned in `fuzz/Cargo.toml` (`0.11.4`, comment "pinned in fuzz dir, not root")
- Seed corpus: committed golden fixtures; long campaigns are opt-in

## Related

- [CI and Quality](CI-and-Quality)
- [File I/O](File-IO)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
