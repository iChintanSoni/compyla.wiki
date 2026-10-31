# Templates

Compyla writes into your organization's template instead of recreating its look. Rules: [§10.4](https://github.com/iChintanSoni/compyla/blob/main/docs/markdown-spec.md).

## Supplying one

- `compyla convert deck.md --template brand.potx`, or
- `template: brand.potx` in the frontmatter, resolved against the document's folder.

The option wins over the frontmatter. A template that can't be found or read is an **error**: Compyla never
silently falls back to its own house style.

| Output | Accepted templates | What's taken |
|--------|--------------------|--------------|
| pptx | .pptx, .potx | Masters, layouts, theme, fonts, notes master: the deck is written into it |
| xlsx | .docx, .dotx, .pptx, .potx | The theme: colors and heading/body fonts (an .xlsx/.xltx isn't used) |
| docx | .docx, .dotx | (renderer in progress) |
| pdf | .docx, .dotx, .pptx, .potx | (renderer in progress) |

## pptx: how layouts are matched

Each slide's layout name (explicit or inferred) binds to one of the template's layouts, in order:

1. a `--layout-alias name=layout` you gave;
2. a layout with the same name (case doesn't matter);
3. for a house layout, the template's layout of the same **type**, so localized templates work ("Titel
   und Inhalt" is Title and Content);
4. otherwise its Title and Content layout (or its first), with `layout_not_in_template`.

The template's own layout names are valid in `::: layout` too; each gives one slot per content placeholder.

```bash
compyla convert deck.md --template brand.potx --layout-alias "Quote=Big Statement"
```

## xlsx: theme tokens

With a docx or pptx template, the workbook takes its theme: cells in its body font, range titles in its
heading font, the header row in its first accent (lightened), links in its link color, and Excel tables
following its accent. Where white text wouldn't be readable on that accent, Excel tables use a dark header instead.

## Inspecting a template

```bash
compyla template inspect brand.potx
```

prints its kind, theme fonts and colors, every font it references (and whether it's embedded), and each
layout with its placeholders: what you need to write markdown against it.

## What's refused

For safety, templates with macros, encryption, DTDs, unsafe paths, or beyond the size and decompression
limits are `template_invalid` ([§12](https://github.com/iChintanSoni/compyla/blob/main/docs/markdown-spec.md)).
