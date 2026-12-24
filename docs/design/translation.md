# Translating dialogue in context

Builds on: [Meaning and voice](overview.md#meaning-and-voice), [What the player knows](overview.md#what-the-player-knows) and [Privacy and control](overview.md#privacy-and-control).

## Summary

VNTranslator uses the current Japanese entry, the speaker label and the relevant part of the conversation to produce English the player can read without knowing Japanese.

## Goals

Preserve the clues a Japanese reader has, including changes in how characters speak to each other. Leave the same questions unanswered.

## Player Experience

A character asks where Misaki went. Someone mentions the basement. The next question, `まだ戻ってないの？`, concerns Misaki's return. If you encounter the same question without that conversation, “Still not back?” leaves the subject open instead of introducing Misaki.

## Rules

### Interpret the entry

- Translate what the speaker said, not what a more articulate speaker might have said. Four repetitions of “I'm scared” are not one “I'm terrified”. A normally polite speaker can still shout a blunt command.
- Keep who did what, to whom and under what conditions. “Only two people may enter” cannot become “At least two people must enter”. Preserve exceptions, threats and negation even when English needs more room.
- Use the form of address in the current Japanese. A familiar nickname, a surname with an honorific and a title may refer to the same person without being interchangeable.
- When Japanese leaves information implicit, use the recent conversation only as far as it establishes that information. Restructure the English rather than naming an unknown person. Do not append an explanation of the ambiguity.

### Use conversation context

- Use a limited stretch of recent Japanese speech and narration from the current conversation. The player need not choose its length. Earlier English can guide phrasing but cannot establish a fact missing from the Japanese.
- Carry the conversation across a change of scenery when it continues. Drop unrelated context after a known new game, reload or route change. If the connection is uncertain, use less context rather than filling gaps from translation history.
- Keep game glossary spellings independent of story progression. A known name is not permission to identify a masked speaker or apply a later revelation to an earlier scene.
- A menu label, a set of possible choices or the text of a note translated on request is not a line a character just spoke.

### Edge Cases

- If the source is incomplete because recognition failed, leave the missing words unknown. Do not repair the plot by guessing what happened.
- If the provider refuses or fails to translate the passage, keep the original accessible and report the failure. Never present a summary, a softened substitute or the last successful translation as the new entry.
