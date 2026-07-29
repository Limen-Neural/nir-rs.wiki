# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Upstream NIR

| Resource | URL |
|----------|-----|
| Python IR / serializers | https://github.com/neuromorphs/NIR |
| Docs | https://neuroir.org/docs/ |
| Paper | Nature Comm. 2024 · DOI 10.1038/s41467-024-52259-9 |

## Limen Neural consumers (planned / adjacent)

| Crate | Relationship |
|-------|----------------|
| **nir-rs** (this) | Shared Rust IR + `.nir` I/O |
| silicon-bridge | Hardware mapping from graphs |
| axon-encoder | Sensory encoding pipelines |
| neuromod | SNN dynamics (not IR) |
| engram-parser | GGUF weights (orthogonal format) |
| hybrid-fusion | ANN↔SNN orchestration |

Tracking: [LIM-822](https://linear.app/rpd-34/issue/LIM-822), GitHub milestones / issue #1.

## Related

- [Architecture](Architecture)
- [Wire Format](Wire-Format)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `df72fc9` (main)*
