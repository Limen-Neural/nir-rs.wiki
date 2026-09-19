# Wire Format

![Wiki hero](assets/hero-16x9.jpg)

`src/io/wire.rs` — always compiled.

## Layout

```text
/version                 scalar string (optional on read by default; policy via ReadOptions)
/node                    group — root NIRGraph
  type                   "NIRGraph"
  edges                  (E, 2) string dataset
  nodes/<name>/          one group per node
    type                 e.g. "LIF", "CubaLIF", "Conv2d"
    <field>              datasets
    metadata/            omitted when empty
  metadata/              omitted when empty
```

## Keys

`version`, `node`, `nodes`, `edges`, `metadata`, `type`.

## Version policy

Matches upstream: write the package-compat version (`DEFAULT_NIR_VERSION` = `"1.0.8"`); **do not** reject unknown versions on read by default — see [File I/O](File-IO) for the opt-in `VersionPolicy` (`RequirePresent`, `CompatibleMajor`).

## Link name rules

Node/metadata names reject empty, `/`, `.`, `..`, NULs. Dotted names like `lif1.lif` are allowed (real fixtures use them). Fuzz target `link_names` exercises these rules.

## Related

- [Nodes](Nodes)
- [File I/O](File-IO)

---

*Last updated: September 18, 2026 · package tip `b4dc783` (main) · Devin (Cognition)*
