# Writing Slides

How markdown becomes a pptx deck. The rules are in [§8 of the spec](https://github.com/iChintanSoni/compyla/blob/main/docs/markdown-spec.md).

## Slides

- `---` on its own line ends a slide and starts the next. Empty slides are skipped.
- A slide's **title** is its first heading. Later headings become bold, demoted headings in the content.
- With more than one slide, the first is a **Title Slide** when its content fits (a title and a subtitle).

## Layouts

The house set: **Title Slide, Title and Content, Section Header, Two Content, Comparison, Title Only,
Blank, Content with Caption, Picture with Caption, Quote**.

Without a `::: layout`, the layout is inferred, first match wins:

| Content | Layout |
|---------|--------|
| Nothing but the title | Section Header |
| A `<!-- col -->` marker | Two Content |
| One table | Title and Content |
| One image, optionally with one text block | Picture with Caption |
| One quote | Quote |
| Two blocks | Two Content |
| Anything else | Title and Content |

Choose one explicitly as the slide's first content:

```markdown
## Before and after

::: layout Comparison
:::

Before

Old process

<!-- col -->

After

| Metric | Value |
|--------|-------|
| Speed  | 2x    |
```

Content that doesn't fit its layout is still shown (never dropped), with `layout_overflow`.

## Directives

| Directive | Effect |
|-----------|--------|
| `::: layout <name>` | Chooses the layout |
| `::: notes` | Speaker notes |
| `::: image fit=contain` / `fit=cover` | The whole image fits its area (default), or it fills the area, cropped evenly |
| `<!-- col -->` | Starts the next column (Two Content, Comparison) |

## What renders how

- **Text:** paragraphs, lists (bulleted and numbered, nine levels), task items (☑ ☐), code in a monospace
  face, quotes in italics.
- **Tables:** a table frame in the template's default table style, header first, with each column's alignment.
- **Images:** PNG, JPEG or GIF, upright by their EXIF orientation; alt text becomes the picture's description.
- **Links:** web links are hyperlinks; `[see the plan](#plan)` jumps to the slide titled "Plan".
- **Notes:** the slide's notes page. Paragraphs and lists keep their formatting; code and images there
  become plain text (an image is its alt text).

## Accessibility

A slide's heading is always written as a real slide title (even on Blank), shapes are written in reading
order, and images carry their alt text, so PowerPoint's accessibility checker passes. Give every slide a
heading and every image alt text.
