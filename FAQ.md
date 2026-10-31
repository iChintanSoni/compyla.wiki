# FAQ

**Which formats work today?** pptx and xlsx. docx and pdf are being built (Phase C on the [roadmap](https://github.com/iChintanSoni/compyla/blob/main/docs/roadmap.md)).

**Can I use my company's PowerPoint template?** Yes: `--template brand.potx`. Your masters, layouts, theme and
fonts are kept, and localized layout names match by type. See [[Templates]].

**Why did my slide get a different layout than I expected?** Layouts are inferred from content; name one with
`::: layout Two Content`. `lint` reports `layout_overflow` when content doesn't fit.

**Why is `007` text in my workbook?** Leading zeros would be lost as a number, so codes like it stay text
(and Excel isn't told to flag them).

**Is the output the same every time?** Yes, byte for byte, on every platform.

**Does Compyla run macros or fetch anything?** No. Templates with macros are refused; nothing is fetched from the network.

**Where do I ask a question?** In [Discussions](https://github.com/iChintanSoni/compyla/discussions/categories/q-a).
Bugs and requests go to [issues](https://github.com/iChintanSoni/compyla/issues/new/choose); vulnerabilities to
[private reporting](https://github.com/iChintanSoni/compyla/security/advisories/new).
