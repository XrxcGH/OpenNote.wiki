# On-device intelligence

Status: planned for Phase 12. Early work has started on text in images, handwriting recognition, and a transcription queue. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

On-device intelligence means features that read your images, handwriting, and speech, and that run on your own PC. Nothing leaves the device. The features are free, private, and work offline. They also stay off until you turn them on.

## First-run choice

First-time setup has a step for these features, instead of leaving everything off. It offers three choices.

| Choice | What it does |
|---|---|
| Recommended | Turns on transcription, handwriting recognition, text in images (OCR), and summaries, all running on this device |
| Custom | Lets you pick each feature, and choose a local model or your own cloud key |
| Not now | Keeps everything off. You can turn it on later in Settings. |

The step shows the download size of each model and says that nothing leaves the device. Speech models download only after you agree.

## Planned features

| Feature | What it does | Phase |
|---|---|---|
| Text in images (OCR) | Makes the text in images and PDFs searchable, and lets you select text inside an image or scan | 12 |
| Handwriting recognition | Makes handwriting searchable and turns it into typed text | 12 |
| Transcription | Turns recordings into text with whisper.cpp, using the PC's neural processing unit when it has one, and the processor otherwise | 12 |
| Dictation | A Dictate button types spoken words at the cursor, with spoken punctuation | 12 |
| Live captions | Shows speech as text while a recording runs, sized by the Windows caption settings | 12 |
| Summaries and action items | A one-paragraph summary for each recording, and a list of tasks and decisions you can add to the page | 12 |
| Chapters | Splits a recording into titled topics with jump points | 12 |
| Find by meaning | Matches pages about the same idea even when the words differ, and lists related pages | 12 |
| Ask your notes | Answers a question from your own pages and links the pages it used, so you can check | 12 |
| Writing tools | Proofread, Rewrite, Shorten, Make a list, or Tidy structure, shown as a suggestion you accept or reject | 12 |
| Translate | Translates a selection, a page, or a transcript and puts it beside the original | 12 |
| Reflow and tidy handwriting | Rewraps, straightens, and evens out handwriting | 12 |

Answers can be wrong, so "Ask your notes" shows the links it used. Suggestions never replace text until you accept them.

## Controls

An activity panel lists queued work in plain words, such as reading text in images or transcribing. You can pause it, run it only when the PC is idle or plugged in, or cap how much of the processor it uses. Each feature can also run only on request.

Heavy work runs in the background and never blocks drawing or typing. The tests include one that proves no data is sent over the network.

## Models and downloads

Speech and handwriting models are optional downloads, stored in `%LOCALAPPDATA%\OpenNote\models\`. The app shows each size first. Language packs for translation download only when you choose them. Other platforms will use their own engines behind the same interface.

## Related pages

- [Audio recording](Audio-Recording)
- [Privacy and your data](Privacy-and-Your-Data)
- [Ink and drawing](Ink-and-Drawing)
