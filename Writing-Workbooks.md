# Writing Workbooks

How markdown becomes an xlsx workbook. The rules are in [§9 of the spec](https://github.com/iChintanSoni/compyla/blob/main/docs/markdown-spec.md).

## Structure

| Markdown | Workbook |
|----------|----------|
| `# Heading` | Starts a **sheet** with that name (repaired if Excel wouldn't accept it) |
| A table | A **range**, stacked below the previous one with a blank row between |
| `## Heading` before a table | The range's **title**, bold, merged across it |
| A paragraph before a table | The range's **note**, italic |
| Lists, quotes, code, images | Ignored, with `xlsx_ignored_content` |

## Values

Each cell's text is tested: numbers (`120000`, `-12.5`), percents (`14%`), dates (`2026-01-31`) and
booleans (`true`) become real values; anything else stays text. Leading zeros (`007`) and more than
15 significant digits stay text, so codes and IDs survive.

Give a column a type with `::: columns`:

```markdown
::: columns B:currency(EUR), Growth:percent(1), C:date
:::
```

Types: `number` (with decimals), `currency` (a three-letter code), `percent` (decimals), `date`,
`text`, `boolean`. Columns are named by letter (from the table's first column) or by header text.

## Formulas

A cell starting with `=` is a formula. **References are table-relative**: the header row is row 1 and
the table's first column is A, wherever the table lands. `Sheet!B5` refers to another sheet. Only an
allowlist of functions is accepted, and nothing that reaches the network.

## Placement and Excel tables

```markdown
::: anchor D2
:::

::: table name=people, style=striped, autofilter
| Name | Site |
|------|------|
| Ana  | [home](https://example.com) |
:::
```

`anchor` places a table at a cell instead of stacking it; `table` makes it an Excel table (with a name,
a style and filter buttons).

## What you get

Columns sized to what they show, a bold header row on a light fill, links underlined, and, with a
template, its fonts and colors ([[Templates]]). Excel's limits are checked: text over 32,767 characters,
formulas over 8,192, more than 65,530 links on a sheet, or more than 200 custom number formats are errors.
