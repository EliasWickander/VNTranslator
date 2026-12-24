# Desktop controls and settings

Builds on: [Controls and settings](overview.md#controls-and-settings), [Getting started and returning](overview.md#getting-started-and-returning) and [Privacy and control](overview.md#privacy-and-control).

## Summary

VNTranslator runs as a Windows utility. Its main window contains the game library and global settings. Ordinary reading takes place in the game.

## Goals

Configure the application once, then control active translation without switching repeatedly between the game and a settings window.

## Player Experience

You open the library to check which game is translating. You disable a shortcut you do not use, close the main window and keep reading. VNTranslator remains in the system tray while the game continues normally.

## Rules

### Desktop behavior

- Follow the Windows light or dark appearance. Keep the library focused on game profiles and their translation status, not launch options or a statistics dashboard.
- Closing the main window leaves VNTranslator available in the system tray without a taskbar window. Starting with Windows is optional and disabled by default.
- When no game is being translated, do not keep recognizing the screen or sending automatic translation requests.
- Apply the selected translation provider and model across games. Keep layout, appearance, names, translation history and usage with the individual game profile.

### Shortcuts

Allow each of these actions to have a configurable shortcut or no shortcut:

| Action | Result |
|---|---|
| Toggle translation | Suspend or resume translation for the current session. This is a toggle, not a key the player must hold. |
| Translate screen | Request a one-time translation of the current view or dismiss it. |
| Translation history | Open or close the active game's translation history. |
| Edit overlay | Enter the editing mode for adjusting regions and appearance over the game. |

### Edge Cases

- Shortcuts apply only to the selected game or VNTranslator's own relevant interface. The same keys in an unrelated application do not act on the game.
- A disabled shortcut does not claim its previous keys during play.
- Closing the main window does not override a player's choice to turn translation off for the session. Starting with Windows does not authorize capturing the desktop or translating an unidentified game.
