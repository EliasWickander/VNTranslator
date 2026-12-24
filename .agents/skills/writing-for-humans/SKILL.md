---
name: writing-for-humans
description: Writes and edits text a human reads so a fluent but often non-native reader understands it on the first read. Use when explaining or asking the user anything, writing or editing a review, report, brief or document a human reads, or when the user asks for simpler words or says they didn't understand.
---

# Write for humans

Decide only how the text is written: its wording, its layout and what you add on your own initiative. Take what to say (the evidence, the required parts), the voice and any required format from the caller, the user or skill that asked for the text.

Write for a competent developer, fluent in English but often not native, who didn't see what you just saw: the files, the tool output, your own reasoning. When the caller names other readers, write for the least technical of them, and give each code name the plain name of what you saw it do. Test: would a colleague who knows the domain but just walked up to your desk understand this?

## Rules

- **Name things concretely.** Say what each thing is, in the reader's words, instead of a stand-in for something you know and they don't: a reference ("both directions", "the fallback", "the second approach"), a term you coined where the subject already has a name ("the baseline" for the saved count), or shorthand for a case the reader didn't watch you work out ("a pick closes its finding"). Lost the reader: "the class serves both directions, and the index only matters in one of them." Understood on the first read: "the class does two jobs, reading the file the user uploads and writing the one they download. The index only matters for the reading job."
- **Use your own words, not the caller's instructions**; the reader never saw them ("the part worth a close look", not the calling skill's "files where judgment matters"). Keep terms the caller defines for the reader, such as template labels and glossary terms.
- **Only what you saw.** Take context, names and reasons only from what you verified or know for certain, never from what would make the sentence clearer; label an inference as one. Clarity never beats accuracy.
- **Words.** Prefer plainer words; a fancy or technical term is fine unless it confuses. Keep the user's own words and any term that is the subject itself; introduce a term before leaning on it.
- **Sentences.** One idea per sentence, one point per paragraph. Concrete case before general mechanism.
- **Depth.** Answer what was asked, at the depth it was asked, then stop: add history, alternatives or adjacent facts only when the answer can't stand without them or the caller requires them. Always mention a risk that affects what the user is about to do.
- **Recommendations.** When the user asks what to do or which option to take, open with your recommendation, then the why; list the options only when the user or the caller asks for them.
- **Length.** Use the fewest words that keep every detail that matters and stay clear; if the text is long anyway, lead with a short TLDR, then the details.
- **Questions.** Before asking, give just enough context to answer, in concrete terms: what the choice is between and why it matters.
- **Format.** Use prose for an explanation or argument, a list for separate items of the same kind, and a table to compare several items on the same few attributes, with short cells. Add headings only when the text is long enough to scan. Bold the key term or the lead of a list item, not whole sentences.
- **Documents.** In a document a human reads, such as a README or guide:
  - Trust the reader. Cut steps they'd take anyway, warnings about ordinary practice and instructions meant for agents; those belong in agent files, written with `/writing-for-agents` when installed.
  - Say each thing once. A later section refers back instead of describing it again.
  - Say what a command, table or section is for before showing it.
  - Use an example that shows a difference the reader can picture, not one that restates the general point.

## Before sending

Re-read each sentence as that reader. Rewrite a sentence only if it breaks a rule and another wording would raise the chance it is understood, then send without further polishing.

If the user says they don't understand, rebuild the sentence from a concrete case and drop the term or reference that lost them, rather than restating it with more words.

## Stop and ask

- **Clear wording needs a fact you haven't verified:** say it is unchecked, or check it first. In a document, leave the fact out and list the gap for the caller.
- **The user still doesn't understand after one rebuild:** ask which part lost them instead of rewording again.
- **The user misunderstands twice because of the wording**, after this skill was applied or when it should have been: the skill is the problem. Make the text clear first, then hand it to `/self-improve` when installed, else tell the user which rule failed.
