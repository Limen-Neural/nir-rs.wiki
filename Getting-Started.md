# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Install

Default branch on GitHub is often **`Main`** (capital M); use your remote’s actual default:

```toml
[dependencies]
nir-rs = { git = "https://github.com/Limen-Neural/nir-rs", branch = "main" }

# With HDF5 .nir I/O (links libhdf5):
# nir-rs = { git = "...", features = ["hdf5"] }
```

### System dependency (`hdf5` feature)

| Platform | Package |
|----------|---------|
| Ubuntu/Debian | `apt install libhdf5-dev` |
| macOS | `brew install hdf5` |
| Hermetic | depend on `hdf5-metno` with `features = ["static", "zlib"]` so unification applies |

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

## Read / write `.nir`

```rust
// requires features = ["hdf5"]
let graph = nir_rs::io::read("model.nir")?;
nir_rs::io::write("copy.nir", &graph)?;
```

Without the feature, `io::read` / `write` still exist and return `NirError::Unimplemented`.

## Develop

```bash
cargo fmt --check
cargo test
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps --all-features
```

No Python in build, tests, or CI — fixtures are vendored binary `.nir` files.

## Next

- [NirGraph](NirGraph)
- [File I/O](File-IO)
- [Nodes](Nodes)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `df72fc9` (main)*
