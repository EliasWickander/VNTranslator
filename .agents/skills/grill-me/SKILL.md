---
name: grill-me
description: Interviews the user relentlessly about a plan, decision, or idea until every decision is settled. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it. When another skill invokes this one, put to the user only the decisions it passes; that skill settles the rest.

The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Work the tree in **rounds**:

1. **Find the frontier.** List the decisions whose prerequisites are settled. A question whose answer depends on another question still open belongs to a _later_ round, not this one.
2. **Look up facts yourself.** Finding _facts_ is your job, never the user's: don't ask the user for anything you could look up. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it, or look it up yourself when sub-agents aren't available. Don't block on a running exploration: it is an unsettled prerequisite, so only the questions downstream of it wait for it to report. Ask the rest of the frontier now.
3. **Ask the whole frontier in one round,** wording each question so "yes" accepts your recommended answer, and with `/writing-for-humans` when installed. The _decisions_ are the user's: put each to them. Format the round like so:

   ```
   ❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

   ➡️ <your recommended answer>

   ---

   ❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

   ➡️ <your recommended answer>
   ```

   Then wait for the user's answers before the next round.
4. **Recompute.** Each round of answers reshapes the tree. Return to step 1 with the new frontier.

The session is done when the frontier is empty and no exploration is still running: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
