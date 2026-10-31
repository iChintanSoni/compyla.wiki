# Compyla

Compyla turns markdown into Office documents (**pptx**, **xlsx**, **docx**) and **pdf**, against a written
spec, with your organization's templates. The same input gives the same bytes on every platform.

> **Status: pre-release.** Built from source. pptx and xlsx render today; docx and pdf are being built
> (see the [roadmap](https://github.com/iChintanSoni/compyla/blob/main/docs/roadmap.md) and the [project board](https://github.com/users/iChintanSoni/projects/9)).

## Using Compyla

- [[Getting Started]]: build the CLI, convert and lint your first document
- [[CLI Reference]]: every command and option
- [[Writing Slides]]: markdown for pptx decks
- [[Writing Workbooks]]: markdown for xlsx workbooks
- [[Templates]]: your brand's .potx, .dotx and themes
- [[Diagnostics]]: reading and fixing what lint reports
- [[FAQ]] · [[Glossary]]

## Working on Compyla

- [[Contributor Handbook]]: how every change is made
- [[Architecture Overview]]: the crates and the pipeline
- [[Conformance Suites]]: how behavior is pinned

## The authoritative documents

The wiki explains; these define. They live in the repository, reviewed and versioned with the code:

| Document | What it defines |
|----------|-----------------|
| [markdown-spec.md](https://github.com/iChintanSoni/compyla/blob/main/docs/markdown-spec.md) | The markdown dialect, every profile, diagnostics, limits (normative) |
| [architecture.md](https://github.com/iChintanSoni/compyla/blob/main/docs/architecture.md) | The architecture decisions (D-numbers) |
| [spec/](https://github.com/iChintanSoni/compyla/tree/main/spec) | The diagnostics registry, the IR schema and the conformance suites |
| [CONTRIBUTING.md](https://github.com/iChintanSoni/compyla/blob/main/CONTRIBUTING.md) · [SECURITY.md](https://github.com/iChintanSoni/compyla/blob/main/SECURITY.md) | How to contribute; how to report vulnerabilities |
