# Diagnostics

Every problem Compyla finds is a **diagnostic**: a code, a severity, a position, a message and usually a hint.
Every code is listed in the [diagnostics registry](https://github.com/iChintanSoni/compyla/blob/main/spec/diagnostics.json).

```text
deck.md:12: warning[layout_overflow]: This slide's content doesn't fit the Title and Content layout, which holds a title and one block.
  hint: Split the slide with `---`; Title and Content was inferred from the content.
```

## Severities

- **error**: `convert` writes nothing (exit code 1).
- **warning**: the output is written; something was repaired, ignored or approximated.
- **advisory** warnings stay warnings under `--strict`; every other warning becomes an error there.

## Positions and paths

Diagnostics point at a line (and a column where it matters). With `--json`, each also carries a `path`:
a JSON Pointer to the IR node it concerns, down to a table cell (`/body/0/children/1/rows/0/2`). IR input
without positions gets paths only.

## Order and the cap

Diagnostics come sorted by line, then column, code and path. At most 1,000 are reported, errors first, so
when an error blocks the output, the list always shows it.

## Common ones

| Code | Means | Usually fix by |
|------|-------|----------------|
| `layout_overflow` | More content than the slide's layout holds | Splitting the slide with `---`, or another layout |
| `unknown_layout` | A `::: layout` name that doesn't exist | Using a listed name |
| `layout_not_in_template` | Your template lacks that layout | Adding it to the template, or `--layout-alias` |
| `image_unresolved` | An image file wasn't found | Fixing the path |
| `typed_value_invalid` | A value doesn't match its column's type | Fixing the value or the `columns` entry |
| `formula_error` | A formula Compyla can't translate | Following the hint (functions, references) |
| `template_invalid` / `template_unresolved` | The template can't be used | Supplying a valid one |
