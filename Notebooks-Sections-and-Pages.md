# Notebooks, sections, and pages

OpenNote organizes notes the way OneNote does. Beta 7 has full notebook management, Trash with restore, undo, page history, and more. Everything except start-up is untested by hand, so check the [test checklist](Testing-the-beta) before you rely on a feature.

## How notes are organized

| Level | What it is |
|---|---|
| Notebook | A folder of related notes, such as a course or a project |
| Section | A group of pages inside a notebook |
| Section group | A folder of sections inside a notebook |
| Page | One note, where you write, draw, and record |

On disk, a notebook is a folder, each section is a subfolder, and each page is a folder of its own. You can open your notes in another app at any time.

## What you can do

| Feature | Status |
|---|---|
| Create, rename, reorder | Built. Create notebooks, sections, and pages. Rename and reorder by dragging. |
| Color sections and pages | Built. Color-code your notes. |
| Delete to Trash | Built. Trash restores items for 30 days, then deletes them. |
| Page history | Built. See old versions of a page and restore any one of them. |
| Undo and redo | Built. Works across text, ink, and all content. |
| Section groups | Built. Folders of sections inside a notebook. |
| Quick switcher | Built. Ctrl+O finds a page by name, recent pages first. |
| Navigation | Built. Arrow keys move around, Tab opens the next page in sequence. |
| Breadcrumbs and back/forward | Built. Navigate with breadcrumbs or back and forward buttons. |
| Scheduled backups | Built. Automatic backups run in the background. |
| Archive | Built. Mark notebooks or sections as finished. |

## Keeping notes safe

Saves are atomic. OpenNote writes a temporary file, flushes it to disk, and then renames it, so a crash can't leave half a page. Autosave runs one second after your last change. A small journal lets OpenNote recover after a crash. The goal is to lose at most 1 second of work if the app or the PC stops suddenly.

Every note file carries a version number. When a new OpenNote changes the format, tested migrations upgrade old files.

## Related pages

- [Search and links](Search-and-Links) for finding and connecting pages.
- [Import and export](Import-and-Export) for moving notes in and out.
- [Privacy and your data](Privacy-and-Your-Data) for where the folders live.
