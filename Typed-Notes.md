# Typed notes

Status: planned for Phase 4. Only early groundwork exists, and no release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

## Where text goes

A page can hold text in two ways. You can place text boxes anywhere on a page, as in OneNote, or stack them in a simple document flow. Each text box is its own editor, so a page can mix several text boxes with ink and images.

Typing is planned to stay within 16 ms on the reference laptop, even in a 20-page note. The reference laptop has 4 cores, 8 GB of memory, and integrated graphics. See [Phase 1 spike results](Phase-1-Spike-Results) for how this was tested.

## Planned features

| Feature | What it does | Phase |
|---|---|---|
| Basic formatting | Headings, bulleted and numbered lists, checkboxes, bold, italic, links, quotes, and callouts | 4 |
| Markdown shortcuts | Type `# ` for a heading and other Markdown patterns, and paste Markdown | 4 |
| Images | Paste, drag, or pick a file, then resize and crop | 4 |
| Basic tables and code blocks | Code blocks have syntax highlighting. See [Tables and charts](Tables-and-Charts) for smart tables. | 4 |
| Spell check | Uses the Windows spelling service. Several languages work at once, with a personal dictionary. | 4 |
| Editable text styles | Give Normal text, Heading 1 to 6, Page title, Quote, and Code their own font, size, color, and spacing for each notebook | 4 |
| Slash menu | Type "/" at the start of a line to insert a block, or use "Turn into" to change one | 4 |
| Outline moves and folding | Alt+Shift+Up and Alt+Shift+Down move a paragraph with everything under it. Headings and list items fold. | 4 |
| Typing helpers | A personal AutoCorrect list, and Alt+Shift+D, T, and F to insert the date, the time, or both | 4 |
| Paste extras | Paste a web address over selected words to make a link. Broken lines from PDFs are joined. | 4 |
| Page templates | Start a page from a template, such as a dated log or a meeting agenda | 4 |
| Markdown source view | Shows a typed page as Markdown text that you can edit | 4 |
| Read aloud | Reads a page or selection with the voices installed on Windows, and highlights each word | 4 |
| Reading order | Lists a page's items in the order that screen readers and the Tab key visit them | 4 |
| Alt text | Describe any image, drawing, or object, or mark it as decorative | 4 |
| Compare versions | Shows what changed between two versions of a page, and restores one part of it | 4 |
| Clean paste | Pasting from the web keeps structure and drops stray fonts and colors. Ctrl+Shift+V pastes plain text. | Not set yet |

Every automatic change, such as a Markdown shortcut or AutoCorrect, is undone with one Ctrl+Z. Each helper can be turned off.

## Good to know

- Your typed text is stored as Markdown, so it stays readable outside OpenNote through the `page.md` copy of each page.
- Read aloud never sends text anywhere. It only uses voices already on your PC.
- Ctrl+K adds a link when text is selected, and opens the command palette otherwise.

## Related pages

- [Keyboard shortcuts](Keyboard-Shortcuts)
- [Ink and drawing](Ink-and-Drawing), for mixing handwriting with text
- [Accessibility](Accessibility), for reading order and alt text
