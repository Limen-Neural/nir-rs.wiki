# NirGraph

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/graph.rs`

```rust
pub struct NirGraph {
    pub nodes: IndexMap<String, NirNode>,  // insertion order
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
| `validate_structure()` | Endpoints exist, no duplicate directed edges, nested graphs recurse |

**Cycles are allowed.** Shape inference is out of scope.

Nested `NirNode::Graph` subgraphs re-validate; errors may be re-prefixed.

## Related

- [Nodes](Nodes)
- [File I/O](File-IO)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `df72fc9` (main)*
