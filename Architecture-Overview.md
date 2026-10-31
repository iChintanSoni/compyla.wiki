# Architecture Overview

A summary; the decisions themselves are in [architecture.md](https://github.com/iChintanSoni/compyla/blob/main/docs/architecture.md).

## One Rust core, every channel

```text
markdown / IR JSON
   │  parse (comrak, frontmatter)          compyla-core
   ▼
  IR  ──── validate + compose (profiles) ──► diagnostics
   │        the composed model per format
   ▼
render: pptx (compyla-pptx), xlsx (compyla-xlsx)   on compyla-ooxml (packages, templates, themes)
   │
   ▼
bytes, identical on every platform
```

| Crate | Role |
|-------|------|
| `compyla-core` | Parsing, the IR, profiles (validation and composition), diagnostics, limits |
| `compyla-ooxml` | Writing and reading OOXML packages safely; templates, layouts, themes, inspection |
| `compyla-pptx`, `compyla-xlsx` | Renderers: serialize the composed model into a package |
| `compyla` | The facade every host calls: `parse`, `lint`, `convert`, `inspect_template` |
| `hosts/cli`, `hosts/wasm` | Thin hosts: I/O and argument parsing only |

## Principles

- **Spec first:** behavior is defined in the spec and pinned by conformance fixtures before it's coded.
- **Template-first output:** documents are written into the template's package, keeping its masters, layouts and theme.
- **Composed models:** validation resolves everything (layouts, slots, cells, formats); renderers only serialize,
  so `lint` and `convert` can't disagree.
- **Deterministic:** fixed timestamps and orders; the same input gives the same bytes.
- **Hostile input is expected:** limits enforced on bytes, no DTDs, no unsafe paths, no macros.
