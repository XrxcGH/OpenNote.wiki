# Roadmap and status

OpenNote is built in phases. Each phase adds a small set of features and ends with an exit gate: tests and measurements that must pass before the next phase counts as done. The plan has no dates on purpose. The gates decide when to move on.

Beta 12 (0.1.0-beta.12) is the current test build, on `main` and `beta`, which point at the same commit. It adds Word-level text formatting, Excel-level tables, the in-app code studio, note formats v2, and hardening and fixes from several walk-throughs. Beta 12 was merged into `main` on 2026-11-26 through [PR #242](https://github.com/XrxcGH/OpenNote/pull/242). Beta builds are on the [Releases page](https://github.com/XrxcGH/OpenNote/releases), and they update themselves. See [Development updates](Development-Updates) and the older [Release notes for Beta 8](Release-Notes-Beta-8). A public beta opens in Phase 13, and version 1.0.0 ships in Phase 14.

## Phases

Phases 0 to 4 are done and merged. Phases 5 to 14 were built on the `beta` branch and merged into `main` on 2026-10-29 through [pull request #16](https://github.com/XrxcGH/OpenNote/pull/16). They are now in beta testing. Phases 13 and 14 also wait on the beta period and code signing.

| Phase | Name | What it delivers | Status |
|---|---|---|---|
| 0 | Foundation | A project that builds, tests, and ships: an empty window, quality checks, continuous integration, and a release workflow | Done |
| 1 | Spikes | Four experiments that answer the riskiest questions: ink speed, typing on a freeform page, PDF export, and audio capture | Done |
| 2 | App shell and navigation | Light and dark themes, the notebook tree, the command palette, settings, first-run setup, and the self-updater | Done (Oct 2, 2026, [PR #8](https://github.com/XrxcGH/OpenNote/pull/8)) |
| 3 | Document model and storage | The note file format, safe saves, crash recovery, undo, Trash, and page history | Done (Oct 2, 2026, [PR #9](https://github.com/XrxcGH/OpenNote/pull/9)) |
| 4 | Typed notes | Text boxes anywhere on a page, formatting, Markdown shortcuts, images, basic tables, and code blocks | Done (Oct 2, 2026, [PR #15](https://github.com/XrxcGH/OpenNote/pull/15)) |
| 5 | Ink | Pens, erasers, palm rejection, a lasso, and shape recognition | Built and in beta testing (Beta 12) |
| 6 | Page views and export | Infinite and paginated pages, paper backgrounds, printing, and PDF export that matches the screen | Built and in beta testing (Beta 12) |
| 7 | Smart tables and charts | Tables with formulas, sorting, and filters, plus charts made from them | Built and in beta testing (Beta 12) |
| 8 | Search and linking | Instant search, page links, backlinks, and tags | Built and in beta testing (Beta 12) |
| 9 | Audio recording | Recording with the microphone and system audio, and notes time-stamped to the sound | Built and in beta testing (Beta 12) |
| 10 | Math and study tools | Math blocks, a function grapher, flashcards, and quizzes | Built and in beta testing (Beta 12) |
| 11 | Import and export | Markdown, HTML, Word, and PDF export, and import from OneNote, Evernote, and Markdown folders | Built and in beta testing (Beta 12) |
| 12 | On-device intelligence | Text in images, handwriting recognition, and transcription that run on your PC | Built and in beta testing (Beta 12) |
| 13 | Hardening and beta | Fixes from soak and fuzz tests, an accessibility audit, translation files, and a public beta | Built, waiting on the beta period and code signing |
| 14 | Windows release | The release checklist, signed exes, and version 1.0.0 | Built, waiting on the beta period and code signing |

## Built since the phase plan

These were planned for after the Windows release. They are now built on the `beta` branch and wait for hand tests.

- [Sync](Sync): optional end-to-end-encrypted sync through a folder or a WebDAV server you already have.
- [macOS and Linux](macOS-and-Linux): a dmg and an AppImage.
- Flashcards and citations: see [Study tools](Productivity-and-Study-Tools).
- PDF annotation: highlight in a PDF and import a PDF as pages. See [Import and export](Import-and-Export).
- Speaker labels in a transcript. See [Audio recording](Audio-Recording).
- [Subject tool kits](Subject-Tool-Kits): thirteen kit windows plus eleven more windows for the sciences, statistics, economics, and the humanities. See the [Feature list](Feature-List).

## Still to come

- Android and iOS apps that use the compact layout.
- Real-time collaboration.

## Where to read more

- [Development updates](Development-Updates) lists what changed and when.
- [Development process](Development-Process) explains how phases, branches, and merges work.
- The [development plan](https://github.com/XrxcGH/OpenNote/blob/main/docs/DEVELOPMENT.md#5-phases) holds every phase's build list, tests, and exit gate.
- The [feature specification](https://github.com/XrxcGH/OpenNote/blob/main/docs/FEATURES.md) names the phase that builds each feature.
