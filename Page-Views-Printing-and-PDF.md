# Page views, printing, and PDF

Status: planned for Phase 6. A test in Phase 1 showed that PDF export can match the screen, and early work on page layout has started. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

This phase delivers a top request from OpenNote's owner: seeing page breaks.

## Page views

| Feature | What it does | Phase |
|---|---|---|
| Infinite canvas or paginated | Switch each page between an endless canvas and sheets in Letter, A4, or a custom size | 6 |
| Margins and page breaks | Shows visible margins and where pages break | 6 |
| Manual page breaks | Start a new sheet where you choose | 6 |
| Keep together | Keeps an image or table on one sheet | 6 |
| Default paper size | Set a size for each notebook | 6 |
| Sheet navigator | A strip of sheet thumbnails and a "Go to sheet" command. Writing past the last sheet adds a new one. | 6 |
| Reading aids | A line focus band, soft page tints such as cream and sepia, extra spacing, and a maximum line width. These change only the display. | 6 |
| Page gallery | A thumbnail of every page in a section | 6 |
| Present as slides | Split a page at its headings and show each part full screen | 6 |

## Paper backgrounds

Plain, ruled, grid, dot grid, isometric, and Cornell notes. More presets include lab notebook, music staff, planner, and storyboard. Ruled spacing comes in narrow (6 mm), college (7 mm), and wide (8.7 mm), and there are custom sizes. You can save and share your own templates.

## Printing and PDF

- Print and PDF export match the paginated view exactly. Print preview shows what will print, with page breaks.
- Ink stays as sharp vector graphics, so handwriting stays crisp at any zoom.
- Exported PDFs carry structure tags for headings, lists, tables, reading order, alt text, and language, so screen readers can follow them.
- Export runs in the background, so typing and drawing never stall.

## Export a selection

Lasso any area, then choose "Export selection" to save it as PDF, PNG, SVG, or `.docx`, or copy it as an image. Smart select grows the lasso to include whole strokes, text boxes, and images that it only partly touches. This also works on annotated images.

## How close is the match?

In Phase 1, exported pages matched the screen to within 1 pixel, once two layout rules were followed. Still to do: printing on paper and measuring it, and opening the PDFs in other viewers. See [Phase 1 spike results](Phase-1-Spike-Results) and the [PDF export decision record](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/0006-pdf-export.md).

## Related pages

- [Import and export](Import-and-Export) for other file types.
- [Accessibility](Accessibility) for reading aids and accessible PDFs.
