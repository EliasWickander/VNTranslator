# Game compatibility

Builds on: [Beyond the first game](overview.md#beyond-the-first-game) and [Privacy and control](overview.md#privacy-and-control).

## Summary

VNTranslator targets readable game windows on Windows 11, including games displayed through an emulator or streaming application. A game does not need its own translation integration to use the dialogue overlay.

## Goals

Let players use their existing game setup without needing to identify the engine or modify the game installation.

## Player Experience

You select a game running in a window. English appears in its dialogue box. You can move the window to another monitor without marking the text again. The game's own controls still advance the story.

## Rules

### Playing in a window

- Prioritize windowed and borderless play. Use only the selected window, even when the game is playing through another application. Do not require a console integration or control the emulator.
- Use local text recognition and a dialogue overlay when there is no verified integration. The player need not select an acquisition method or understand the game engine.
- A change in monitor, display scaling or window size does not by itself create a new game profile. A genuinely different arrangement of story text can use another layout.

### Edge Cases

- If exclusive fullscreen prevents capture or display, explain the limitation and recommend switching the game to windowed or borderless mode. Do not change modes on the player's behalf.
- If the selected window cannot be read, do not capture the desktop instead. If several games share a host window, ask the player to identify the game when the profile is uncertain.

## Scope of future integrations

Direct game text and native replacement are separate possibilities, not requirements for compatibility. Where a verified integration supplies visible Japanese text but cannot display English, the dialogue overlay remains the presentation. Prefer native replacement only where verified for that game. Neither capability permits reading future dialogue or changing game progression.
