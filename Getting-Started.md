# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

## Install

```toml
[dependencies]
nir-rs = "0.4.3"
```

HDF5 `.nir` I/O (links native libhdf5, so opt-in):

```toml
nir-rs = { version = "0.4.3", features = ["hdf5"] }
```

Debug/export `Serialize` / `Deserialize` for graph types (JSON helpers intentionally stay consumer-side):

```toml
nir-rs = { version = "0.4.3", features = ["serde"] }
```

From git — pin a release tag (same tree as the matching crates.io release once published):

```toml
nir-rs = { git = "https://github.com/Limen-Neural/nir-rs", tag = "v0.4.3" }
```

### System dependency (`hdf5` feature)

| Platform | Package |
|----------|---------|
| Ubuntu/Debian | `apt install libhdf5-dev` |
| Fedora | `dnf install hdf5-devel` |
| macOS | `brew install hdf5` |
| Hermetic | depend on `hdf5-metno = { version = "0.14", features = ["static", "zlib"] }` — Cargo feature unification applies it to this crate's copy |

The repo ships `.cursor/Dockerfile` / `.devcontainer` with Rust + `libhdf5-dev` for agents, and a prebuilt image (`ghcr.io/limen-neural/nir-rs:0.4.3`) with Rust 1.98.1 + libhdf5.

## Build a graph (no HDF5)

```rust
use nir_rs::nodes::{Input, Output};
use nir_rs::{NirGraph, NirNode};

fn main() -> nir_rs::Result<()> {
    let mut g = NirGraph::new();
    g.insert_node("input", NirNode::Input(Input {
        shape: vec![4],
        metadata: Default::default(),
    }))?;
    g.insert_node("output", NirNode::Output(Output {
        shape: vec![4],
        metadata: Default::default(),
    }))?;
    g.add_edge("input", "output");
    g.validate_structure()?;
    Ok(())
}
```

## Load, inspect, save a LIF model

The worked example ([`examples/load_inspect_lif.rs`](https://github.com/Limen-Neural/nir-rs/blob/main/examples/load_inspect_lif.rs), requires `hdf5`):

```bash
cargo run --example load_inspect_lif --features hdf5 -- model.nir copy.nir
```

It prints the NIR version, node/edge counts, graph structure, and a preview of the first elements of every LIF node's parameters, then round-trips the file.

## Read / write `.nir` (low-level)

```rust
// requires features = ["hdf5"]
let graph = nir_rs::io::read("model.nir")?;
nir_rs::io::write("copy.nir", &graph)?;
```

Without the feature, the `io` surface still compiles but returns `NirError::Unimplemented`. See [File I/O](File-IO) for budgets, version policy, and atomic writes.

## Develop

```bash
cargo fmt --check
cargo test                      # default features: graph model, no libhdf5
cargo test --all-features        # + HDF5 I/O, fixtures, round-trips
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps --all-features
```

No Python in build, tests, or CI — fixtures are vendored binary `.nir` files.

## Next

- [NirGraph](NirGraph)
- [File I/O](File-IO)
- [Nodes](Nodes)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
