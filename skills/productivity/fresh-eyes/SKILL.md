---
name: fresh-eyes
description: Get a task done by 5 independent subagents, 1 aspect each, then judge every finding against the evidence and deliver the finished review, research or change.
disable-model-invocation: true
---

# Fresh eyes

The user wants the job done properly by independent reviewers and a judge. 5 subagents each own 1 aspect and work
blind to each other and to this session's opinions. This session is the **judge**: it checks every finding against
the evidence, keeps what holds, and delivers the finished result. Done is the user's actual goal met (the review
delivered, the research written, the document or code improved), with every finding accounted for.

## Steps

1. **Pin the goal and the deliverable.** 1 line each: what the user is trying to accomplish, and what exists at the
   end (a verdict with fixes, a research report, an edited file, a changed codebase, a decision). Note whether the
   user wants changes made or only reported; when unclear, report and ask before changing anything outside this
   session's own work. Done when both lines are written.

2. **Cut 5 aspects.** Split the subject into 5 lenses that do not overlap and together cover what matters for the
   goal. Give each a specific role (a security reviewer, a federal contracting officer, a hostile evaluator, a
   pricing analyst, the target reader). The user's own number or aspects win over the default of 5. Done when no
   2 aspects would find the same thing and no important angle is missing.

3. **Brief each agent alone.** Each brief carries: the goal, its 1 aspect and role, the raw material (file paths,
   URLs, the source documents, the request in the user's words), what is out of its scope (the other 4 aspects), and
   the report format below. Leave out this session's conclusions, drafts of findings and hypotheses: a brief that
   hands over a view gets that view back. Report format, per finding:
   - the claim, in 1 sentence;
   - the evidence: file and line, URL, or exact quote;
   - severity (high, medium, low) and confidence (sure, likely, guess);
   - the change it suggests.
   Ask for "nothing found" over padding, and for open questions the agent could not settle.

4. **Launch all 5 at once**, in 1 message, as parallel subagents. Read-only agents for reviews and research; agents
   that edit only when the deliverable is a change and the user asked for it, each on its own files. Wait for all 5;
   do the judging after, not a 6th review of your own in the meantime.

5. **Judge every finding.** For each one, open the evidence it cites and decide:
   - **accept**: the evidence holds and it matters for the goal;
   - **adjust**: the point is real but the claim, severity or fix is off; say what changes;
   - **reject**: the evidence does not hold, it is out of scope, or the cost outweighs it; give the reason.
   Merge duplicates. Where agents disagree, the evidence decides, not the vote count. Rank the accepted findings by
   what they do for the goal. Then look for the gap: anything important no agent covered gets checked now. Done when
   every finding has a verdict and a 1-line reason.

6. **Deliver the result.** Turn the accepted findings into the deliverable from step 1: apply the changes, write the
   report or the recommendation. Then verify it the way the work allows (run the tests, re-read the edited text
   against the sources, re-check each cited fact). Done when the deliverable exists and the verification ran.

7. **Report.** Lead with the result (what changed, or the answer). Then the accepted findings, most important first;
   the rejected ones, 1 line each with the reason; anything left unverified or needing the user's decision.

## Gotchas

- Overlapping aspects return the same finding several times, which looks like agreement and is not. Cut aspects
  that cannot collide.
- Agreement is not evidence: 3 agents repeating an unchecked claim is still unchecked.
- A brief that mentions this session's suspicion gets that suspicion confirmed. Hand over material, not hypotheses.
- 2 agents with edit rights on the same file overwrite each other.
- A rejected finding needs its reason as much as an accepted one; the user may know something the evidence missed.
