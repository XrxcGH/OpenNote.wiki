# Notebooks, sections, and pages

OpenNote organizes notes the way OneNote does. Notebooks hold sections, sections hold pages, and the window has panes, tabs, and a title bar to move between them. See [The title bar and workspace](Title-Bar-and-Workspace) for the window.

![The workspace in the dark theme, with the notebooks pane, the pages pane, and a page](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/workspace-dark.png)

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
| Delete to Trash | Built. Deleted items wait in Trash until you restore them or delete them for good. |
| Page history | Built. See old versions of a page and restore any one of them. |
| Undo and redo | Built. Works across text, ink, and all content. |
| Section groups | Built. Folders of sections inside a notebook. |
| Quick switcher | Built. Ctrl+O finds a page by name, recent pages first. |
| Navigation | Built. Arrow keys move around, Tab opens the next page in sequence. |
| Breadcrumbs and back/forward | Built. Navigate with breadcrumbs or back and forward buttons. |
| Scheduled backups | Built. Automatic backups run in the background. |
| Archive | Built. Mark notebooks or sections as finished. |
| Page tabs | Built. Ctrl+Enter opens a page in a new tab. See [The title bar and workspace](Title-Bar-and-Workspace). |
| Daily notes | Built. Press Ctrl+K and choose Daily note to open today's page. See [Search and links](Search-and-Links). |
| Collections | Built. A live collection shows pages as a list, table, board, calendar, or gallery and updates as your notes change. See [Search and links](Search-and-Links). |
| Trash | Built. See [Note storage and safety](Note-Storage-and-Safety). |

## Keeping notes safe

Saves are atomic. OpenNote writes a temporary file, flushes it to disk, and then renames it, so a crash can't leave half a page. Autosave runs one second after your last change. A small journal lets OpenNote recover after a crash. The goal is to lose at most 1 second of work if the app or the PC stops suddenly.

Every note file carries a version number. When a new OpenNote changes the format, tested migrations upgrade old files.

## Related pages

- [Search and links](Search-and-Links) for finding and connecting pages.
- [Import and export](Import-and-Export) for moving notes in and out.
- [Note storage and safety](Note-Storage-and-Safety) for where the folders live.
- [Sync](Sync) for keeping notebooks the same on several devices.
