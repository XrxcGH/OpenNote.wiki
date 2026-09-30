# Search and links

Status: planned for Phase 8. Early work on the search index, links, and tags has started, and a quick switcher is planned earlier, in Phase 2. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

## Search

Search runs on your PC and is planned to update within 100 ms as you type, across 10,000 pages. It uses an index that OpenNote builds in the background after each save. The index is only a cache. You can delete it, and OpenNote rebuilds it from your notes.

| Feature | What it does | Phase |
|---|---|---|
| Instant search | Finds typed text, handwriting that has been recognized, transcripts, and commands | 8 |
| Filters | Narrow by notebook, tag, date, and type | 8 |
| Saved searches | Keep a search under a name | 8 |
| Advanced search | "Exact phrases", AND, OR, NOT, and a minus sign. Operators such as `tag:`, `in:`, `type:`, `before:`, and `after:`. A regular expression mode. | 8 |
| Command palette | Ctrl+K opens one box for search and every command | 2, complete in 8 |
| Quick switcher | Ctrl+O finds a page by name, recent pages first | 2 |
| Find and replace | Works on one page or a whole notebook | Not set yet |

Locked sections stay out of results while they are locked.

## Links

| Feature | What it does | Phase |
|---|---|---|
| Page links | Type `[[` for autocomplete and link to another page | 8 |
| Backlinks | Every page lists the pages that link to it | 8 |
| Renames | Renaming or moving a page updates every link to it | 8 |
| Links to paragraphs | "Copy link" works on any page, heading, or paragraph. Links also open OpenNote from Outlook, Word, Teams, or a browser. | 8 |
| Page embeds | Type `![[` to show a page, heading, or paragraph live inside another page | 8 |
| Graph view | Shows pages as dots and links as lines, with a Connections list for keyboard and screen reader use | 8 |
| Canvas of cards | An open board of cards joined by labeled arrows, in the open JSON Canvas format | 8 |

## Tags and properties

| Feature | What it does | Phase |
|---|---|---|
| Nested tags | Organize tags in a tree | 8 |
| Line tags | Ctrl+1 to Ctrl+9 tag a paragraph as To do, Important, Question, Idea, or a custom tag | 8 |
| Tag summary | A Tags pane collects tagged lines and open checkboxes, and can save a summary page | 8 |
| Page properties | Fields on a page, such as status, due date, course, or rating, stored at the top of `page.md` | 8 |
| Collections | A saved view of pages chosen by a search, a tag, or properties, shown as a table, list, board, calendar, or gallery | 8 |

Each tag shows an icon and a name, so color is never the only signal.

## Protected sections

Planned for Phase 8. Password-protected sections are encrypted on disk and unlocked with Windows Hello. They lock again after a chosen idle time, and when Windows locks or sleeps. Their text never appears in plain form in `page.md`, the search index, thumbnails, or crash reports.

## Related pages

- [Notebooks, sections, and pages](Notebooks-Sections-and-Pages)
- [On-device intelligence](On-Device-Intelligence), for finding notes by meaning
- [Keyboard shortcuts](Keyboard-Shortcuts)
