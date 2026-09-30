# Ink and drawing

Status: planned for Phase 5. Early work on the pen core has started, and a measured test of pen speed is done. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

## Writing with a pen

OpenNote is built for a pen first. A pen draws, a finger scrolls by default, and a tap never does something hidden. Ink stores the raw pen points: position, pressure, tilt, and time. Drawing can get better later without changing your notes.

## Planned features

| Feature | What it does | Phase |
|---|---|---|
| Pens, pencil, and highlighter | Respond to pressure and tilt, with the pen colors from the brand palette | 5 |
| Erasers | A stroke eraser, a partial eraser, and the pen's own eraser button | 5 |
| Palm rejection | While a pen is near the screen, touch never draws | 5 |
| Lasso | Selects ink and text together, to move, resize, recolor, or delete | 5 |
| Shape recognition | Draw a rough shape and hold still for half a second to snap it to a circle, rectangle, triangle, arrow, and more | 5 |
| Straight lines | Lines snap to 15 degree steps near horizontal and vertical | 5 |
| Insert space | Drag a line across the page to push everything below it down, or up to close a gap | 5 |
| Ink that stays with text | Underlines and circles drawn on typed text move with those words | 5 |
| Zoom writing box | Write large in a strip at the bottom, and the ink lands small on the page | 5 |
| Pen and touch gestures | Scribble to erase, and two-finger double tap to undo. Each can be turned off. | 5 |
| Eraser and lasso filters | Erase only highlighter, or lasso only ink | 5 |
| Pen buttons | Choose what the pen's side button and eraser end do | 5 |
| Pressure and steady pen | A pressure curve for each pen device, and an optional stabilizer for shaky hands | 5 |
| Layers | Put ink, shapes, text, and images on named layers that can be hidden or locked | 5 |
| Pen library | Adds a fountain pen, a brush, a calligraphy nib, and dashed and dotted pens | 5 |
| Handwriting to text | A "Writing pen" converts handwriting to typed text as you write, and keeps the original ink. See [On-device intelligence](On-Device-Intelligence). | 5 and 12 |
| Reflow and tidy handwriting | Rewrap, straighten, and even out handwriting | 12 |

Large pages stay smooth because finished strokes are drawn into cached tiles. Left-handed mode and snap tools (a ruler, a protractor, and snap-to-grid) are also planned, with no phase set yet.

## How fast will it feel?

The goal is ink within 25 ms of the pen on a 60 Hz screen. Phase 1 measured the web engine that OpenNote uses, WebView2, on a 120 Hz screen. Ink appeared about 14 ms after the pen moved. That is about one frame behind a plain Windows window. Two more fixes are planned for Phase 5.

A check with a real Surface Pen and a Wacom tablet, filmed at 240 frames per second, hasn't been done yet. Its result will go into the [ink latency decision record](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/0004-ink-latency.md). See [Phase 1 spike results](Phase-1-Spike-Results).

## Devices

Phase 5 testing covers a Surface Pro, a Surface Laptop Studio, a Wacom tablet, and touch laptops. Every action also works with a mouse or keyboard.

## Related pages

- [Page views, printing, and PDF](Page-Views-Printing-and-PDF) for exporting ink as vector graphics.
- [Audio recording](Audio-Recording) for strokes that play back with the sound.
