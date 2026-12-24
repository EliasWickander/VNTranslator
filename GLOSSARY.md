# VNTranslator

VNTranslator presents a visual novel's Japanese text in English as the player advances through the story.

## Language

### Playing a game

**Game profile**:
The settings and saved translation data for one visual novel, shared across its **Translation sessions**. Two games running in the same emulator are still different games.

**Translation session**:
The period when VNTranslator is associated with one running game. Only the selected game can translate, but each running game keeps its own on or off setting until it closes.

**Layout**:
The arrangement of story text and **Speaker labels** on the game screen. A game can use different layouts for different scenes.

**Dialogue region**:
The part of a **Layout** where the game displays dialogue or narration.

**Speaker label**:
The name or description the game shows for the current speaker, including labels such as “???” or “Mysterious Man”. It need not identify a known character.

**Speaker region**:
The part of a **Layout** reserved for the **Speaker label**. It can be empty during narration even in a game that normally names its speakers.

**Dialogue entry**:
One unit of speech or narration the game presents as a whole. It can span several lines, contain several sentences or end mid-sentence.
_Avoid_: Line, sentence

**ADV**:
A **Layout** in which each new **Dialogue entry** replaces the previous one in a dialogue box.

**NVL**:
A **Layout** in which successive **Dialogue entries** accumulate on a page until the game clears it.

**Choice**:
One of the alternatives the game presents for the player to decide how the story proceeds. A menu command such as “Load” is not a choice in this sense.

**Dialogue overlay**:
English text drawn over the game's **Dialogue region** and, where present, its **Speaker label**. The game retains its original text and controls.

**Native replacement**:
English text displayed by the game itself in place of the Japanese text, rather than in a **Dialogue overlay**.

**Screen translation**:
A one-time translation of visible Japanese text in the selected game window, including text outside the **Dialogue region**.
_Avoid_: Desktop translation

**Text recognition**:
Reading Japanese characters from the selected game window. A recognition error changes the Japanese source before any translation takes place.

**Translation provider**:
The cloud service or local software that translates the recognized Japanese into English using the selected model.

**Monthly spending limit**:
An optional threshold for the estimated cost of all cloud translations requested through VNTranslator in a month. It is not a cap on the bill from a **Translation provider**.

### What the translator remembers

**Conversation context**:
The recent speech and narration relevant to interpreting the current **Dialogue entry**. It represents the current conversation, not everything the player has ever read.

**Game glossary**:
The names, readings, forms of address and recurring terms established for a particular game, including the player's corrections. It records language, not plot events.

**Translation history**:
The player's record of encountered **Dialogue entries** and their translations, including intentional repetitions.
_Avoid_: Backlog (the game may have its own backlog)

**Translation cache**:
Previously translated text available for reuse when the source, **Conversation context** and relevant **Game glossary** entries still match. Identical Japanese text alone does not establish a match.
