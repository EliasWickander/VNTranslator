# Translation history

Builds on: [What a game remembers](overview.md#what-a-game-remembers), [Controls and settings](overview.md#controls-and-settings) and [Privacy and control](overview.md#privacy-and-control).

## Summary

Translation history is the player's searchable record of dialogue and narration for one game. It is separate from the game's own backlog and the translations available for automatic reuse.

## Goals

Reread a conversation, inspect the Japanese source of an unexpected translation and correct a recurring mistake without leaving the game to use another translator.

## Player Experience

A name looks different from the one you remember. You open translation history over the game, search for an earlier occurrence and compare the Japanese and English. You correct the name in the game glossary and return to play. Later entries use the correction.

## Rules

### Reading history

- Open and close translation history with its shortcut during play. Also make it available from the game's profile. Do not replace or operate the game's own backlog.
- Keep the speaker label where present, recognized Japanese and corresponding English together. Keep prior sessions available for that game without treating them as the current conversation.
- Preserve separate occurrences of intentionally repeated dialogue, including translations drawn from the translation cache. Do not create additional occurrences simply because an entry stayed on screen.
- Opening an earlier entry for review does not load a game save or move the current conversation back to that point.

### Correcting a translation

- Retry text recognition only while the original entry is still visible in the selected game. Once the player advances, do not use the new screen to reread an older entry.
- The player can manually correct the Japanese text of any saved entry, including one no longer on screen, and request a new English translation.
- A request for a new translation uses the selected entry's Japanese text and the current model, not the cached English. It does not retranslate the rest of the history.
- For a recurring name or term, make a [game glossary correction](game-glossary.md#player-corrections) instead of editing each occurrence.

### Edge Cases

- A regenerated translation of an earlier entry must not reveal facts learned later or replace unrelated live dialogue.
- A translation failure is not a new English reading. Report the failure without substituting another entry or taking control of the game.
- History stores text, not screenshots. If the game advances during a recognition retry, do not overwrite the selected entry with text from a different entry.
