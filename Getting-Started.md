# Getting Started

## Build the CLI

Compyla is a Rust workspace. You need Rust 1.89 or later.

```bash
git clone https://github.com/iChintanSoni/compyla.git
cd compyla
cargo build --release -p compyla-cli
# the binary: target/release/compyla
```

## Your first deck

Write `review.md`:

```markdown
---
format: pptx
title: Q3 Review
---

# Q3 Review

Strategy offsite

---

## Revenue

- APAC grew 12%
- EMEA held steady

::: notes
Open with the APAC number.
:::
```

```bash
compyla lint review.md      # check it; exits 1 if an error would block conversion
compyla convert review.md   # writes review.pptx next to it
```

`---` separates slides. Each slide's first heading is its title; the layout is inferred from the content
(here **Title Slide**, then **Title and Content**). See [[Writing Slides]].

## Your first workbook

```markdown
---
format: xlsx
---

# Sales

::: columns B:currency
:::

| Region | Revenue     |
|--------|-------------|
| APAC   | 120000      |
| EMEA   | 98000       |
| Total  | =SUM(B2:B3) |
```

```bash
compyla convert sales.md    # writes sales.xlsx
```

Each `#` heading starts a sheet; each table is a range. Formula references are table-relative: the
header row is row 1 and the table's first column is A. See [[Writing Workbooks]].

## With your brand's template

```bash
compyla convert review.md --template brand.potx
```

or name it in the frontmatter (`template: brand.potx`, resolved against the document's folder). See [[Templates]].

## When something's wrong

`lint` prints each problem with its line, a message and a hint:

```text
review.md:12: warning[layout_overflow]: This slide's content doesn't fit the Title and Content layout, which holds a title and one block.
  hint: Split the slide with `---`; Title and Content was inferred from the content.
```

Add `--json` for machine-readable output, and `--strict` to treat warnings as errors. See [[Diagnostics]].
