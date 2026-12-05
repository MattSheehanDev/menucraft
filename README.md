# MenuCraft

🧰 macOS menu bar organizer that hides extra status items behind a toggle.

Hold ⌘ and drag icons to the left of the divider to hide them. Click the toggle to show them in a bar under the menu, or ⌥-click to bring them back into the menu bar. The app runs as a menu bar agent, so it has no Dock icon.

## Screenshots

<img alt="MenuCraft Settings" src="assets/screenshots/menucraft-settings.png" width="480">

Settings. The top of the list is the left of the menu bar, and items above the divider are hidden. Other apps' names in this capture are blurred.

<img alt="The hidden items bar" src="assets/screenshots/menucraft-hidden-bar.png">

The hidden items bar.

## Features

- Hides every status item to the left of a divider
- Shows those items in a floating bar under the menu bar; click one to open it
- ⌥-click reveals the hidden items in the menu bar itself
- Drag rows in Settings to rearrange, or ⌘-drag icons in the menu bar
- Launch at login

## Requirements

macOS 14 or later.

MenuCraft needs two permissions. Settings opens on launch until both are allowed:

- **Accessibility** — click and rearrange menu bar items. **Grant…** prompts and opens System Settings.
- **Screen Recording** — show item icons in the hidden items bar. Granting it can take a relaunch; Settings has **Relaunch MenuCraft** until it is allowed.

## Build & run

Requires a Swift 6 toolchain. The Xcode Command Line Tools are enough.

```bash
scripts/build-app.sh            # build build/MenuCraft.app
scripts/build-app.sh --run      # build and launch it
scripts/build-app.sh --install  # replace /Applications/MenuCraft.app and launch that
```

The script signs with `CODESIGN_IDENTITY` when that is set. Otherwise it uses the "MenuCraft Local Signing" keychain identity if one is installed, and an ad-hoc signature if not. macOS ties the permissions above to the app's signature, so a stable identity keeps them across rebuilds. An ad-hoc signature changes on every build. `CONFIG` selects the Swift build configuration and defaults to `release`.

## Usage

MenuCraft adds a chevron and a divider (│) to the menu bar. The divider sits to the left of the chevron. Hold ⌘ and drag it back there if it ever ends up on the other side. Icons to the left of the divider are the hidden ones.

While items are hidden, the menu bar's « button stands in for the chevron:

- Click « to show the hidden items in a bar just below the menu. Click an icon to open that item. Click outside the bar to close it.
- ⌥-click « to reveal the hidden items in the menu bar.
- Right-click « (or Control-click) for **Show Hidden Items Bar**, **Hide Items in Menu Bar** or **Show Items in Menu Bar**, **Settings…** (⌘,), and **Quit MenuCraft**.

When the chevron is showing, it does the same. Click the divider to hide or show the items in the menu bar. Opening MenuCraft again while it is running opens Settings.

In **Settings…**, drag rows to rearrange. The top of the list is the left of the menu bar, and items above the divider are hidden. **Hide** and **Show** move one item across the divider. The clock is **Fixed**. Every item stays visible while the window is open, and the hidden items tuck away again when you close it.

**Re-hide items revealed in the menu bar after** is Never, 5 seconds, 10 seconds (the default), 30 seconds, or 1 minute. **Launch at login** registers MenuCraft as a login item.

Some system items can't be moved, and an item sitting behind the camera housing can't be dragged.
