# Audio recording

Status: planned for Phase 9. A Phase 1 test showed that recording both the microphone and system audio works, and early recording code exists. No release exists yet, so none of this works in a download today. See [Roadmap and status](Roadmap-and-Status).

## How it will work

Press Record, and OpenNote captures your microphone. Optionally, it also captures what your PC plays, which helps with meetings and online lectures. A clear on-screen indicator shows whenever recording is on. Recording never starts by itself.

While you record, every stroke and text change gets a timestamp. Later, tap a word or a stroke to hear that moment. A highlight moves along the page during playback. A page can hold several recordings, and you can pause and resume.

## Planned features

| Feature | What it does | Phase |
|---|---|---|
| Microphone and system audio | Records both at the same time, as separate tracks | 9 |
| Timestamps | Every stroke and text change made while recording is time-stamped | 9 |
| Tap to hear | Tap any word or stroke to play that moment | 9 |
| Pause and resume | Several recordings per page | 9 |
| Playback speed | 0.5x to 3x without changing pitch, skip silence, and 10-second skips | 9 |
| Recording guard | A level meter, and warnings if the microphone goes silent or disconnects, or if disk space or battery runs low | 9 |
| Trim, split, and remove parts | Cut an "off the record" part from the audio and its transcript | 9 |
| Snap the screen | A shortcut captures a slide or whiteboard onto the page, time-stamped | 9 |
| Audio and video files | Drop an MP3, M4A, WAV, or MP4 file onto a page for the same player and notes | 9 |
| Video links | Paste a YouTube, Vimeo, or podcast link to embed a player with time-stamped notes | 9 |
| Meeting audio | Records Teams, Zoom, and Google Meet audio without a bot | 9 |
| Transcripts | Automatic, with a summary, speaker labels, and clickable timestamps. See [On-device intelligence](On-Device-Intelligence). | 9 and 12 |
| Live captions | Shows speech as text while recording | 12 |

## Targets

- Timestamps stay within 100 ms of the audio after a 3-hour recording.
- A crash never loses more than 1 second of audio.
- Recording uses Opus files. Three hours of one track takes about 44 MB.

## Good to know

- System audio records everything your PC plays, including notification sounds.
- Windows sends no system audio while nothing plays, so OpenNote fills those gaps with silence to keep the tracks in step.
- Recording uses the default microphone and speakers. Changing devices mid-recording, and Bluetooth headsets, still need testing.
- Ask people before you record them, and check the rules where you live.

The decision and its measurements are in the [audio capture decision record](https://github.com/XrxcGH/OpenNote/blob/main/docs/adr/0007-audio-capture.md).

## Related pages

- [Privacy and your data](Privacy-and-Your-Data)
- [Ink and drawing](Ink-and-Drawing)
- [Keyboard shortcuts](Keyboard-Shortcuts)
