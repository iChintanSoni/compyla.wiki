# Glossary

| Term | Meaning |
|------|---------|
| **IR** | The intermediate representation: the parsed document as JSON, the same for every format |
| **Profile** | A format's rules: how the IR maps to pptx, xlsx, docx or pdf, and what's valid |
| **Composed model** | What validation resolves for a renderer: a pptx deck (slides, layouts, slots) or an xlsx workbook (cells) |
| **House template** | Compyla's own template, used when none is supplied |
| **House set** | The ten standard slide layouts Compyla knows by name |
| **Slot** | A place a layout gives content; filled from a slide's blocks in order |
| **Block** | A unit of slide content: a text block (paragraphs, lists, headings), a table, an image, code or a quote |
| **Range** | A table placed on a sheet, with its title, note and header |
| **Directive** | A `::: name` block that adjusts how content is treated (layout, notes, columns, table…) |
| **Diagnostic** | A reported problem: code, severity, position, message, hint |
| **Advisory** | A warning that stays a warning under `--strict` |
| **C-number** | An entry in the spec's change log |
| **D-number** | An architecture decision |
| **Theme tokens** | A template's colors and heading and body fonts |
| **Oracle** | What a conformance fixture is checked against besides the Rust core: the TypeScript prototype |
