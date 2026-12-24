# Translating choices

Builds on: [Reading and choosing](overview.md#reading-and-choosing), [Translation rules](overview.md#translation-rules) and [Privacy and control](overview.md#privacy-and-control).

## Summary

When a game asks the player to make a choice, English appears on the original options. The game still controls which options are available and how to select them.

## Goals

Let the player compare the options in context without moving the pointer to a separate list or receiving advice about the outcome.

## Player Experience

The game offers three options: go help, wait here or escape alone. You read each in English where the Japanese appeared and select the middle button using the game's controls. The translations disappear when the game leaves the choice.

## Rules

- Translate the visible options together, preserving distinctions such as who acts, who receives help and whether someone acts alone.
- Keep the original order and position of each option. Show its English over the corresponding button, not in the ordinary dialogue panel.
- Leave selection, confirmation and timing to the game. Do not introduce a second selection step, recommend an outcome or select an option for the player.
- Do not treat the possible actions as events that occurred or as spoken dialogue in the next conversation.

### Edge Cases

- Timed choices follow the same rules. Translation does not stop the game's timer or prevent the player from acting while waiting.
- If the options change or disappear, remove the old translations. A late result must not cover the next choice or scene.
- If automatic recognition misses the choice, the player can request screen translation. If translation fails, leave the original options accessible and report the problem without blocking input.
