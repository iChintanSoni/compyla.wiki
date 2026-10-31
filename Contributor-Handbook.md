# Contributor Handbook

How every change to Compyla is made. The short version is [CONTRIBUTING.md](https://github.com/iChintanSoni/compyla/blob/main/CONTRIBUTING.md);
this is the detail.

## Planning on GitHub

- **Every piece of work is an issue**, opened from a form: bug, feature, spec change, real-viewer finding,
  conformance gap, task, docs. Questions and early ideas go to Discussions.
- **Triage** gives each issue a `type:`, an `area:` and a `priority:` label, and a milestone (the phase).
  Labels are defined in `.github/labels.json`; change them there.
- **The [project board](https://github.com/users/iChintanSoni/projects/9)** tracks Status (Backlog → Todo →
  In progress → In review → Done), Size, Start and Target dates, and two-week Iterations.
- **Milestones are phases.** `docs/roadmap.md` describes each phase and lists its open items by issue.

| Priority | Meaning |
|----------|---------|
| P0 | Broken main, data loss or security: drop everything |
| P1 | Needed for the current milestone |
| P2 | Normal |
| P3 | Nice to have |

## The flow for every change

1. **Pick an issue**, move it to In progress, and branch from `main`.
2. **Spec first.** A behavior change starts in `docs/markdown-spec.md`: the text, a C-numbered change-log
   entry, and the diagnostics registry if codes change.
3. **Implement with tests:** unit and integration tests, and conformance fixtures. Generated binaries
   (templates, images) come from scripts in `spec/tools/`, never by hand.
4. **Run everything locally:** `cargo fmt --all`, `cargo clippy --workspace --all-targets -- -D warnings`,
   `cargo test --workspace`, `node spec/tools/check.mjs --schemas`, `node spec/tools/oracle.mjs`.
5. **Check output in real viewers** when it changes: PowerPoint, Excel or Word must open it without a repair
   prompt, and their accessibility checkers must pass.
6. **Open the PR** with `Closes #N` and fill in its checklist. Move the issue to In review.
7. **Independent review.** Every finding is fixed in the PR or filed as an issue. Fix commits are reviewed too.
8. **CI green on the final commit.** `main` is protected: pull requests only, required checks
   (`test (22)`, `test (24)`, `Rust result`, `Toolchain result`), linear history.
9. **Rebase-merge.** The branch is deleted automatically; the issue closes and moves to Done.

**Nothing is left behind:** before moving to the next milestone, every finding, doubt and offer from the
current one is closed, or filed.

## CI

| Workflow | Runs | Required check |
|----------|------|----------------|
| CI | The TypeScript prototype, the spec checker and the oracle | `test (22)`, `test (24)` |
| Rust | fmt, clippy, the conformance suites on Linux x64/arm64, macOS and Windows, MSRV, the WASM build | `Rust result` |
| Toolchain checks | The architecture's toolchain spikes on every platform | `Toolchain result` |

Rust and Toolchain checks run their jobs only when a PR touches what they check; their result job always reports.

## Commits

An imperative subject of at most 72 characters; a body saying what changed and why.
