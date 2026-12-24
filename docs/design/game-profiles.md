# Game profiles

Builds on: [Getting started and returning](overview.md#getting-started-and-returning), [What a game remembers](overview.md#what-a-game-remembers) and [Privacy and control](overview.md#privacy-and-control).

## Summary

A game profile lets the player set up translation once for a particular visual novel, even when several novels run in the same application.

## Goals

- Start reading without knowing the engine, screen coordinates or recognition settings.
- Return to a familiar game without selecting its window or marking the same text again.

## Player Experience

You launch a game as usual, open the library and select its window. At an ordinary conversation, you see outlines around the dialogue and speaker label. You adjust one outline, check the English preview and confirm. The next time VNTranslator recognizes this game, the dialogue appears in the same place without a setup prompt.

## Rules

### First visit

- Show configured games and whether each is running or being translated. Selecting a profile gives access to its layouts, appearance, translation history and game glossary; it does not launch the game.
- For a new game, let the player choose a running window. Ask for an ordinary dialogue scene before suggesting regions. Recommend maximum or instant text speed without changing the game.
- Show proposed regions on the game itself. Let the player mark missing regions or adjust incorrect ones before accepting the layout. A game without speaker labels needs only a dialogue region.
- Show the English result against the game. Remember the confirmed layout and appearance for this game, not for every application that happens to display it.
- Target less than one minute from selecting a window showing ordinary dialogue to confirming a working layout.

### Returning to a game

- When a single configured game is identified without ambiguity, start translation from its profile. Do not ask the player to confirm unchanged regions on each launch.
- Keep each game's layouts, appearance, translation history, game glossary, translation cache and usage separate. Changing the global translation provider does not require editing individual profiles.
- Let the player add a layout when a new presentation appears, without reconfiguring the layouts already recognized. Use the matching layout when it returns.

### Managing a profile

Show what each action will remove and require confirmation before changing anything. Warn explicitly if manual corrections will be lost. These actions never change the game installation or its saves.

| Action | What changes for this game | What stays |
|---|---|---|
| Reset configuration | Remove configured layouts and appearance settings. | Translation history, translation cache, game glossary, manual corrections and usage records. |
| Clear translations | Delete translation history and the translation cache. | Configuration, game glossary, manual corrections and usage records. |
| Reset game glossary | Remove automatically learned terms. Stop reusing translations that depended on those terms. | Configuration, history, unaffected cached translations, manual corrections and usage records. |
| Remove game profile | Delete the profile and all its data, including manual corrections and per-game usage records. | Other games' profiles and global settings. |

Resetting the game glossary does not rewrite past dialogue or trigger paid requests. See [Translation cache](translation-cache.md#edge-cases) for when affected entries are translated again.

### Edge Cases

- If automatic detection cannot locate the text, let the player mark the regions manually. Do not require a guess at the game engine.
- If two games share an emulator or streaming window and the title cannot be identified reliably, ask the player to choose. Do not load another game's terminology or history just because the window is familiar.
- If several configured games are running, ask which to translate. Only the selected game has an active translation session.
- If the window cannot be read, explain the capture limitation. Do not substitute a different window or a desktop image for the preview.
