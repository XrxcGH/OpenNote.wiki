# Getting started

OpenNote is in beta testing. Each beta on the [Releases page](https://github.com/XrxcGH/OpenNote/releases) lists what changed in it. Read [Installing and updating](Installing-and-Updating) for how to get a build. On a Mac or Linux, read [macOS and Linux](macOS-and-Linux).

![The setup welcome step in the dark theme, with the desk by the window](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/setup-welcome-dark.png)

## Download OpenNote

Download OpenNote from the [Releases page](https://github.com/XrxcGH/OpenNote/releases). Open the newest release, then pick your file under Assets. OpenNote is one file, and each release holds these files. Pick the one that matches your PC.

| File | Choose it if |
|---|---|
| `OpenNote_Windows64.exe` | You have a 64-bit PC. This is most PCs. |
| `OpenNote_Windows32.exe` | You have a 32-bit PC. |
| `OpenNote_WindowsARM64.exe` | You have an Arm PC, such as a Snapdragon laptop. |
| `OpenNote_macOS.dmg` | You have a Mac. |
| `OpenNote_Linux.AppImage` | You have 64-bit Linux. |

To check a Windows PC, open Settings, then System, then About. "System type" says whether it is 64-bit, 32-bit, or Arm-based.

A release also holds files that end in `.sig` and a file named `latest.json`. You don't need them. OpenNote uses them to find and check updates.

The betas are not code signed yet. On Windows, SmartScreen warns about an unknown publisher. Choose More info, then Run anyway. On a Mac, open System Settings, then Privacy & Security, and choose Open Anyway. After that, the beta updates itself. To build OpenNote from source instead, see the [README](https://github.com/XrxcGH/OpenNote#try-the-beta).

OpenNote runs on Windows 10 (version 22H2) and Windows 11. It uses Microsoft Edge WebView2, which is already part of both. If it is missing, OpenNote offers Microsoft's small installer.

## First-run setup

The first time you open OpenNote, a short setup with seven steps asks about your look, your language, smart features, your keys and pen, where to keep your notes, and whether to bring in notes from another app. When an update adds a step you have not seen, setup opens it on the next start.

| Step | What it asks |
|---|---|
| 1. Welcome | Introduces setup. |
| 2. Look | Light, Dark, or Match Windows. |
| 3. Language and spelling | The language and dialect. English (United States) is chosen. |
| 4. On-device intelligence | Whether to turn on smart features. Not now is selected. |
| 5. Keys and pen | The shortcut set and the pen top button. |
| 6. Storage | The notes folder and the first notebook. |
| 7. Import | Bringing in notes from another app. |

### Choose your look

![Setup step 2, with the Light, Dark, and Match Windows preview cards](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/setup-look-dark.png)

| Choice | What it does |
|---|---|
| Light | Always uses warm paper with dark ink. |
| Dark | Always uses a neutral charcoal gray background. |
| Match Windows | Follows the Windows light or dark setting, and switches when Windows does. |

Setup shows the three choices as preview cards, and the whole screen changes as you pick. The card that matches your current Windows setting is selected in advance, so clicking Continue keeps what you already use.

You can change the look at any time:

- Press Ctrl+Shift+D to switch between Light and Dark.
- Open Settings, then Appearance, and choose a theme.

Switching keeps your place on the page. Notes don't change, and pens use each theme's colors.

### Where to keep your notes

![Setup step 6, with the notes folder and the first notebook](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/setup-storage-dark.png)

You choose a folder for your notes on first launch. It can be in Documents, on a USB drive, or on cloud storage such as OneDrive. The folder can be anywhere your computer lets you write files. Notebooks are plain folders, so the same folder opens on Windows, macOS, and Linux.

### Bring in your old notes

Step 7 offers to import notes from another app. See [Import and export](Import-and-Export) for what each import brings across.

## What next

- Learn how notes are organized in [Notebooks, sections, and pages](Notebooks-Sections-and-Pages), and how the window works in [The title bar and workspace](Title-Bar-and-Workspace).
- See every tool and feature in the [Feature list](Feature-List), and every page in [Screens](Screens).
- See the keyboard shortcuts in [Keyboard shortcuts](Keyboard-Shortcuts).
- If something goes wrong, read [Troubleshooting](Troubleshooting).
