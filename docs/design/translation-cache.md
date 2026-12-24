# Translation cache

Builds on: [What a game remembers](overview.md#what-a-game-remembers) and [What the player knows](overview.md#what-the-player-knows).

## Summary

A game can reuse a previous translation across sessions when it still fits the current dialogue. Reuse avoids another translation request without erasing repeated dialogue from the player's reading history.

## Goals

Let players reread a familiar passage without paying again for the same translation or importing an interpretation from a different route.

## Player Experience

You open the save menu and return to the same conversation. The English returns without another request. Later you see the same Japanese question in a different conversation. The English reflects the person being discussed now, not the one in the save you just left.

## Rules

- Look for a reusable translation in the current game only. The recognized Japanese, relevant conversation context and applicable game glossary entries must still match. Matching text alone is insufficient.
- On a match, present the translation without a new provider request. An intentional repetition is still another occurrence in translation history.
- An entry that remains visible is not another occurrence. Reopening an unobscured view of the same entry does not turn menu navigation into dialogue.

### Changing providers or models

- Keep using matching translations after a provider or model change. The new selection applies to new requests. Switching alone neither sends previous text to the new provider nor incurs a new translation charge.
- To translate one entry with the current model, request a new translation from [translation history](translation-history.md#correcting-a-translation). This bypasses the cached result for that request.
- To translate passages again as they appear, clear the game's translation cache. The [Clear translations](game-profiles.md#managing-a-profile) action also deletes translation history. Clearing stored translations does not request replacements in advance.

### Edge Cases

- After a reload or a fresh start, never import an old conversation merely to obtain a match. If a previous interpretation depends on a missing clue, translate from the current evidence instead.
- If the Japanese source is corrected, do not reuse the translation of the misread source for the corrected text. If an applicable glossary correction changes, stop reusing identifiable affected translations.
- Invalidating a translation does not itself initiate a paid request or erase the player's record of reading that entry. Reconsider the translation when the entry is encountered again or the player requests it.
