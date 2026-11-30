# Development updates

News about OpenNote, newest first. These entries are written for people who will use the app. The plan behind them is in [Roadmap and status](Roadmap-and-Status). Developers can find the details in [Phase 1 spike results](Phase-1-Spike-Results).

## Nov 29, 2026: Fifth round of walk-through fixes

Fixes from the fifth walk-through round.

- A pasted file attachment no longer lands on top of an audio recording block.
- Deleting a recovered recording also deletes its audio files.
- The focus ring on Settings headings is no longer clipped.
- The Properties pill no longer crosses the title bar in the Notebooks list.
- The notice for a damaged privacy settings file names the privacy.json file.

## Nov 29, 2026: Fourth round of walk-through fixes

The fourth round of fixes is now in beta. It covers ink, storage, page blocks, search, and the shell.

- Ink: a page that is wider than the window pans sideways. Draw tab tools and options have tooltips. Pen swatches show their colors in high contrast mode.
- Storage: Restore from page history keeps a copy of the damaged file. A page whose notes folder is missing offers "Choose a notes folder". Backup failures say why.
- Privacy: a damaged privacy file turns Work offline on. Background network traffic from the browser engine is off in every window.
- Shell: the window menu opens without freezing other windows. Settings fit narrow windows and large text. A clear message shows when the profile path is too long.
- Blocks: table column edges stay on their borders after a drag. Pasted HTML no longer trips the content security policy. Missing images and recordings show "File missing".
- Search: results no longer overlap. Long lists show "Show more results". Undo in the title bar also undoes armed changes.
- Tools: the calculator reads decimal commas. Dates follow the app language.

Some fixes were not checked by hand in the built app yet.

## Nov 26, 2026: Beta 12 is merged into main

Beta 12 (0.1.0-beta.12) was merged from `beta` into `main` on 2026-11-26 through [PR #242](https://github.com/XrxcGH/OpenNote/pull/242). The merge commit is 9f9e1729fc6c8c2907642f9686175e48932deddd. The `beta` branch stays and points at the same commit. This is a plain merge, not a release. No version tag or release exists yet. A release needs the maintainer's tag and the signing setup.

A test exe was built from that commit and delivered to a folder named OpenNote-Beta12. It is unsigned.

Still to test by hand: a real stylus and palm rejection, microphone speech, printing, native file dialogs, Windows Hello, connector sign-in, and the real clipboard.

What is in it:

- Text: Word-level formatting for typed notes.
- Tables: Excel-level tables with formulas, number formats, validation, conditional formats, and Excel export.
- Code: the in-app code studio with a project editor, runtimes, and completions.
- Files: note formats v2, with older notes still opening.
- Hardening: about 190 bugs fixed after four real-app walk-throughs. All feature lanes except one are merged.

Still to test by hand: a real stylus and palm rejection, microphone speech and transcription, printing, native file dialogs, Windows Hello, connector sign-in, and the real clipboard. The built exe is not delivered yet. The delivered folder name will be added here once it exists.

## Nov 25, 2026: Third round of walk-through fixes

The third round of fixes is now in beta. It covers ink, the shell, tools, and code.

- Ink: an outside edit to a saved page is offered as a reload. An edit with unsaved changes is kept as a conflict copy.
- Save notices: a page that cannot save says why, with a Retry button.
- Shell: settings fit narrow windows and large text. Long folder paths wrap.
- Tools: the calculator reads degrees and shows pair statistics. Imported spreadsheets keep alignment and dates.
- Code: completions cover console members. Missing packs show a clear prompt.

Some fixes were not checked by hand in the built app yet.

## Nov 24, 2026: Second round of walk-through fixes

The second round of fixes is now in beta. It covers ink, saving, the shell, tools, code, and math.

- Ink: the Shapes menu opens next to its button. Ink no longer draws when you tap a toolbar or menu. Ink stays on its table cell as rows move. Lasso selections can rotate 90 degrees, and Ctrl+C and Ctrl+V copy ink.
- Saving: an outside edit that keeps the same revision is kept as a conflict copy, not overwritten. A damaged page opens again from its newest saved version. A page that is not saving says why.
- Notes folder: notebooks in a missing folder show as missing. Notebooks that a sync brings in show up without a restart.
- Audio: removing a recording part clears its undo, so saves no longer fail. Flags follow the track timeline.
- Shell: settings and forms fit narrow windows. Search keeps your place. Open tabs come back at start. Settings only show features that are on.
- Tools: the calculator reads degrees and shows statistics for pairs. Imported spreadsheets keep alignment and dates. Exported spreadsheets write dates and percents as typed values.
- Code and math: code studio gets completions. A line such as x=-4, x=1 reads as two answers. Code cells report failed runs after the time limit.

Some reports were not reproduced. Some fixes were not checked by hand in the built app yet.

## Nov 24, 2026: Fixes from the walk-through

A full walk of the beta found bugs in every area. Fixes for the most visible ones are now in beta.

- Writing: a typed tag with an escaped hash renames correctly. Ctrl+E is one undo step, and redo keeps its place after undo. Typing near the right edge of the page keeps the caret box on the page. The reading font has a real italic.
- Tables: new tables use the current sheet format. Formula results select the cell on one click. Double-click and F2 still edit.
- Code studio: the language change renames the main file. Scripts can use timers and `console.table`. Code cells show the time limit from Settings and a clear message when a pack is missing.
- Audio: trim silence keeps quiet speech in a noisy room. A split takes one undo, not three.
- Sync and packs: two profiles of one user keep their own device keys. The page can load Pyodide from its pack.
- Layout and touch: many targets are at least the touch size. Focus rings and the ruler handles are no longer clipped. Toasts no longer cover a focused line in the transcript.
- Tools: the fluid heat tool reads two-number lines. The fields in the signal tools accept several lines. The step check reads more clearly.

Some reports were not reproduced, and some fixes were not measured in the built app. Those are listed in the lane notes, not here. Nobody has tried these fixes by hand in the built app yet.

## Nov 23, 2026: Spreadsheet editing in tables

Tables get a fill handle, row and column fit, border drawing, a Format Cells dialog (Ctrl+1), named cell styles, and a format painter. Copy and paste keep formats and formulas from Excel and Google Sheets. Excel export keeps formulas, styles, and layout. Tables with more than 2,000 rows draw only the rows on screen. The details are in [Tables and charts](Tables-and-Charts#spreadsheet-editing).

Nobody has tried the new tools by hand in the built app yet.

## Nov 23, 2026: Code fixes, a tests panel, and code cell upgrades

Code cells get quick fixes and short explanations for common errors. Press Ctrl+. on a line with a problem. The details are in [Code cells](Code-Cells#quick-fixes-and-explanations).

A Tests panel finds the tests in your code and runs them one at a time, all, or only the failed ones. It works for Python, JavaScript, TypeScript, C, and C++. See [Code cells](Code-Cells#tests-panel).

Code cells can open in the code studio as a project. See [Code cells](Code-Cells#open-a-code-cell-in-the-code-studio).

The Find bar can search by bold and italic formatting. See [Text formatting](Text-Formatting#find-with-format).

Nobody has tried the new tools by hand in the built app yet.

## Nov 22, 2026: Finance functions, C and C++, and the code studio window

Tables get 55 financial functions, from PV and PMT to bonds, depreciation, and Treasury bills. They load when first used, so the start-up time does not change. The list is in [Tables and charts](Tables-and-Charts).

Code cells run C17 and C++20 programs. Compile steps and errors show in the console and on the line. The C++ build has no exceptions. The details are in [Code cells](Code-Cells).

The code studio is a tool window with a project tree, a console, a problems list, and settings. It can pop out into its own window. Nobody has tried the new tools by hand in the built app yet.

## Nov 14, 2026: Code studio runtimes, comments, and suggestions

Code cells get more engines. Quick Python is MicroPython. Full Python is CPython 3.14 from the app's pack. JavaScript and TypeScript run in QuickJS, with modules inside the project folder. Each run stays in its own sandbox with no network. Code cells also get error marks as you type, completion without a model, and ghost text. The full list is in [Code cells](Code-Cells).

Text gets comments, suggestions, and markup views. They are behind the Review flag, which is still off. The steps are in [Text formatting](Text-Formatting).

The train merge is [PR #210](https://github.com/XrxcGH/OpenNote/pull/210). The new engines and review tools are checked by automated tests. Nobody has tried them by hand in the built app yet.

## Nov 14, 2026: Word-level text tools

Text editing now has the common Word tools: a Home tab with font, paragraph, style, and find groups; a Format pane with every text and paragraph field; language and spelling per range; a ruler with indent and tab markers; and right-to-left paragraphs. The Format pane, language, and ruler are behind flags that are still off. The full list is in [Text formatting](Text-Formatting).

## Nov 1, 2026: Beta 8 and real pictures

Beta 8 is beta 7 plus the finish-all lanes, the title bar and Saved fixes, and a dark theme that is a neutral gray. The full list is in [Release notes for Beta 8](Release-Notes-Beta-8).

- Saved: the title bar says Saved only after an edit is written, and says Saving until then ([PR #106](https://github.com/XrxcGH/OpenNote/pull/106)).
- Title bar: one title bar shows, because the native Windows frame is hidden ([PR #107](https://github.com/XrxcGH/OpenNote/pull/107)).
- Saved gap: the Saved status no longer sits far from its neighbors, because empty title bar items take no space ([PR #112](https://github.com/XrxcGH/OpenNote/pull/112)).
- Tool windows: the bottom corners of floating tool windows are rounded like the top ones ([PR #113](https://github.com/XrxcGH/OpenNote/pull/113)).
- Code cells: a cell that recurses too deeply reports a stack overflow ([PR #110](https://github.com/XrxcGH/OpenNote/pull/110)).
- Nightly workflow: the nightly checks run again, because the workflow file is valid ([PR #111](https://github.com/XrxcGH/OpenNote/pull/111)).
- Dark theme: surfaces, text, and borders are a neutral charcoal gray, not brown ([PR #109](https://github.com/XrxcGH/OpenNote/pull/109)).
- American English is the default for spelling, the dictionary, read aloud, and recognition. Setup has a Language and spelling step.
- The Mac and Linux builds are closer to Windows. Tool windows no longer cover each other.
- Documentation: every major page has a real screenshot in both themes, the wiki has a [Feature list](Feature-List) and a [Screens](Screens) page, and each tool family has its own page.

Use [Testing the beta](Testing-the-beta), which has a Beta 8 section at the end.

## Oct 31, 2026: Beta 7 is merged into main

[PR #101](https://github.com/XrxcGH/OpenNote/pull/101) merges the beta branch into main with a merge commit. Beta 7 (version 0.1.0-beta.7) is now the build on main. It brings together the Beta 6 fixes, the ink fixes, the layout fixes, the study tools, and the engineering and subject tool kits.

What is in it:

- Ink: ink that has been saved survives a forced close. After a crash, start-up waits briefly so that ink in the journal shows on the page. Shapes are smoother.
- Layout: fixes for overlap and clipping that a layout audit found. Tool panels stay inside the window, and a wide floating text box no longer adds a second vertical scroll bar.
- Handwriting: the toast that says handwriting reading is off no longer shows while handwriting is on.
- Tool kits: ten engineering kits and fourteen subject kits, each in one window with a tab per tool. They are on in Beta builds and off in Stable. Read [Engineering tools](Engineering-Tools) for the list.
- Study tools: the study checks, tutor, practice exams, imports, LaTeX export, and sync from the entries below are in this build too.

How it was checked: each lane passed its own checks before it merged into beta. PR #101 ran the full checks on the combined branch, and all 27 passed before the merge. Agents then ran the Beta 7 exe on a throwaway profile. They checked ink after forced closes (11 of 11 trials kept the stroke), the tool panels, and the handwriting toast. They opened ten tool kits and checked some answers by hand. The pen tests used simulated input, not real pen hardware. Nobody has tried Beta 7 by hand yet.

Still open:

- Some menus clip their text: the Civil tool menu and the Thermodynamics "Known properties" menu. A hint line in the Civil kit touches its text box border, and the Thermodynamics tab strip shows "Combustion" twice.
- Carried over from Beta 6 and not rechecked in Beta 7: the Symbols panel in the three-panel layout runs past the left edge, and in tablet mode a new text box can appear over the page title.
- Hand testing, including with real pen hardware, is still to do.

Use the [test checklist](Testing-the-beta) to try it. It has a Beta 7 section at the end.

## Oct 31, 2026: Fourteen more subject kits land in beta

[PR #100](https://github.com/XrxcGH/OpenNote/pull/100) adds fourteen subject kits to beta. They cover economics, statistics, biology, physics, signals, earth science, humanities, reasoning, and music. Read [Engineering tools](Engineering-Tools) for the list. Agents checked each kit, but nobody has tried it by hand yet.

## Oct 31, 2026: Study checks, tutor, exams, and imports land in beta

The seven held lanes are merged into beta through [PR #91](https://github.com/XrxcGH/OpenNote/pull/91). Each one is off or on by its own setting, and most of them were checked only by agents.

- Check my work: select typed or ink lines of working, and OpenNote checks each step. Read [Math and study tools](Math-and-Study-Tools).
- AI tutor: an opt-in helper that gives hints in four steps, then the full solution. It does not give the answer at once.
- Practice exams: build a timed exam from a page, a section, or a notebook. Answers can be typed or written.
- Import from Goodnotes, Notability, and Samsung Notes. See [Import and export](Import-and-Export).
- LaTeX export from the Export dialog. Each export is checked by a real TeX engine in CI.
- Optional end-to-end-encrypted sync, in Settings > Sync. It is off until you set it up. See [Where your notes are stored](Note-Storage-and-Safety).
- macOS and Linux builds are in the beta branch. Nobody has run them by hand yet.

## Oct 29, 2026: Engineering tools land in beta

Many engineering and math tools are now in the beta build. Each subject is one window with a tab per tool. Open them from Ctrl+K, or by typing the tool's name. The subjects are mathematics, circuits and energy, fluids and heat transfer, solid mechanics, aerospace, chemistry and materials, thermodynamics, mechanisms and dynamics, dynamics and control, and drafting and design. Each tool shows its steps and can insert its answer into a page. Read the [engineering tools](Engineering-Tools) page for the list. Every tool is built and checked by agents, but nobody has tried it by hand yet.

## Oct 29, 2026: Beta 6 is merged into main

[PR #16](https://github.com/XrxcGH/OpenNote/pull/16) is merged into main, and the beta branch now matches it. Beta 6 (version 0.1.0-beta.6) is the build for testing. Use the [test checklist](Testing-the-beta) to try each part.

What is new since beta 4, in brief:

- Ink: fast circles and sharp turns draw round. Shapes snap after a short hold, and Alt snaps while you drag. Replay ink has a timeline bar with speeds from 0.5x to 4x.
- Pens and objects: a pen library with fountain, brush, calligraphy, dashed, and dotted pens. Object groups (Ctrl+G), ink layers, and links on handwriting.
- Windows: tool windows open side by side, remember their place and size, and can dock to the left or right edge of the page.
- Import and export: Word list styles, Markdown math, and OneNote files import better. Export shows what is on the page. "Update the copy" moves the old file to the Recycle Bin first.
- Study tools: `$x$` turns into math as you type. Inline `Q :: A` and `{{blank}}` cards are listed. The focus timer shows the time left. The dictionary is an optional download, checked against a SHA-256 hash.
- Printing: a print job goes only to the printer you choose.
- Safety: only document, picture, audio, video, and archive attachments open. A file dropped on the window cannot send it to another page.
- Quick capture is off until you turn it on in Settings, where you can pick its shortcut.

Still open: the Symbols panel in the three-panel layout runs past the left edge and covers the notebook and pages panes. A toast about handwriting being off keeps showing while Settings says it is on.

## Oct 24, 2026: Beta 6 fixes the owner's bug reports

Beta 6 (version 0.1.0-beta.6) fixes the bugs the owner reported in beta 4. The build was [PR #16](https://github.com/XrxcGH/OpenNote/pull/16), merged into main on Oct 29, 2026. Check the Releases page for the Beta 6 download.

The fixes, in brief:

- The window no longer scrolls as a whole. Only the setup steps and the page area scroll.
- Popups fit on screen. The microphone list in the options popup is fully visible, and the lasso options box opens above or below the selection when it would be cut off.
- Scrollbars on page boxes are no longer clipped.
- Replay ink opens a bar with Play, Pause, a timeline slider, and speeds from 0.5x to 4x.
- Fast circles and sharp turns draw round and smooth.
- Moving a drawn object no longer moves the window.
- Convert to text and the other lasso buttons respond.
- Undo and Redo buttons sit in the title bar.
- Shape recognition snaps a rectangle, circle, triangle, or arrow after a short hold at the end of a stroke.
- Text boxes work by touch in tablet mode: tap to select, delete with a button, and drag with a grip.

Each of the eleven fixes was checked on the built exe at 1280 by 800 and 2560 by 1600 pixels, with handwriting recognition switched on. The checks used simulated pen and touch input and screenshots. They did not use real pen hardware, so hand testing with a Surface Pen is still to do.

Still open: the Symbols panel in the three-panel layout runs past the left edge and covers the notebook and pages panes. A toast about handwriting being off keeps showing while Settings says it is on. In tablet mode, a new text box can appear over the page title.

## Oct 3, 2026: Wiki updated for beta 4

The OpenNote wiki is now updated to match beta 4. Every user guide page reflects what is built and tested, and a new Settings and Connectors page explains the six sign-in services that ship with the beta. The Home page points to the [test checklist](Testing-the-beta), Getting started notes that new pages have no date line, and Installing and updating clarifies that the beta exe is unsigned and has no self-update. The developer guide mentions the beta branch and shared build folder.

## Oct 3, 2026: Beta 4 brings all phases into one Windows build

Beta 4 (version 0.1.0-beta.4) integrates every feature built so far into one test build. Phases 2 through 4 are merged from main, and Phases 5 through 12 have been wired into the app for beta testing. This build carries everything except release signing (Phase 14) and the final hardening pass (Phase 13).

The build includes 142 of 168 planned quality-of-life features, plus 11 smaller lanes and a new Connectors settings page. Only start-up was tested by agents; everything else is for hand testing. A [test checklist](Testing-the-beta) guides people through each phase's features and known issues.

The three requests from the owner are in this build: new pages now show only the title and a gray "Changed ..." subtitle with no separate date box; text on lined paper sits on the rules with no rules cutting through text boxes; and the page area shrinks and grows with the window without leaving dead space to scroll into.

Beta 4 is available as `OpenNote_Windows64.exe` (version 0.1.0-beta.4, unsigned). See the [test checklist](Testing-the-beta) for setup and results. The build is [PR #16](https://github.com/XrxcGH/OpenNote/pull/16), not yet merged.

## Oct 2, 2026: Phase 3 ships—document model and storage

Phase 3 merged into main today as [pull request #9](https://github.com/XrxcGH/OpenNote/pull/9). The app now has a solid foundation for keeping your notes safe. Here's what's inside.

Your notes are plain files in a folder on your computer. One folder holds a notebook, subfolders hold sections, and each page lives in its own folder with a `page.json` that stores everything, plus a readable `page.md` copy, and an `assets/` folder for images and audio. The specification lives in `docs/format/` on GitHub and is complete enough for another program to read your notebooks.

Every save is atomic: the app writes to a temporary file, flushes it to disk, then renames it in place. A crash while saving can't damage a page. If the app stops unexpectedly, a small write-ahead journal records what happened, and the next time you open your notebook, the journal replays your work. The kill-harness test crashed the core 1,000 times while saving—with seeds triggering fails at random moments, just after a save step, and at armed fail points—and never lost or damaged a page.

Undo and redo work across text, ink, and every kind of content. Deleted pages and notebooks go to Trash, where they wait 30 days before being removed. Old versions of each page are kept in history and can be restored whole or by block. External edits are detected: if another program changes a file while your page is open, the app brings those changes in safely. Cloud folders like OneDrive and Dropbox are detected and handled so they can't corrupt a notebook. Scheduled backups run in the background, keeping sets under a retention rule.

The pre-merge review found eight issues, all fixed before the merge. Recovery meets its time gate on a quiet machine and within 97 ms on average. The app passes all property-based, fuzz, and crash-safety tests on the reference architecture.

Next comes Phase 4: the typed notes editor. While that work finishes, the cores for every later phase are being built in parallel—table engines, search indexes, ink rendering, audio recording, math parsing, import tools, and on-device intelligence—so phases can wire together quickly once the wiring layer is in place.

## Oct 2, 2026: Phase 2 ships—app shell and navigation

Phase 2 merged into main today as [pull request #8](https://github.com/XrxcGH/OpenNote/pull/8). The app now has a responsive three-pane layout (notebook tree, page content, details), light and dark themes that match Windows, a command palette and shortcut reference, first-run setup, the self-updater, and keyboard navigation throughout. All E2E keyboard tests pass, accessibility checks pass, and start-up meets the performance budget.

The pre-merge review found five issues that the team fixed: one prevented people from closing the app when notes couldn't be saved; another was seeding unwanted sample notebooks and claiming unsaved notes were saved; a third fixed deleting the old exe after moving the app; the fourth refused network and device paths for notes folders; and the fifth pinned the updater to GitHub rather than risking third-party hosts.

Phase 3 will bring the note file format, safe saves, crash recovery, undo, Trash restore, and page history. That work is in review and will merge as the next pull request.

## Sep 30, 2026: Phases 2 to 14 move forward in parallel

With Phases 0 and 1 done, work on the later phases has started on separate branches, so several parts of the app grow at once. None of it is released yet, and each phase merges into the main branch only when it passes its exit gate.

Early work so far:

| Phase | Early work |
|---|---|
| 2 | The app's front-end skeleton, themes that apply before the window shows, the notebook tree with drag and drop, a Trash view, the command palette, and the update notice |
| 3 | The note file format specification, and the test tools for safe saves and crash recovery |
| 4 to 6 | The text editor libraries, the pen core (stroke shaping, pressure curves, erasers, and a lasso), and the paper backgrounds and page layout |
| 7 and 8 | A table and formula engine, sorting and filters, and a rebuildable search index with saved searches, backlinks, and tags |
| 9 and 10 | Recording the microphone and system audio to small files, recovery after a crash, and the math parser and grapher curves |
| 11 and 12 | Export to Markdown, HTML, and Word, text in images, handwriting recognition, and a transcription queue, all tested so they can't reach the network |
| 13 and 14 | Crash reports that you choose to send, a nightly test workflow, and release checks |

A timers core for the planned timer tools is also under way.

## Sep 30, 2026: Phase 1 results, the four spikes

Phase 1 ran four throwaway experiments. Each one asked a risky question before real code depended on the answer. All four are now answered and recorded as decisions.

| Question | The answer in plain words |
|---|---|
| Is pen ink fast enough in the web engine OpenNote uses? | Close. On a fast 120 Hz screen, ink appeared about 14 ms after the pen moved, which is about one frame behind a plain Windows window. The team keeps the plan and will try two fixes in Phase 5. A check with a real Surface Pen and a Wacom tablet, filmed in slow motion, is still to do. |
| Can typing stay fast on a freeform page with several text boxes, zoom, and ink? | Yes, with three rules. Long notes need their paragraphs drawn separately, and ink must be drawn in cached tiles. Drawing a key press takes under 16 ms. The screen adds another 9 to 14 ms before you see it. |
| Does a PDF match the page on screen? | Yes, to within 1 pixel at the screen's own detail, once two layout rules are followed. Ink stays as sharp vector shapes. Long exports run in a hidden window, so typing never stalls. |
| Can OpenNote record the microphone and system audio together? | Yes. The two sounds are kept as separate tracks, lined up by one clock. Three hours of one track takes about 44 MB. Windows sends no system audio during silence, so OpenNote fills those gaps. |

Two checks still need a person with real hardware: the pen camera check, and the audio tests with headsets and a three-hour recording. The decision records cover [ink latency](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/0004-ink-latency.md), [text on a freeform page](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/0005-freeform-text.md), [PDF export](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/0006-pdf-export.md), and [audio capture](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/0007-audio-capture.md).

## Sep 30, 2026: Release files get clear names

Pull request 3 settled what a release contains. Each release will carry one exe for each kind of Windows PC, named so that you can pick the right one.

| File | For |
|---|---|
| `OpenNote_Windows64.exe` | 64-bit Windows, on most PCs |
| `OpenNote_Windows32.exe` | 32-bit Windows |
| `OpenNote_WindowsARM64.exe` | PCs with Arm processors, such as Snapdragon laptops |

Each exe has a signature file beside it. The release also holds a small manifest, `latest.json`, which the app reads to find updates. You never need to download those two by hand. Later macOS and Linux builds will follow the same pattern, as `OpenNote_macOS.dmg` and `OpenNote_Linux.AppImage`.

The release workflow builds all three exes and stops if any one fails or is unsigned, so a release never goes out half done. See [Installing and updating](Installing-and-Updating).

## Sep 30, 2026: Phase 0, the foundation, is done

Phase 0 built the base that every later phase relies on. It has no features for note-takers yet.

- An empty OpenNote window that opens with one command and uses the brand colors and fonts.
- Automatic checks on every change: formatting, linting, type checks, tests, and a build on Windows.
- A quality gate called CHECKS that reviews writing, code, and design tokens.
- A release workflow that builds the Windows exes and publishes them when a maintainer pushes a version tag.
- Templates for issues and pull requests, a code of conduct, and a record format for big decisions.
- The license: Apache 2.0, so anyone can use, change, and share OpenNote for free.

## Sep 30, 2026: The plan

The first pull request added the planning documents: research on popular note apps, the development plan, the brand and interface guide, the feature specification, wireframes of each screen, and CHECKS. Read them in the [repository](https://github.com/XrxcGH/OpenNote/blob/main/docs/DEVELOPMENT.md).
