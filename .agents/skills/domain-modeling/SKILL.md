---
name: domain-modeling
description: Builds and sharpens a project's domain model. Use when discussing project terminology, or writing or editing a GLOSSARY.md.
---

# Domain Modeling

Actively build and sharpen the project's domain model as you design: challenge terms, invent edge-case scenarios, and write the glossary down the moment terms crystallise. Use this skill when changing the model; reading `GLOSSARY.md` only for vocabulary needs no skill.

## File structure

Use the glossary named by the project's Domain Knowledge guidance. Otherwise read the root `GLOSSARY-MAP.md` if present to find the relevant context, or use the root `GLOSSARY.md`. Ask if the context is unclear. Throughout, `GLOSSARY.md` means the resolved glossary. Create it only when the first term is settled.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in `GLOSSARY.md`, call it out immediately. "Your glossary defines 'objective' as one step of a quest, but you seem to mean the whole quest. Which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'player': do you mean the person playing or their character? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code completes a quest only when every objective is done, but you just said objectives can be optional. Which is right?"

### Update GLOSSARY.md inline

When a term is resolved, update `GLOSSARY.md` right there. Don't batch these up: capture them as they happen. When the task is read-only, such as a review or a question, propose the entry instead of editing. Use the format and rules in [GLOSSARY-FORMAT.md](references/GLOSSARY-FORMAT.md), and read it before the first edit in a session.

`GLOSSARY.md` holds terms and their definitions only: no implementation details, specs, scratch notes or implementation decisions.
