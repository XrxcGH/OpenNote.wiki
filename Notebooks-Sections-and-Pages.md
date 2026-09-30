# Notebooks, sections, and pages

Status: planned. The notebook tree is built in Phase 2, and saving notes to disk in Phase 3. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

## How notes are organized

OpenNote uses the structure that OneNote users know.

| Level | What it is |
|---|---|
| Notebook | A folder of related notes, such as a course or a project |
| Section | A group of pages inside a notebook |
| Page | One note, where you write, draw, and record |

On disk, a notebook is a folder, each section is a subfolder, and each page is a folder of its own. Each page holds its content, an `assets` folder for images, PDFs, and audio, and a readable `page.md` copy. You can open your notes in another app at any time.

## Planned features

| Feature | What it does | Phase |
|---|---|---|
| Notebook tree | Create, rename, reorder, color, and delete notebooks, sections, and pages | 2 |
| Delete to Trash | Deleted items wait in Trash for 30 days and can be restored | 2, with restore in 3 |
| Subpages and section groups | Pages can sit under a parent page, 2 levels deep. Sections can be gathered into groups that nest. | 2 |
| Back and forward | Alt+Left and Alt+Right step through pages you visited, back to the same scroll position | 2 |
| Breadcrumb | Shows the notebook, section, and page above the page. "Reveal in tree" selects the open page. | 2 |
| Quick switcher | Ctrl+O finds a page by name, recent pages first | 2 |
| Select several pages | Ctrl-click or Shift-click pages, then move, copy, color, or delete them together. One undo reverses it. | 2 |
| Dock to a screen edge | Docks OpenNote as a narrow column beside a lecture, a document, or a browser | 2 |
| Pin, sort, and duplicate | Work on sections and pages | Not set yet |
| Tabs and windows | Open several pages side by side in tabs or windows | Not set yet |
| Page history | Keeps saved versions of a page. Phase 4 adds a comparison of any two versions. | 3 and 4 |
| Scheduled backups | Copies notebooks to a folder you choose, from hourly to weekly | 3 |
| Edits from other apps | Reloads pages that other programs change, and never overwrites those changes silently | 3 |
| Open a notebook from any folder | "Open folder" opens a notebook on another drive, a USB stick, or a network share, in place, with no copy | 3 |
| Check notebook | Scans for damaged files, missing images, and broken links, and offers a repair for each | 3 |
| Notes in OneDrive or Dropbox | Explains what that means, and offers "Always keep on this device" | 3 |
| Page gallery | Shows a thumbnail of every page in a section | 6 |
| Archive | Hides finished items without deleting them | 8 |
| Home page | A start page with recent pages, pinned pages, today's note, and saved searches | 8 |
| Shortcuts | Create a Windows shortcut that opens a page, section, or notebook | 8 |

## Keeping notes safe

Saves are atomic. OpenNote writes a temporary file, flushes it to disk, and then renames it, so a crash can't leave half a page. Autosave runs one second after your last change. A small journal lets OpenNote recover after a crash. The goal is to lose at most 1 second of work if the app or the PC stops suddenly.

Every note file carries a version number. When a new OpenNote changes the format, tested migrations upgrade old files, after saving a backup.

The format will be published in the repository, so other tools can read it. See [Architecture overview](Architecture-Overview) for the layout.

## Related pages

- [Search and links](Search-and-Links) for finding and connecting pages.
- [Import and export](Import-and-Export) for moving notes in and out.
- [Privacy and your data](Privacy-and-Your-Data) for where the folders live.
