# Text recognition and layouts

Builds on: [Reading and choosing](overview.md#reading-and-choosing), [What the player knows](overview.md#what-the-player-knows) and [Privacy and control](overview.md#privacy-and-control).

## Summary

VNTranslator reads the story text visible in the selected window and distinguishes a new dialogue entry from a line break, a pause or an unchanged screen.

## Goals

Read each entry once, in order, without treating a poster, a save button or part of a sentence as a new speaker's words.

## Player Experience

A character speaks across three lines. You see one translation. The next entry is narration, so the character's name disappears. In a later scene, paragraphs accumulate on the screen and the earlier English stays in place as each new paragraph appears.

## Rules

### Identify story text

- Recognize the current layout from the game's configured layouts. Read the dialogue region and any speaker region separately. Do not use the last speaker label when the current one is blank.
- Treat visible pronunciation guides as evidence about how to read the main text, not as another line of speech. Never use the voice track as a text source.
- Prefer leaving uncertain background writing untranslated to inserting it into the conversation. The player can request screen translation for a sign or a menu.
- A menu over the dialogue box is not a new entry, even when some Japanese remains visible behind it.

### Identify a complete entry

- Where the game signals completion, wait for that signal. Otherwise use how the text settles in that game. Neither punctuation nor a line wrap by itself ends the entry.
- A pause in `彼女は……` can be followed by `もう死んでいた。`. If an apparent ending proves to be a pause, replace the partial reading with the complete entry, not a translation of only the added words.
- While the entry remains unchanged, do not request it again. A visible transition to another entry or a changed speaker can establish a repetition even when the Japanese words are identical.

### ADV and NVL

- In ADV, treat the replacement text as the next entry. Do not include the replaced text as part of the new Japanese source.
- In NVL, translate new entries as they appear. Retain earlier paragraphs on the same page without resubmitting the page for translation. Clear those paragraphs when the game clears the page.
- When a game switches between configured layouts, follow how the active layout presents text. The player can mark a previously unseen layout without replacing the existing one.

### Edge Cases

- If no text is detected, leave the original visible. Do not fill an empty box with the previous entry.
- If recognition detects a problem, retry automatically only while the original entry remains visible. If it disappears, stop retrying it and follow the current screen.
- If the problem persists on the same entry, reveal the original and show a brief noninteractive error. Do not ask the translator to invent missing text.
- A plausible misreading may go undetected. The recognized Japanese is the text the player can compare with the English in translation history; it is not a verified transcription.
