# Privacy and your data

OpenNote works on your computer and sends nothing unless you ask it to. Settings has a Privacy page that lists every kind of network use.

![The Privacy page with the Work offline switch and a plain list of every network use](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/settings-privacy-dark.png)

*Light theme: [settings-privacy-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/settings-privacy-light.png)*

## Work offline

Open Settings, then Privacy, and turn on Work offline. OpenNote then makes no network requests. Update checks and web images pause. Your notes are not affected.

While you work offline, a chip says Working offline. Choose Go online on it to turn the switch off. Connecting an account is refused while you are offline.

## What uses the network

The Privacy page lists each use, why it runs, and when it last ran.

| Use | When |
|---|---|
| Update checks | OpenNote asks whether a newer version exists. |
| Sending a crash report | Only when you press Send on a report you have read. |
| Saving a web image | Only when you paste the address of an image. |
| Link titles on paste | Off by default. It asks the linked site for a title. |
| Signing in to an account | Only when you connect one in Settings, then Connectors. |
| Downloading a model | Only after you press Download on a speech, language, or translation model and have seen its size. |
| Your own cloud key | Only for a feature you chose to run with your key. See Cloud services with your own key. |

## Cloud services with your own key

Every smart feature runs on this device. Transcription and Summaries can instead use your own key for a cloud service. Open Settings, then On-device intelligence, choose With my own key for the feature, paste the key, and read what will be sent and where. The key is saved only after you confirm. It is kept in Windows Credential Manager and OpenNote never shows it again. Choose Forget the key to remove it, and the feature runs on this device again.

While Work offline is on, nothing is sent: the feature runs on this device or waits. The Privacy page lists each feature that uses a key, or says every smart feature runs on this device.

## Crash reports

Crash reports are off until you turn them on. The first time OpenNote starts, it asks. A report holds where in the program the crash happened. It never holds your notes. Choose Show an example to see one before you decide.

## Help when something goes wrong

- Help, then Check OpenNote, runs a self-check.
- Help, then Send feedback, builds a file with the log and the self-check. Note titles are removed. You choose whether to send it.
- After two crashes in a row, OpenNote offers a safe start.
- Account tokens are removed from the log and the feedback file.

Privacy settings are built. Agents opened them once, and nobody has tried them by hand. The [HARDENING guide](https://github.com/XrxcGH/OpenNote/blob/beta/docs/HARDENING.md) explains how they work.

## Where your data lives

The program holds no personal data. Your notes are plain folders in a notes folder you choose. Settings, caches, logs, and downloaded models live in separate folders for each system. See [Note storage and safety](Note-Storage-and-Safety) for the notes folder, [macOS and Linux](macOS-and-Linux) for the folders on those systems, and [Local API and command line](Local-API-and-Command-Line) for which programs may read your notes.

## More

- Password-protected sections, Trash, and page history are on [Note storage and safety](Note-Storage-and-Safety).
- The [security policy](https://github.com/XrxcGH/OpenNote/blob/main/SECURITY.md) explains how to report a problem privately.
- Sync is end-to-end encrypted. See [Sync](Sync).

## Recent changes

- A damaged privacy.json file turns Work offline on. The damaged file is kept beside it, and the app shows a notice that names privacy.json.
- The browser engine starts with background network traffic off in every window.
