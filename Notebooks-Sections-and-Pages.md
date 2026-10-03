# Notebooks, sections, and pages

OpenNote organizes notes the way OneNote does. Phase 2 shipped the tree with create, rename, reorder, and color. Phase 3 will add saving to disk and Trash restore.

## How notes are organized

| Level | What it is |
|---|---|
| Notebook | A folder of related notes, such as a course or a project |
| Section | A group of pages inside a notebook |
| Page | One note, where you write, draw, and record |

On disk, a notebook is a folder, each section is a subfolder, and each page is a folder of its own. You can open your notes in another app at any time.

## What you can do now

- **Create** notebooks, sections, and pages
- **Rename** them
- **Reorder** them by dragging
- **Color** sections and pages
- **Delete** to Trash (restore comes in Phase 3)
- **Navigate** with the keyboard: arrow keys move around, Enter opens a page

## What's coming

- Safe saves and crash recovery (Phase 3)
- Trash with restore (Phase 3)
- Page history and version comparison (Phase 3 and 4)
- Undo and redo (Phase 3)
- Subpages and section groups (Phase 2)
- Quick switcher to find pages (Phase 2)
- Breadcrumb navigation (Phase 2)
- Back and forward between visited pages (Phase 2)
- Scheduled backups (Phase 3)
- Archive for finished items (Phase 8)

## Keeping notes safe

Saves are atomic. OpenNote writes a temporary file, flushes it to disk, and then renames it, so a crash can't leave half a page. Autosave runs one second after your last change. A small journal lets OpenNote recover after a crash. The goal is to lose at most 1 second of work if the app or the PC stops suddenly.

Every note file carries a version number. When a new OpenNote changes the format, tested migrations upgrade old files.

## Related pages

- [Search and links](Search-and-Links) for finding and connecting pages.
- [Import and export](Import-and-Export) for moving notes in and out.
- [Privacy and your data](Privacy-and-Your-Data) for where the folders live.
