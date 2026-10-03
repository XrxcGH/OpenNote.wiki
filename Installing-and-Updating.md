# Installing and updating

Test builds are available from the [Releases page](https://github.com/XrxcGH/OpenNote/releases). After Phase 2, every test build can update itself. A public beta starts in Phase 13, and the first release ships as version 1.0.0 in Phase 14.

## Where the app lives

OpenNote is a single exe that holds only the program: code, interface, fonts, and icons. It has no installer and needs no administrator rights.

On first launch, the app asks where to keep itself.

| Choice | What happens |
|---|---|
| Stay where it was downloaded | The exe runs from your Downloads folder, or wherever you put it |
| Move to `%LOCALAPPDATA%\Programs\OpenNote\` | OpenNote moves there and adds a Start menu shortcut |

Both choices let the app replace its own exe later. Your notes and settings are kept elsewhere. See [Privacy and your data](Privacy-and-Your-Data) for the folders.

## How updates work

OpenNote checks for a newer version at start-up and every six hours. If there is a newer version, the app downloads it quietly in the background. A "Update ready" notice appears in the title bar. Choose "Restart to update", or just close the app.

In Settings, you choose how updates behave:

- Install updates automatically (the default).
- Ask first.
- Check by hand.

You can also skip a version, or join the beta channel.

## Going back a version

If something goes wrong with an update, Settings offers "Go back to the previous version" in one click. An older version opens newer files read-only instead of changing them, so going back is always safe.

## Why updates never touch your notes

The exe holds no personal data, so replacing it can't delete anyone's work. Your notes, settings, and search index all live in standard Windows folders outside the exe. Updates never apply while you have unsaved changes or an active recording.

## Who can publish an update

Each release is signed with a private key that only the release workflow can use. The matching public key is built into the app. Without the private key, nobody can push an update to OpenNote, even from a fake server.

For more details, see [Releasing](Releasing) and [section 9 of the development plan](https://github.com/XrxcGH/OpenNote/blob/main/docs/DEVELOPMENT.md#9-distribution-and-updates).
