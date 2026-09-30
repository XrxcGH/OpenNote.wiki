# Import and export

Status: planned for Phase 11. Early work on export to Markdown, HTML, and Word has started. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

Your notes are never locked in. A page already keeps a readable `page.md` copy, and a whole notebook exports in one step.

## Export

Planned for Phase 11, for a page, a section, or a whole notebook.

| Format | Notes |
|---|---|
| Markdown | Also a readable copy on every save |
| HTML | "Export as web page" writes one self-contained file, with ink as vector graphics. A notebook can export as linked pages. |
| Word (`.docx`) | Text, tables, and images |
| PDF | Matches the paginated view. See [Page views, printing, and PDF](Page-Views-Printing-and-PDF). |
| Excel (`.xlsx`) and CSV | From smart tables |
| PowerPoint (`.pptx`) | One page per slide |
| Anki and CSV | For flashcard decks |
| Share as a file | One file that opens in OpenNote, with structure, tags, properties, and optionally history. A password can encrypt it. |

Each export gets a short report. Locked sections stay out unless you open them first.

## Import

| Source | What comes over | Phase |
|---|---|---|
| Markdown folders | Obsidian and Joplin exports | 11 |
| Evernote (`.enex`) | Notes and attachments | 11 |
| OneNote, through the Microsoft Graph API | Page layout, ink, images, and attachments | 11 |
| OneNote files on disk (`.onepkg`, `.one`) | No sign-in needed. Text, tables, images, files, tags, and ink where the format allows. | 11 |
| Word, Excel, and PowerPoint files | `.docx`, `.odt`, `.xlsx`, `.csv`, and `.pptx`. Slides become pages you can write on. | 11 |
| Notion, Google Keep, Bear, and Logseq | Notion Markdown and CSV, Keep exports from Takeout, Bear TextBundle files, and Logseq folders | 11 |
| Windows Sticky Notes | Text, colors, and dates from this PC, with no account | 11 |
| Calendar files (`.ics`) | Classes, exam dates, and due dates | 11 |
| Anki decks and CSV | Flashcards with their images | 10 |
| PDFs and scans | Highlight text on imported PDF pages, and clean up photos of pages | 11 |

Each import lands in its own notebook, with a report for every page that says what came over, what was simplified, and what was skipped. Original created and modified dates are kept. "Undo this import" removes the whole import in one step.

"Add note space" widens slides or PDF pages with a ruled or blank margin, or lays out 2 or 3 slides per page like a handout.

## Open a single file

"Open with OpenNote" on a Markdown or text file opens it as a page and saves back to the same file. The file isn't moved, copied, or renamed.

## Linked accounts

Planned for Phase 11, and optional. You can link a Google or Microsoft account. Sign-in uses the provider's own secure page, and tokens stay in Windows Credential Manager. The "Send to" menu converts a page to PDF, Word, or Google Docs and uploads it to a Drive or OneDrive folder you choose. Nothing uploads without an explicit action.

Other planned connections include calendars, to-do apps, email, web clippers, and a local API. An app that connects through the local API gets its own permission, starts read-only on one notebook, and appears in an access log.

## Related pages

- [Privacy and your data](Privacy-and-Your-Data)
- The full list is in the [feature specification](https://github.com/XrxcGH/OpenNote/blob/main/docs/FEATURES.md).
