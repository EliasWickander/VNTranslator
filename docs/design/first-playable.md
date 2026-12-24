# First playable experience

Builds on: [First playable experience](overview.md#first-playable-experience), [Translation rules](overview.md#translation-rules) and [Privacy and control](overview.md#privacy-and-control).

## Summary

Read the opening of *Secret Game -Killer Queen- DEPTH EDITION* in English while playing the Windows edition normally. This first version uses manual setup, local text recognition, cloud translation and a dialogue overlay.

## Goals

- Read dialogue and narration for 30 minutes without routinely leaving the game to request, copy, position or advance a translation.
- Follow who is speaking and what they mean without knowing Japanese or seeing information from later in the story.

## Player Experience

You launch the game in a window, select it in VNTranslator and mark the dialogue region and speaker label. You advance a conversation with the game's usual controls. When the next entry starts, the previous English disappears. Once the Japanese entry is complete, you see its translation in the same part of the game. You can turn translation off to see the original and back on to read the current entry.

## Rules

### Start reading

- Use a graphical interface to select the running window and mark the dialogue region. Mark a separate speaker region only if the game shows speaker labels. A marked region without a speaker label on the current entry does not make the previous speaker the narrator.
- Support windowed and borderless play. Recommend instant or maximum game text speed where available, but do not require it or change the game's settings.
- Use the player's cloud provider credentials. The player does not have to tune translation instructions or supply a list of names before reading.

### Recognize the current entry

- Treat wrapped lines as part of one dialogue entry. Wait for the game's completion signal when available; otherwise judge completion from text stability. A punctuation mark alone does not establish completion.
- If more text appears after an apparent ending, replace the partial reading with the translation of the complete entry, not a separate translation of the suffix.
- Leave an unchanged entry alone. Treat an observable change of speaker or a new dialogue transition as a new entry even when the words repeat. Do not repeatedly request the same translation just because the text remains visible.
- Translate the speaker label separately from the dialogue. Keep a name's reading consistent during the session, using visible pronunciation information where readable. Do not include pronunciation text as extra dialogue.
- Use recent Japanese dialogue and narration from the current conversation, not just the last sentence. Apply the overview's translation rules to the speaker label and text together.

### Display the translation

- Cover the original text with a replacement panel in the marked region. Leave the game in control of clicks and keys, including controls beneath the overlay.
- When the entry changes, immediately clear the old English. Keep the panel blank while waiting, without a spinner, flashing the new Japanese or animating the English character by character.
- Show the complete translation at once. Wrap it, expand the panel or reduce the font within readable limits rather than dropping words or requiring a separate advance action.
- If the game advances before a translation arrives, never show that result over the new entry. This also applies during skipping and automatic progression.

### Pause and resume

- Turning translation off hides the overlay and stops recognition and new requests. It stays off until the player turns it back on or closes the game. Turning it back on resumes with the text now visible, not a queue of missed entries.
- Minimize the game or focus an unrelated application to suspend automatic translation. Keep English off unrelated windows. Resume on return only if translation is enabled.
- If the selected game closes, remove its overlay and stop processing its window.

### Edge Cases

- If no text is detected, leave the game visible. If recognition detects a problem, retry automatically only while the original entry remains visible. If the game advances, read the new entry instead. If the problem persists on the original entry, reveal it and show a brief, noninteractive error. Do not guess missing text.
- If capture or cloud translation fails, keep the original accessible and report the failure without interrupting game input. Offer the relevant recovery action, such as retrying or correcting credentials. Never substitute an earlier entry for a failed one.
- If an untranslated choice would prevent continuing the opening session, provide basic on-demand screen translation for it. Show the visible options in order, leave selection to the game and dismiss the result on request or when the screen changes. Do not add these options to the conversation as spoken dialogue.

## Reading speed

Measure the wait from the player's advance to the displayed English and, separately, from the complete Japanese entry to the displayed English. The second interval includes recognition, translation and display. The targets for new entries are under 500 ms for a typical entry and under one second for most entries. Record misses rather than accepting an inaccurate translation to meet a target.
