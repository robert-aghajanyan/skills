---
name: deepen
description: Rewrites a prompt or task into a deeper version of itself, not a bigger one, by naming what a top professional would do unasked, the raw material they would start from, their methods and tools, and the outside evidence that would prove the result right. Use when asked to deepen, sharpen or level up a prompt or task, when a result feels shallow or generic, or on "/deepen".
---

# Deepen a prompt

The user hands over a prompt or task (pasted, a file, or "the last thing I asked"). The job is **depth**: the same
task, done the way the best person in that field does it. Scope stays fixed; every addition must make the same
deliverable truer, sharper or better grounded.

## Steps

1. **Pin the task.** Restate in 1 line what the prompt asks for and the deliverable it ends in. If the deliverable is
   unclear, take the most likely reading and say so. Done when the line names 1 deliverable.

2. **Name the professional.** Pick the specific role a top practitioner would hold (a government-contracts capture
   manager, a forensic accountant, a principal SRE, a clinical trial statistician), never "an expert".

3. **Answer the 4 questions**, each concrete enough to act on:
   1. **What they would do that the prompt doesn't ask for.** 3 to 6 moves that deepen the same deliverable. Drop any
      that widen it into a different or larger task.
   2. **The rawest material they would start from**, instead of what is already digested: primary sources by name
      (the original regulation or statute, the source data or logs, the filing, the contract, the paper's dataset,
      the customer's own words), versus the summaries, articles, AI answers or secondhand notes the prompt would
      otherwise lean on.
   3. **The specific methods and tools they would use.** Named methods (root-cause analysis, a requirements matrix,
      a pre-mortem, a sensitivity analysis) and named tools, including any the current project or session already
      offers (its scripts, agents, skills and connectors).
   4. **What, other than you or me, would show the result is right.** An outside check with an observable outcome: a
      cited primary source that says so, a test that passes, a number that reconciles with a public record, the
      acceptance criteria met line by line, a third party's written confirmation. "Looks good to Claude" or "the
      user likes it" does not count.

   Done when every answer names something specific: a role, a document, a method, a check.

4. **Rewrite the prompt** to ask for exactly that: the same deliverable, plus the moves from 3.1, told to start from
   the material in 3.2, with the methods in 3.3, and to finish by running the checks in 3.4 and reporting their
   results. Write it so it can be pasted into any new session as is: plain words, no reference back to this
   conversation. Where the current project has rules or skills that govern this kind of task, point to them instead
   of restating them.

5. **Report**, then stop: the 1-line task, the role, the 4 answers as short bullets, and the rewritten prompt in a
   fenced block. End by asking whether to run the rewritten prompt here. Run it only on the user's yes.

## Gotchas

- A move that adds a new deliverable makes the task bigger, not deeper. Drop it, or name it as a separate task.
- "Raw material" that is itself a digest (an AI answer, a vendor blog, a summary table) does not count. Go 1 level up,
  to whoever produced the data.
- The rewritten prompt runs in a session with none of this conversation. Anything it needs goes in the prompt.
