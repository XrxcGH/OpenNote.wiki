# Installing and updating

The current test build is Beta 8. It is beta 7 plus the finish-all lanes, the title bar and Saved fixes, and the neutral dark-gray theme. The version files in the repository still read 0.1.0-beta.7 at the time of writing. There is no release yet, so build the beta from the `beta` branch: run `git switch beta`, `npm install`, and `npx tauri build --no-bundle --target x86_64-pc-windows-msvc`. The [README](https://github.com/XrxcGH/OpenNote#try-the-beta) has the details. Releases will appear on the [Releases page](https://github.com/XrxcGH/OpenNote/releases). The beta exe is unsigned and has no update key, so it does not update itself yet. A public beta opens in Phase 13, and the first signed release with auto-update ships as version 1.0.0 in Phase 14.

OpenNote is one file, and it never needs administrator rights.

## Running the beta on Windows

The beta exe is unsigned because code signing costs money and is reserved for the official releases. Windows shows a SmartScreen warning about an unknown publisher. To run it, click More info, then Run anyway.

Each release ships three Windows files: `OpenNote_Windows64.exe` for 64-bit PCs, `OpenNote_Windows32.exe` for 32-bit PCs, and `OpenNote_WindowsARM64.exe` for Arm PCs. Each release lists what OpenNote is made of and publishes a checksum for every file. Windows package manager (winget) files are made for every stable release.

The first time it starts, setup offers to move OpenNote into your own Programs folder (`%LOCALAPPDATA%\Programs\OpenNote`) and add it to the Start menu. After the move, OpenNote also shows in Windows Settings, then Apps, then Installed apps, with its version.

To update the unsigned beta by hand, build the latest `beta` branch again, quit the app, and replace your current exe.

## Remove OpenNote

In Installed apps, choose the three dots next to OpenNote, then Uninstall. OpenNote asks first. It removes the app, its Start menu shortcut, the `opennote` command if you added it, and its Installed apps entry. Your notes folder is never touched, and your settings stay, so installing OpenNote again picks up where you left off. If OpenNote is open, close it first.

## macOS and Linux

The beta has a Mac build (`OpenNote_macOS.dmg`) and a Linux build (`OpenNote_Linux.AppImage`). Both are unsigned. See [macOS and Linux](macOS-and-Linux) for the steps, the update behavior, and what works differently there.

## When updates arrive

Once a signed release exists, OpenNote checks for updates in the background and installs them the way you chose in Settings, then Updates. A download that stops partway, because the PC slept or the network dropped, carries on from where it stopped the next time. On a metered network, such as a phone hotspot, automatic updates wait until you are on a network without a data limit. The update notice shows the release notes for the new version.

Every update is checked against its signature before it is installed, whether it was downloaded in one go or in parts.

Settings, then Updates, also holds the update channel and "going back to the last version". See [Settings](Settings-Connectors).

## Why updates never touch your notes

The exe holds no personal data, so replacing it can't delete anyone's work. Your notes, settings, and search index all live in folders outside the exe. See [Privacy and your data](Privacy-and-Your-Data) for the folders.

## Who can publish an update

Each signed release is signed with a private key that only the release workflow can use. The matching public key is built into the app. Without the private key, nobody can push an update to OpenNote, even from a fake server.

For more details, see [Releasing](Releasing) and [section 14 of the development plan](https://github.com/XrxcGH/OpenNote/blob/main/docs/DEVELOPMENT.md#14-release-pipeline).
