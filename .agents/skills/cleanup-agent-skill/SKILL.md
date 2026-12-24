---
name: cleanup-agent-skill
description: Rewrites a verbose agent skill to the shortest form that still makes the agent do the same thing. Use when asked to clean up, trim, or shorten a skill or SKILL.md file.
---

# Clean Up an Agent Skill

## Workflow

1. **Read the skill.** Read the target `SKILL.md` and every supporting file it references. If the user did not name a skill, ask which one. A skill listed in `skills-lock.json`, or one the instructions say comes from another repository, is shared: change it only in its source repository. For an installed copy, give the cleanup as a proposal for that source.

2. **Write down the contract.** List what the skill must keep doing:
   - the trigger terms in `description`
   - each workflow step and its order, or each rule when the skill has no workflow
   - the output format
   - each stop condition
   - each permission, approval gate and handoff

3. **Cut line by line.** For each sentence, ask: would the agent running this skill act differently without it? Another file stating it makes the answer No only if the agent has loaded that file at this point or earlier; a skill used in a later phase does not count, and neither does a skill this one doesn't require, since it may not be installed. A reason or example that tells the agent what to look for, how carefully, or who reads its output counts as Yes, even when the instruction it supports stays.
   - No: delete it, unless a kept sentence relies on it for a name, path, or term.
   - Yes, but it takes more words than needed: shorten it.
   - Yes, and it repeats content another skill or instruction file owns: replace it with a link to that file, or with the owning skill's name (`/name`) when the owner is another skill, unless this skill must work when installed alone and needs the instruction at that decision; then keep it. Link only to files inside this skill's own folder.
      A shortened sentence or link must ask for exactly the same actions; one that points to a rule doing more changes behavior.

   Follow the Rules of `/writing-for-agents` when installed for the wording of every sentence you shorten.

4. **Check the contract.** Compare the result against the list from step 2. Restore anything that was lost. Do not apply a change to `name`, the contract, or what the agent does; list it for the user instead.
   Then map every cut to the sentence that still states the same instruction, under the step 3 test; restore any cut you cannot map.

5. **Summarize** in this format:

   ```markdown
   ## Cleanup: <skill name>

   <lines before> → <lines after> lines

   ### Cut
   - <what was removed or shortened> — <file and sentence that still state it, or why the agent acts the same>

   ### For your decision
   - <change that would alter the contract> — <what it would change>
   - <sentence kept because you can't tell> — <how cutting it might change what the agent does>
   ```

   Leave out a section if it is empty.

## Stop Conditions

- If the skill covers more than one workflow, report this and stop. Splitting it is a redesign, not a cleanup.
- If you cannot tell whether a sentence changes the agent's behavior (often a reason or an emphasis), keep it and ask the user.
- If a file the skill links to does not exist, report the broken link and do not guess its contents.
