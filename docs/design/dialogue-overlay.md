# Dialogue overlay

Builds on: [Reading and choosing](overview.md#reading-and-choosing), [Privacy and control](overview.md#privacy-and-control) and [Beyond the first game](overview.md#beyond-the-first-game).

## Summary

The dialogue overlay puts English where the player reads the original text. The game continues to draw its own interface and receive the player's input.

## Goals

Keep the game artwork and controls visible, make the complete English entry readable and disappear along with the game's dialogue interface.

## Player Experience

You read a conversation and advance with the same control you normally use. You hide the game interface to see the illustration. The English vanishes with the dialogue box. When you restore the same scene, you can continue reading without repositioning the translation.

## Rules

### Reading

- Preserve the original panel's borders, decoration and background where practical. Otherwise use a replacement panel over the Japanese, not a separate subtitle strip.
- Place the translated speaker label at the speaker region. Leave it absent for unlabeled narration.
- For a new ADV entry, clear the previous English immediately. While the replacement is pending, keep the panel blank without a spinner or a flash of Japanese. Display the completed English together without a typewriter delay.
- In NVL, leave translated paragraphs visible as the page grows. A cleared page must not retain the previous page's English.
- Wrap the full translation, expand the panel within the available area and reduce the font only down to the player's minimum. Do not silently truncate, summarize or add a separate translation advance action.

### Appearance and input

- During play, clicks and keys reach the game, including controls beneath the overlay. Use explicit editing mode for positioning and resizing rather than intercepting normal play.
- Preview changes over the game. Let the player adjust the panel and speaker position, size, font, text and background colors, and opacity. Remember these choices for the game.
- Follow the displayed game content when the window moves, resizes, changes display scaling or changes monitors. Let the player adjust the existing layout if the game itself rearranges its interface.

### Edge Cases

- Hide the panel when the original dialogue box disappears or a game menu obscures it. Do not draw English over a save slot, a hidden interface or a scene without dialogue.
- On return to the same entry, restore its translation without another request when it is still valid. If the game moved on, show only the current entry.
- An empty region or failed translation must not leave an opaque blank panel over the original indefinitely. Reveal the original on failure, and keep error messages out of the game's input path.
- Never draw game text over unrelated applications. If exclusive fullscreen prevents the overlay from appearing, recommend windowed or borderless play.
