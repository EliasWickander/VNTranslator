# Translation sessions

Builds on: [Getting started and returning](overview.md#getting-started-and-returning), [Controls and settings](overview.md#controls-and-settings) and [Privacy and control](overview.md#privacy-and-control).

## Summary

A translation session follows one running game. Translation can stop temporarily without losing the association between the game and its profile.

## Goals

Let the player leave the game, skip scenes or reveal the original Japanese without having to set up translation again.

## Player Experience

You turn translation off to inspect the original dialogue. You advance twice and turn it back on. English appears for the entry you are reading now. When you switch to another application, no game text follows you there.

## Rules

### Session controls

| Player action | What happens |
|---|---|
| Start a session | Translate the visible entry. Start with fresh conversation context, even if prior sessions have saved translations. |
| Toggle off | Remove translations, stop text recognition and send no new translation requests. Keep the session and its existing context. |
| Toggle on | Resume at the visible text. Do not translate a backlog of entries that passed while off. |
| Minimize the game or focus an unrelated application | Suspend automatic recognition and new requests. Keep translations off unrelated windows. |
| Switch translation to another running game | Remove the previous game's overlay and stop processing its window. Only the selected game can translate. |
| Return to a game that is still running | Resume at the current entry only if translation was enabled for that game. If it was off, keep it off until the player turns it on or closes the game. |
| Close the game | Remove its translations and stop processing its window. The next launch starts a new session, not the old session's off state. |

### Progression

- Follow the game's own pace. Do not send input to slow down automatic play or advance a completed translation.
- During rapid skipping, suspend unnecessary requests. When skipping stops, translate the current entry rather than working through the skipped ones.
- Retain only conversation context that still applies. In particular, turning translation back on does not establish that a missing stretch of dialogue continued the same conversation.

### Edge Cases

- Show a response only if it still belongs to the visible entry in the selected game and translation is enabled. A late response from another game must not restore its overlay or appear in the selected game.
- Losing focus does not undo the player's off setting. Closing VNTranslator's main window to the tray does not end the game's session.
- If the selected window can no longer be captured, report the problem without switching to another running game.
