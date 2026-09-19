# NirGraph

![Wiki hero](assets/hero-16x9.jpg)

`src/graph.rs`

```rust
pub struct NirGraph {
    pub nodes: IndexMap<String, NirNode>,  // insertion order, stable iteration
    pub edges: Vec<(String, String)>,      // directed (src, dst)
    pub metadata: HashMap<String, MetadataValue>,
    pub version: Option<String>,           // from /version on load
}
```

## API

| Method | Behavior |
|--------|----------|
| `new()` | Empty graph |
| `insert_node(name, node)` | Fail on `DuplicateNode` |
| `add_edge(from, to)` | Append; no endpoint check until validate |
| `get` / `get_mut` | Lookup by name |
| `len` / `is_empty` | Node count |
| `validate_structure()` | Endpoints exist, no duplicate directed edges; cycles are **allowed** — type/shape inference is out of scope |
| `validate_parameters()` | Opt-in convolution/pooling parameter invariants via `NirNode::validate_parameters` |

## Nested graphs

Nested `NirNode::Graph` subgraphs re-validate with path context (errors are `/`-prefixed with the nested path). Validation walks nested subgraphs on a **heap-allocated work list** — process-stack usage no longer grows with nesting depth. Public bound: `NirGraph::MAX_NESTING_DEPTH = 1024`; graphs nested deeper return `NirError::InvalidGraph` with nested path context instead of aborting.

## Related

- [Nodes](Nodes)
- [File I/O](File-IO)
- [Errors](Errors)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
