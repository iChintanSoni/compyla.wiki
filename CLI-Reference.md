# CLI Reference

```text
compyla parse <file.md>
compyla lint <file> [--ir] [--format docx|pdf|pptx|xlsx] [--strict] [--json]
                    [--template <file>] [--layout-alias <name>=<layout>]...
compyla convert <file> [lint's options] [-o <output>]
compyla template inspect <template>
```

## Commands

| Command | What it does |
|---------|--------------|
| `parse` | Prints the document's IR (the parsed structure) and its parse diagnostics as JSON |
| `lint` | Checks the document for a format. The format comes from `--format`, else the frontmatter's `format` |
| `convert` | Writes the document in a format (pptx or xlsx in this build), next to the input unless `-o` says where |
| `template inspect` | Prints a template's report as JSON: kind, theme, fonts, styles, layouts and their placeholders |

## Options

| Option | Meaning |
|--------|---------|
| `--ir` | The input is IR JSON ([§10.7](https://github.com/iChintanSoni/compyla/blob/main/docs/markdown-spec.md)) instead of markdown |
| `--format` | The output format; overrides the frontmatter's `format` |
| `--strict` | Escalate every non-advisory warning to an error ([§11.1](https://github.com/iChintanSoni/compyla/blob/main/docs/markdown-spec.md)) |
| `--json` | Print diagnostics as JSON (the shape of `spec/diagnostic.schema.json`) |
| `--template <file>` | The template package to use. Otherwise the frontmatter's `template`, resolved against the input file's folder; otherwise the house template |
| `--layout-alias <name>=<layout>` | Bind a pptx layout name to one of the supplied template's layouts. Repeatable |
| `-o <output>` | Where `convert` writes |

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success (warnings allowed) |
| 1 | An error diagnostic blocks the output (`convert` writes nothing) |
| 2 | An operation or usage error: no format, an unknown option, an unreadable file, an invalid `--layout-alias` |

## Images and templates

Image sources and the frontmatter's `template` are read relative to the input file's folder. Remote
image URLs aren't fetched: `lint` treats them as existing, and `convert` can't embed them.
