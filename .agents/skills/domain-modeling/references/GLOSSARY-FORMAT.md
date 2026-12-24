# GLOSSARY.md Format

## Structure

```md
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**Quest**:
{A one or two sentence description of the term}
_Avoid_: Mission, job

**Objective**:
One step a **Quest** requires before it completes.
_Avoid_: Goal, task

**Reward**:
What a player receives for completing a **Quest**.
_Avoid_: Loot, prize
```

## Rules

- **Be opinionated.** When multiple words exist for the same concept, pick the best one and list the others under `_Avoid_`.
- **Keep definitions tight.** One or two sentences max. Define what it IS, not what it does.
- **Bold other glossary terms inside a definition.** When a definition mentions another term, write it as `**Quest**`, and let the sentence around it say how the two relate.
- **Only include terms specific to this project's context.** General programming concepts (timeouts, error types, utility patterns) don't belong even if the project uses them extensively. Before adding a term, ask: is this a concept unique to this context, or a general programming concept? Only the former belongs.
- **Group terms under subheadings** when natural clusters emerge. If all terms belong to a single cohesive area, a flat list is fine.

## Single vs multi-context repos

For multiple contexts, `GLOSSARY-MAP.md` lists each context, where its glossary lives and how the contexts relate. For example:

```md
# Glossary Map

## Contexts

- [Combat](./Docs/Design/combat/GLOSSARY.md): units, damage, and how fights resolve
- [Economy](./Docs/Design/economy/GLOSSARY.md): currencies and how players earn and spend them
- [Progression](./Docs/Design/progression/GLOSSARY.md): quests and their rewards

## Relationships

- **Combat → Economy**: a kill in Combat earns an Economy currency
- **Progression → Economy**: a **Reward** pays out Economy currencies
- **Combat ↔ Progression**: an **Objective** can require a kill in Combat
```
