# VNTranslator

## Summary

VNTranslator lets someone who knows no Japanese play a Japanese visual novel in English on a Windows 11 PC. It runs alongside the game and translates the text the player can see, not voices or sound effects. The player launches and controls the game as usual.

## Goals

- Follow a conversation, tell speakers apart and make informed choices without looking up Japanese or copying text between windows.
- Read what the author wrote, including clues and deliberate omissions. A faster translation is not an improvement if it changes the meaning.
- Spend a play session in the game, not adjusting the translator. Keep technical settings out of ordinary play.

## First playable experience

The first milestone is a 30-minute reading session in *Secret Game -Killer Queen- DEPTH EDITION*. The player selects a window and marks the text regions manually. The [translation rules](#translation-rules) and [privacy and control](#privacy-and-control) apply from the start. The sections under [Everyday use](#everyday-use) describe the wider product, not prerequisites for this milestone.

Full design: [First playable experience](first-playable.md)

## Translation rules

### Meaning and voice

- Render the Japanese in natural English without rewriting the scene. Preserve facts, numbers, conditions, negation and uncertainty. Do not shorten a passage to fit the screen.
- Preserve each speaker's register, emotional intensity and changes in tone. Keep stutters, repetition, awkward phrasing, pauses and unfinished thoughts when the original uses them. Neither soften nor intensify disturbing material.
- Preserve Japanese name order, honorifics, customs and meaningful forms of address. If a speaker switches from “Tanaka-san” to “Misaki”, show the change rather than replacing both with the same name.
- Keep translator commentary, explanations and advice out of dialogue and choices.

### What the player knows

- Use recent Japanese dialogue and narration as conversation context. Resolve an omitted subject when the conversation establishes it. Otherwise use neutral wording instead of guessing an identity, gender, intention or relationship.
- Treat previous English wording as a reference for consistency, never as evidence of a plot fact. Preserve the speaker label the game actually shows: “Mysterious Man” stays anonymous even if the translator recognizes the character.
- Use only material the player has encountered. Never read ahead, pretranslate future entries, look up the plot or supply the game's title, biographies or walkthroughs to the translator.
- Start a new translation session without assuming the player resumed the last conversation. Drop context that no longer applies after a known reload, route change or new game. A background change alone does not establish a new conversation. When continuity is uncertain, use less context.

Full design: [Translating dialogue in context](translation.md)

## Privacy and control

- Translate one selected game window at a time. Read text locally from that window only. If capture fails, report the limitation rather than capturing the desktop. Discard images after recognition; do not save screenshots automatically.
- For cloud translation, send only the necessary text and relevant translation context directly to the player's provider. Keep screenshots, game files, saves, window details and unrelated desktop content on the PC.
- The player supplies their own provider credentials. Protect saved credentials with Windows credential storage. VNTranslator requires no account of its own, hosted backend, synchronization or mandatory telemetry.
- Leave game files, settings, input and progression under the player's control. Normal play requires no administrator privileges. Never advance dialogue, pause the game or choose for the player.

## Everyday use

### Getting started and returning

The player opens a small game library, selects a running window and shows an ordinary conversation. VNTranslator proposes the dialogue and speaker regions over the game. The player can correct them, preview English and save the game profile. The setup target is under a minute for an ordinary layout. A game without speaker labels needs no speaker region.

When a known game launches again, translation starts from its profile. If identification is uncertain, or several configured games are running, the player chooses which game to translate. Games sharing an emulator can have separate profiles. Profiles configure translation; they never launch games.

Switching between running games preserves each game's translation toggle. If the player turns translation off, it stays off for that game until the player turns it back on or closes the game.

Full designs: [Game profiles](game-profiles.md) · [Translation sessions](translation-session.md)

### Reading and choosing

- Recognize story text, not every sign, menu label or background decoration. Remember additional layouts as the player encounters them. In ADV, replace the previous entry. In NVL, keep earlier paragraphs until the page clears and translate only new text.
- Match the original dialogue box where practical. Otherwise cover the Japanese with a replacement panel, not a separate subtitle strip. Adjust position, size, font, colors and opacity in a live preview. Follow the game across window moves, scaling and monitor changes.
- Hide the dialogue overlay when the game hides its dialogue box or opens a menu over it. Return to the same translation when possible. Do not add menu text to conversation context.
- Translate choices together and show each over its original button in the original order. The game handles selection and timing. Timed choices follow the same rules.
- On request, translate the current screen once, including notes, rules and menus. The same shortcut dismisses the result; a changed screen clears it. Apply known terminology without adding the screen to the conversation.
- During rapid skipping, suspend unnecessary requests. During automatic progression, show only translations that still match the visible entry.

Full designs: [Text recognition and layouts](text-recognition.md) · [Dialogue overlay](dialogue-overlay.md) · [Translating choices](choices.md) · [Screen translation](screen-translation.md)

### What a game remembers

- A game profile keeps its layouts, appearance, game glossary, translation history, translation cache and usage on the PC. The game glossary records language, not deaths, route choices or concealed identities.
- Keep established name readings and distinctive recurring terms consistent. Use pronunciation printed above the main text (furigana) when readable. Keep uncertain readings provisional. Do not turn every ordinary word into a permanent term.
- In searchable translation history, compare Japanese with English, correct the source, request a new translation or correct a term. Retry recognition only while the original entry is still visible. Manual corrections take precedence. Update clear speaker labels and stop reusing affected translations. Do not automatically pay to retranslate the entire history.
- Reuse a cached translation only when the relevant context still matches, even after changing providers or models. Keep intentional repetitions in history even when the translation is reused.
- Offer separate actions to reset configuration, clear translations, reset the game glossary or remove the profile. Confirm destructive changes. Only removing the profile deletes manual corrections.

Full designs: [Game glossary](game-glossary.md) · [Translation history](translation-history.md) · [Translation cache](translation-cache.md)

### Controls and settings

- Closing the main window leaves VNTranslator in the system tray. Starting with Windows is optional and off by default. Do not keep processing the screen when inactive.
- Provide four configurable shortcuts: toggle translation, translate the screen, open or close translation history, and edit the overlay. Each can be disabled. Keep them local to the selected game or VNTranslator's interface.
- Keep provider and model choices global. Offer setup instructions, a recommended model and a connection test. Do not require prompt or model tuning.
- Show estimated costs and offer one optional monthly spending limit across all cloud providers and games. At the limit, suspend new paid requests. Matching cached translations and local translation remain available.
- Start with cloud translation and support local translation as a later option. Preserve the same reading experience regardless of provider.

Full designs: [Desktop controls and settings](settings.md) · [Translation providers](translation-providers.md)

## Beyond the first game

Support windowed and borderless games first, including readable emulator and streaming windows. Where exclusive fullscreen prevents capture or display, recommend a supported window mode. The intended distribution runs from an extracted folder without a separate development environment.

The dialogue overlay remains the fallback. Prefer direct game text or native replacement only for verified, compatible integrations. Exact reconstruction of the original panel, character profiles and long-term narrative memory are possibilities to evaluate, not promised features.

Full design: [Game compatibility](game-compatibility.md)
