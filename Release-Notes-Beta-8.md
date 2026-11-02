# Release notes for Beta 8

Beta 8 is beta 7 plus the finish-all lanes, the title bar and Saved fixes, and a dark theme whose grays are neutral instead of brown. The repository's [changelog](https://github.com/XrxcGH/OpenNote/blob/beta/CHANGELOG.md) lists every change by area. The version files in the repository still read 0.1.0-beta.7 at the time of writing.

![Beta 8 in the dark theme, a neutral charcoal gray](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/workspace-dark.png)

## What changed

### Saved means saved

- The title bar says Saved only after an edit is written to the journal. Before, a slow disk could leave a stroke acknowledged but unwritten, and a forced close then lost it.
- A page whose last edit is not yet written shows Saving until the save holds that edit, or the page closes.
- Undo and redo answer the same way: they say whether the change is written.
- The title bar fix is a separate change: OpenNote now shows one title bar and hides the native Windows frame ([#107](https://github.com/XrxcGH/OpenNote/pull/107)).
- The pull request is [#106](https://github.com/XrxcGH/OpenNote/pull/106). The save status is described on [The title bar and workspace](Title-Bar-and-Workspace).

### A neutral dark theme

- The Evening (dark) theme's surfaces, text, and borders are a neutral charcoal gray, not brown. Each gray keeps red a point or two above blue, so it never turns cold.
- The warmth now comes from the accents, the candle, and the dusk sky. The Light (Daylight) theme is unchanged: warm paper with walnut ink.
- The pull request is [#109](https://github.com/XrxcGH/OpenNote/pull/109). The colors are in [BRAND.md](https://github.com/XrxcGH/OpenNote/blob/beta/docs/BRAND.md).

### American English by default

- One language setting (Settings, then Language) sets spell check, the dictionary, hyphenation, the read-aloud voice, handwriting and math recognition, and text in pictures.
- Setup has a Language and spelling step, with English (United States) chosen. It does not follow the Windows language. See [Language and spelling](Language-and-Spelling).

### The finish-all lanes

- The Mac and Linux builds come close to Windows: PDF and printing, read aloud, spell check, the command line, Mac updates, the Keychain and the Secret Service, and text in pictures and handwriting on the device. See [macOS and Linux](macOS-and-Linux).
- Fixes for the nightly crashes, a palm-rejection sweep of 200,000 cases, a faster start-up, and tool windows that no longer cover each other.
- Behavior and keyboard tests for every tool kit.

### Quick capture

- Quick capture no longer takes Ctrl+Alt+Q, which AltGr+Q also presses and which types @ on many keyboards.
- It is off until you turn it on in Settings, then Windows and power, where you also choose the shortcut. A clash with OpenNote's own keys is shown.

### Documentation

- Every major page has a real screenshot in the dark and light theme. See [Screens](Screens).
- The [Feature list](Feature-List) names every tool, action, and feature, grouped by category.
- There is a wiki page for each tool family. They are linked from [Home](Home).

### Smaller fixes

- Saved gap: empty title bar items no longer take space, so the Saved status sits next to its neighbors ([#112](https://github.com/XrxcGH/OpenNote/pull/112)).
- Tool windows: floating tool windows have rounded bottom corners and a border like the top ([#113](https://github.com/XrxcGH/OpenNote/pull/113)).
- Code cells: a cell that recurses too deeply reports a stack overflow, and only the real time limit counts as a time-out ([#110](https://github.com/XrxcGH/OpenNote/pull/110)).
- Nightly workflow: the nightly checks had stopped starting because the workflow file was invalid. It is valid again ([#111](https://github.com/XrxcGH/OpenNote/pull/111)).

## What did not change

Most features have not been tried by hand yet. Use [Testing the beta](Testing-the-beta), which has a Beta 8 section at the end, and report what you find. See [Roadmap and status](Roadmap-and-Status) for what comes next.
