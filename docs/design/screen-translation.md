# Screen translation

Builds on: [Reading and choosing](overview.md#reading-and-choosing), [Privacy and control](overview.md#privacy-and-control) and [Controls and settings](overview.md#controls-and-settings).

## Summary

Screen translation translates the Japanese currently visible in the selected game window once, including text outside the configured dialogue region.

## Goals

Let the player read a menu, map, note or unusual story screen without reconfiguring the game or adding unrelated writing to the conversation.

## Player Experience

A letter fills the game window. You invoke screen translation and read the English over the letter. You use the game's own control to put it away. The English disappears when the scene changes, and the next speaker does not respond as though someone read the letter aloud.

## Rules

- Use the screen translation shortcut to translate the current view, not a series of future screens. No manual region selection is required.
- Place translations over the text they describe. Keep the underlying game interactive, including menu commands and choices. Do not pause the game.
- Use established game terminology. Do not append the screen contents to conversation context or change the configured dialogue regions.
- Use the same shortcut to dismiss the result. When the underlying content changes, clear the old result instead of translating the new screen automatically.

### Edge Cases

- Opening an in-game menu hides ordinary dialogue but does not prevent an explicit screen translation of the menu.
- Ignore results for a screen the player has already left. Turning translation off or closing the game removes the result along with other translations.
- If no Japanese is detected, leave the screen untouched. If capture or translation fails, keep the original screen accessible and report the problem without blocking the game's controls.
- The request never expands to the whole desktop. Only text and relevant translation context, not the captured image, can go to the cloud translation provider.
