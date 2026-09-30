# Getting started

Status: no release exists yet, so there is nothing to download today. This page describes how getting started will work. First-run setup and the look choices are planned for Phase 2. See [Roadmap and status](Roadmap-and-Status).

## Download OpenNote

Once a release exists, you will find it on the [Releases page](https://github.com/XrxcGH/OpenNote/releases). OpenNote is one file, with no installer. Download the one that matches your PC.

| File | Choose it if |
|---|---|
| `OpenNote_Windows64.exe` | You have a 64-bit PC. This is most PCs. |
| `OpenNote_Windows32.exe` | You have a 32-bit PC. |
| `OpenNote_WindowsARM64.exe` | You have an Arm PC, such as a Snapdragon laptop. |

To check your PC, open Settings, then System, then About. "System type" says whether it is 64-bit, 32-bit, or Arm-based.

The release also holds files that end in `.sig` and a file named `latest.json`. You don't need them. OpenNote uses them to find and check updates.

OpenNote runs on Windows 10 (version 22H2) and Windows 11. It uses Microsoft Edge WebView2, which is already part of both. If it is missing, OpenNote offers Microsoft's small installer.

Early test builds may not be code-signed yet. Edge may say that the file isn't commonly downloaded, and Windows SmartScreen may say "Windows protected your PC". Only download OpenNote from the Releases page above. Then choose Keep, then More info, then Run anyway. The release checklist requires code signing before the first beta.

## First-run setup

The first time you open OpenNote, a short setup asks five things. Each step has a Back button that keeps what you entered.

1. Welcome. One sentence about what OpenNote is.
2. Choose your look. See the next section.
3. Where to keep things. Pick the notes folder, where the app lives, and your first notebook. See [Installing and updating](Installing-and-Updating).
4. Smart features. Choose Recommended, Custom, or Not now. See [On-device intelligence](On-Device-Intelligence).
5. Bring your notes. Import from OneNote or Evernote, or skip. See [Import and export](Import-and-Export).

## Choose your look

OpenNote has two themes. Daylight is warm paper with walnut ink. Evening is the dark version.

| Choice | What it does |
|---|---|
| Light | Always uses Daylight |
| Dark | Always uses Evening |
| Match Windows | Follows the Windows light or dark setting, and switches when Windows does |

Setup shows the three choices as preview cards, and the whole screen changes as you pick. The card that matches your current Windows setting is selected in advance, so Continue keeps what you already use.

You can change the look at any time:

- Select the sun and moon button in the title bar. A long press or right-click shows all three choices.
- Press Ctrl+Shift+D.
- Run "Toggle dark mode" from the command palette (Ctrl+K).
- Open Settings, then Appearance.

Switching keeps your place on the page. Notes don't change, and ink uses each pen's light or dark color. A separate "Page color" setting keeps white pages inside the dark interface. Windows contrast themes always take priority.

## What next

- Learn how notes are organized in [Notebooks, sections, and pages](Notebooks-Sections-and-Pages).
- See the planned shortcuts in [Keyboard shortcuts](Keyboard-Shortcuts).
- If something goes wrong, read [Troubleshooting](Troubleshooting).
