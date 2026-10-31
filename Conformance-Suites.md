# Conformance Suites

Behavior is pinned by fixtures in [spec/conformance/](https://github.com/iChintanSoni/compyla/tree/main/spec/conformance); its
[README](https://github.com/iChintanSoni/compyla/blob/main/spec/conformance/README.md) is the contract any implementation can follow.

| Suite | Pins | A fixture holds |
|-------|------|-----------------|
| parse | Markdown to IR, and parse diagnostics | `input.md`, the expected IR and diagnostics |
| lint | Validation diagnostics per format | `input.md`, the expected diagnostics |
| compose | Slide segmentation and layouts; xlsx placement and formulas | the compose summary |
| render | The output: a projection of the file plus package checks (XPath), rendered twice for identical bytes | `input.md`, assets, the expected projection |
| inspect | Template reports, including hostile templates | the template, the expected report |

Each fixture's `case.json` names its spec sections and change numbers, its format and its **oracle**:
`prototype` (the TypeScript prototype agrees), `corrected` (the prototype is wrong; the fixture corrects it)
or `none`.

## Adding a fixture

1. Number it in its suite (001–099 agree with the prototype, 100+ are corrections or new).
2. Write `case.json`, `input.md` and `expected.json`; generate any binaries with a script in `spec/tools/`.
3. Run `cargo test --workspace` and `node spec/tools/check.mjs --schemas`.

Render fixtures are checked by `spec/tools/render_check.py` (run through uv).
