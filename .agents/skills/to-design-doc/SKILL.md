---
name: to-design-doc
description: "Writes a user-facing design document for a feature, as the source of truth for what the feature does, and links it from the project's overview design doc. Use before writing or changing a feature's design doc, whether the user asked for it or agreed to it. Do not use for implementation specs; use `/to-spec` for those."
---

Edit only the design doc, the overview, and the glossary. This skill authorizes no Git writes.

Use the paths the user names (including `overview:`), then the project's Documentation (design-doc folder) and Domain Knowledge (overview and glossary) guidance, then repository evidence. Only as a last resort use `docs/design/` at the root, and for the glossary the root `GLOSSARY-MAP.md` when present (to find the feature's context), else `GLOSSARY.md`; ask if the context is unclear. **End users** are the people who use the product: players, customers, or people who author content or config.

## Process

1. **Gather context.**
   - Update an existing feature doc in place. Resolve and preserve its `Builds on` references even when they alone identify the overview. Ask about conflicting or unresolved references before editing.
   - Read the overview and glossary when present, and use the glossary's terms.
   - Read every other design doc that overlaps this feature.
   - Search the source code for shipped behavior the design contradicts or already settles.

2. **Find the gaps.** Walk every rule topic and the template's Edge Cases against what the conversation settled. For each end-user action, also check what the end user sees or hears when it succeeds, is rejected, or is interrupted. An inference, a default you would pick, or a recommendation the user never answered is a gap. So is a contradiction with another design doc, unless the user already decided to change that doc's rule; then propose the matching edit to it.

3. **Close the gaps.** If there are any, ask about them before writing: with `/grill-me` if installed, else in rounds, each with your recommended answer. For every term the design adds or changes, run `/domain-modeling` if installed, else add the term to the glossary with a one- or two-sentence definition. Do not reopen decisions already made. In the questions:
   - Recommend a starting default for numbers only real use or playtesting can settle.
   - When shipped code already settles a gap, say so and recommend the code's behavior.
   - If the user defers a gap, leave that behavior out of the doc and list it in the report.

4. **Write the doc** as `<feature-name>.md` in the design-doc folder, using [the template](assets/design-doc-template.md) and Writing Rules. If the design covers more than one feature that could ship on its own, write one doc per feature. If writing reveals a new gap, close it as in step 3 before saving.

5. **Link it from the overview**, when there is one. Edits to the overview follow Writing Rules.
   1. Find the overview section that owns the feature. If none fits, add a `##` section with a one-to-three sentence summary.
   2. At the end of that section, add a link in the format the overview already uses, else `` Full design: `<design-doc path>` ``.
   3. If the doc changes a rule that the overview states, update that sentence to match.
   4. Never delete or condense existing overview content. Propose trims in the report.

6. **Check** that every rule traces to something the user said or accepted, that nothing contradicts `AGENTS.md`, that nothing contradicts another design doc beyond the proposed edits, that nothing contradicts the overview beyond the step 5 edits, and that an agent with only this doc, the overview, and the glossary could explain the feature to an end user.

7. **Report** with this template:

   ```markdown
   **Design doc:** `<path>` (created | updated)
   **Overview edits:** made: <edits>; proposed: <edits>; or None
   **Glossary:** <terms added or changed, or None>
   **Other design docs:** <proposed edits, or None>
   **Deferred behavior:** <behavior left out of the doc, or None>
   **Missing helpers:** <helper needed and fallback used, or None>
   ```

   If you updated a doc that already has a spec, add that the spec may be out of date and offer to update it. When `/to-spec` is installed, end with this label and prompt, to paste into a new thread:

   "Write the spec in a new thread:"

   ```
   /to-spec <design-doc path> [overview: <overview path>]
   ```

   Fill in project-relative paths. Include `overview:` whenever there is an overview, even one named only by the user; otherwise omit the bracketed part.

## Writing Rules

Follow `/writing-for-humans` when installed for the wording of the doc, the questions and the report; the template and the rules below take precedence.

- **End-user perspective.** Describe what end users see, decide, and experience. Use domain verbs (buy, place, send) over input verbs (click, drag), unless the input itself was decided.
- **Product terms only.** Use the names end users see; leave out code names: classes, components, networking or event types, data types, or packages. Describe rejections as what the end user sees.
- **Decisions only.** Write only what the user decided or accepted, as the current decision: no open questions, placeholders, guesses, reasons, alternatives, or history.
- **Checkable.** Two readers must agree whether a rule holds. Replace vague words (smooth, fair, intuitive, quickly) with a number, a property, or an observable outcome.
- **No magic numbers.** Every number is a property with a default, or a fixed rule.
- **Self-contained.** No "as discussed", and no comparison to another product in place of a rule. Use glossary terms, one name for each thing throughout. A term the glossary lacks is a gap.
- **Minimal.** Never say the same thing twice. Omit template sections with nothing to say.

<rule-example>
Bad:
- Healing potions should be easy to use but not overpowered.

Good:
- A player can drink a healing potion to restore `PotionHealthToAdd` health.
- A player can drink at most one potion every `PotionCooldown` seconds.
</rule-example>
