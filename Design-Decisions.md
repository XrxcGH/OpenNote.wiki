# Design decisions

An architecture decision record (ADR) is a short document about one important choice. It records the problem, the options, what was chosen, and what follows from it. Anything hard to reverse gets an ADR before the code.

The full list, and the steps to add one, are in the [ADR index](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/README.md).

## Decisions so far

There are 42 decision records. The titles and statuses below are read from the files on the `beta` branch.

| ADR | Decision | Status |
|---|---|---|
| [0001](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0001-app-stack.md) | App stack | Accepted, pending the owner's camera check in [record 0004](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0004-ink-latency.md) |
| [0002](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0002-license.md) | License | Accepted |
| [0003](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0003-typescript-version.md) | TypeScript version | Accepted |
| [0004](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0004-ink-latency.md) | Ink latency | Accepted, pending the owner's camera check and budget review |
| [0005](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0005-freeform-text.md) | Text containers on a freeform page | Accepted, pending the owner's review of the typing budget |
| [0006](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0006-pdf-export.md) | PDF export | Accepted |
| [0007](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0007-audio-capture.md) | Audio capture | Accepted |
| [0008](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0008-note-file-format.md) | Note file format | Proposed |
| [0010](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0010-interface-components-and-state.md) | Interface components, state, and structure | Proposed |
| [0011](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0011-self-updater.md) | Self-updater and where the app lives | Proposed |
| [0012](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0012-window-frame-and-appearance.md) | Keep the native window frame for now | Accepted |
| [0013](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0013-settings-and-device-state.md) | Settings and device state storage | Proposed |
| [0014](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0014-notes-service-contract.md) | Notes service contract between the shell and storage | Proposed, to be accepted jointly by the Phase 2 and Phase 3 owners |
| [0015](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0015-app-lifecycle.md) | App lifecycle: single instance, start-up order, and exit handshake | Proposed |
| [0016](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0016-phase-2-test-stack.md) | Phase 2 test stack and CI gates | Proposed |
| [0017](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0017-custom-window-frame.md) | Custom window frame and title bar | Proposed, pending the manual checks below. The `shell.customFrame` and `window.snapLayouts` flags stay off until they pass. |
| [0020](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0020-typed-notes-editor.md) | The typed notes editor | Proposed. The 20-page note types within 16 ms on the Surface Laptop Studio 2 ([docs/perf/phase-4.md](https://github.com/XrxcGH/OpenNote/blob/beta/docs/perf/phase-4.md)); the reference laptop run, the outline, and the owner's approval remain |
| [0021](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0021-code-highlighting.md) | Code highlighting with lowlight, not CodeMirror 6 | Proposed, pending the owner's approval of the change to DEVELOPMENT.md section 2 |
| [0022](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0022-page-viewport.md) | The page viewport: native scrolling, app touch panning, and the camera | Proposed, pending spike S5 on real touch hardware. The typing and frame numbers are re-measured in [docs/perf/phase-4.md](https://github.com/XrxcGH/OpenNote/blob/beta/docs/perf/phase-4.md) |
| [0023](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0023-spell-check-and-read-aloud.md) | Spell check and read aloud through Windows services | Proposed. Spike S2 passed in Edge 154; spike S1 waits for a run with NVDA and Narrator |
| [0024](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0024-typed-notes-keyboard.md) | The keyboard model for typed notes | Proposed, pending the owner's confirmation of the OneNote set's editor keys |
| [0025](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0025-paste-and-images.md) | Paste, clipboard facts, and image import | Proposed, pending real captures for spike S4. Spike S3 is done: display-size renditions are not built (docs/perf/images.md) |
| [0026](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0026-text-box-layout.md) | Layout rules for text boxes and reading order | Proposed, pending the Phase 3 owner's agreement to P3-1 and P3-11 |
| [0027](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0027-palm-rejection.md) | Palm rejection by evidence, with managed touch and retractable ink | Accepted |
| [0030](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0030-connectors-and-sign-in.md) | Connector sign-in and token storage | Proposed, pending a sign-in with real client IDs for each service |
| [0035](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0035-share-as-a-file.md) | Share as a file is a ZIP of Markdown, optionally locked | Accepted |
| [0036](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0036-object-groups.md) | Object groups | Proposed |
| [0037](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0037-ink-layers.md) | Ink layers | Proposed |
| [0038](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0038-icloud-is-folder-based.md) | iCloud stays folder-based, with no iCloud sign-in | Accepted |
| [0040](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0040-pdf-in-the-webview.md) | PDF files are read by pdf.js in the webview | Proposed |
| [0041](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0041-stamped-entry-lock.md) | Stamped entry lock lives in the page view, and the core enforces it | Proposed |
| [0042](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0042-protected-sections.md) | Protected sections are sealed file by file, and open only in memory | Proposed |
| [0046](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0046-one-command-registry.md) | One command registry for the local API, the opennote command, and MCP | Accepted |
| [0047](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0047-typed-hashtags-become-tags.md) | Typed #words become page tags | Proposed |
| [0048](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0048-choice-columns.md) | Choice columns keep their options in the column schema and their values as plain text | Proposed |
| [0049](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0049-end-to-end-encrypted-sync.md) | Optional end-to-end-encrypted sync over storage people already have | Proposed |
| [0050](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0050-ai-tutor.md) | The tutor gives graded hints from what the person shows it, on this device unless they agree to more | Proposed |
| [0051](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0051-step-checking.md) | Check my work checks each step on the device, and says "I could not check this step" before "wrong" | Proposed |
| [0052](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0052-practice-exams.md) | Practice exams are made on the device, taken in a tool window, and saved as ordinary pages | Proposed |
| [0053](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0053-notes-app-import.md) | Import from Goodnotes, Notability, and Samsung Notes reads what the packages show, and the PDF export is the dependable route | Proposed |
| [0054](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0054-latex-export.md) | LaTeX export writes escaped text, checked math, and typeset code, and never compiles | Proposed |
| [0055](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0055-macos-and-linux.md) | macOS and Linux builds degrade feature by feature and say what they lack | Proposed |

ADR 0000 is the [template](https://github.com/XrxcGH/OpenNote/blob/beta/docs/adr/0000-template.md). The numbers skip some values, such as 0009. Decisions are proposed on the phase branches and listed here once they merge.

## Statuses

| Status | Meaning |
|---|---|
| Proposed | Written and open for discussion, but not yet binding |
| Accepted | Agreed, and the code should follow it |
| Superseded | Replaced by a later ADR, which the status line links to |

Accepted records aren't rewritten when plans change. A new ADR replaces the old one, and the old status changes to "Superseded by ADR NNNN". Numbers are never reused.

## Add a decision

1. Copy the template to a new file with the next free number.
2. Fill in each section. One or two pages is enough.
3. Set the status to Proposed, and open a pull request with the ADR and no code.
4. Before it merges, set the status to Accepted, and add it to the index.

See [Development process](Development-Process) and [Phase 1 spike results](Phase-1-Spike-Results), which covers ADRs 0004 to 0007.
