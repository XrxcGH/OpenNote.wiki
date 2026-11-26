# Repository map

Where things live in the [OpenNote repository](https://github.com/XrxcGH/OpenNote), as of the `beta` branch for Beta 12. The `main` branch has the same layout, without the work that waits on `beta`.

## Top-level folders

```text
app/            The desktop app
  src/          The TypeScript and React interface
    core/       Interface-side models: ink, audio, page layout, and rules
    editor/     The typed notes editor: schema, Markdown, tables, and highlighting
    features/   One folder per feature (45 folders)
    services/   The notes and page service contracts, with Tauri and in-memory versions
    shell/      The window, panes, command bar, and title bar
    commands/   The command registry, key chords, and the dispatcher
    strings/    Every word the interface shows
    theme/      Theme code. tokens.css and tokens.ts are generated from brand/tokens.json
  src-tauri/    The Rust shell, built on Tauri 2, with Windows, macOS, and Linux settings
  scripts/      Build scripts: design tokens, version check, release files, and the update manifest
brand/          Design tokens, logo, app icon, and the social preview
checks/         The CHECKS quality gate
crates/         Rust libraries (see below)
docs/           Plans, specs, guides, and pictures (see below)
extensions/     The web clipper and the Outlook add-in
packaging/      Linux, MSIX, and packaging tests
spikes/         The Phase 1 experiments and their results
tests/          browser, crash, crosscheck, e2e, fixtures, hardware, mock-servers, nvda, perf, soak, and ui
.github/        Issue and pull request templates, and the CI and release workflows
```

The root also holds `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `LICENSE`, `package.json`, the Rust workspace `Cargo.toml`, and the lint and format settings.

## Rust crates

| Crate | What it holds |
|---|---|
| `core` | The document model, file format, storage, undo history, and search |
| `search` | The search index |
| `media` | Recording, Opus encoding, and playback |
| `interop` | Import and export of other apps' formats |
| `print` | Sends the PDF a page prints to into the system's printers |
| `intel` | On-device intelligence |
| `intel-engines` | The native engines for speech and translation |
| `llm-host` | The language model program, llama.cpp in a process of its own |
| `sync` | Optional end-to-end-encrypted sync over folders and WebDAV |
| `api` | The local API: a loopback listener with per-app grants, an access log, and webhooks |
| `cli` | The `opennote` command and the MCP server |
| `updater` | Checks for, verifies, and installs updates, and rolls back a version that fails to start |
| `crashreport` | Opt-in crash reports that never include note content |
| `diagnostics` | The self-check and the feedback file |
| `third_party` | Vendored third-party code (`metafile`) |

## The docs folder

| Folder or file | What it holds |
|---|---|
| `docs/help/` | Plain guides for using the app, one for each area |
| `docs/screens/` | Real screenshots of every major page, in light and dark. The list is `docs/tools/screens.json`. |
| `docs/FEATURE-LIST.md` | Every tool, action, and feature, one sentence each. Made from `FEATURES.md` by `npm run docs:features`. |
| `docs/FEATURES.md` | The feature specification, with what is built, untested, or waiting |
| `docs/DEVELOPMENT.md` | The phased plan, tests, and release gates |
| `docs/RESEARCH.md`, `docs/BRAND.md`, `docs/CHECKS.md`, `docs/HARDENING.md` | Research, the look and voice, the quality gate, and the hardening checks |
| `docs/RELEASING.md` | The maintainer guide for releases |
| `docs/adr/` | Architecture decision records |
| `docs/design/` | Screen wireframes and the generator that draws them |
| `docs/format/` | The note file format specification and tools |
| `docs/testing/` | Hand test checklists: the beta, palm rejection, and keyboard and screen reader |
| `docs/perf/`, `docs/releases/`, `docs/tools/` | Performance records, release sign-off files, and the docs generators |

## Generated files

- `app/src/theme/tokens.css` and `tokens.ts` are built from `brand/tokens.json` by `npm run tokens`. Never edit them by hand.
- `docs/FEATURE-LIST.md` is built by `npm run docs:features`.
- The wireframes in `docs/design/images/` are built by `npm run design`.
- `spikes/results/*.json` hold the numbers from each spike, with the machine they came from.

## Related pages

- [Developer guide](Developer-Guide)
- [Architecture overview](Architecture-Overview)
- [Development process](Development-Process)
