# Installing and updating

Status: no release exists yet. The exe and the update process are built and tested, but nothing is published for you to install. The self-updater arrives in Phase 2, so every test build after that one can update itself. See [Roadmap and status](Roadmap-and-Status).

## Where the app lives

OpenNote is a single exe that holds only the program: code, interface, fonts, and icons. It has no installer and needs no administrator rights.

On first launch, the app asks where to keep itself.

| Choice | What happens |
|---|---|
| Stay where it was downloaded | The exe runs from your Downloads folder, or wherever you put it |
| Move to `%LOCALAPPDATA%\Programs\OpenNote\` | OpenNote moves there and adds a Start menu shortcut |

Both choices let the app replace its own exe later. A planned portable mode keeps settings and caches next to the program, so OpenNote can run from a USB drive. Your notes and settings are kept elsewhere. See [Privacy and your data](Privacy-and-Your-Data) for the folders.

## How updates work

1. OpenNote checks for a newer version at start-up and every six hours. The check is a few kilobytes, runs in the background, and is skipped while you are offline.
2. If there is a newer version, the app downloads it quietly to `%LOCALAPPDATA%\OpenNote\updates\`.
3. It checks the file's hash and its signature. A file that fails a check is deleted.
4. A quiet "Update ready" notice appears in the title bar. Choose "Restart to update", or just close the app.
5. OpenNote finishes saving, waits for any recording to stop, and swaps in the new version. You land back on the page you were using about two seconds later.

In Settings, you choose how updates behave:

- Install updates automatically (the default).
- Ask first.
- Check by hand.

You can also skip a version, or join the beta channel. Stable copies never see beta builds. Builds move through three channels: nightly for contributors, beta for testers who opt in, and stable for everyone.

## Going back a version

OpenNote keeps the previous exe on disk until the next update. Settings offers "Go back to the previous version" in one click. If a new version crashes twice in a row at start-up, the app puts the previous one back by itself and reports the problem.

An older version opens newer files read-only instead of changing them, so going back is always safe.

## Why updates never touch your notes

The exe holds no personal data, so replacing it can't delete anyone's work. Your notes, settings, and search index all live in standard Windows folders outside the exe.

More protections apply during an update:

- Updates never apply while you have unsaved changes or an active recording.
- Before a new version upgrades older note files, it saves a backup in `%LOCALAPPDATA%\OpenNote\backups\`. The three most recent backups are kept.
- Every release is tested by updating from each of the last three versions with real sample notebooks, and checking that nothing changed or went missing.

## Who can publish an update

Each release is signed with a private key that only the release workflow can use. The matching public key is built into the app. Without the private key, nobody can push an update to OpenNote, even from a fake server. The app also refuses to install an older version unless you choose to go back.

For maintainers, see [Releasing](Releasing). The design is in [section 9 of the development plan](https://github.com/XrxcGH/OpenNote/blob/main/docs/DEVELOPMENT.md#9-distribution-and-updates).
