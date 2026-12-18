---
name: revolver
description: Review one risk at a time.
disable-model-invocation: true
---

# Revolver

Review a change or document one risk at a time. Give each risk to a fresh reviewer and resolve every finding before the next review. Keep single-claim verification separate.

Stay within the review request. Review alone grants no authority to edit, publish,
approve or merge. For a review-only request, return confirmed findings to the
owner and report the cycle as incomplete until a revised target is available.
When the target will be published, run the cycle before publication. Never post
stance findings as a repository's own review, and never let that review replace
the cycle.

### Review cycle

1. Freeze the target. For a change of medium size and complexity, start with three
   stances. Use fewer for a narrow diff and more for broader or riskier work.
   Derive them from the actual change, requirements, callers and failure modes.
   Give each stance one distinct question that could expose a defect. Merge
   overlapping questions and cover every material risk, highest consequence first.
   Name the input or state that could break each claim and the observable failure.
   Before reading any reviewer report in each pass, assess the whole target
   yourself against the request, design, scope and prior fixes. Record your
   assessment privately. Investigate your own concerns even if reviewers miss them.
2. Run stances strictly sequentially. For each stance, start a fresh independent
   subagent on the cheapest adequate permitted model. Prefer different models
   across stances when equally suitable. Reusing a model is fine. Verify the
   runtime. Give only the exact target, neutral requirements, rules and one
   question. Withhold prior reports and your conclusions. Ask which change would
   make the relevant check fail and whether the check observes the claimed result.
   Use authorized isolated probes on committed work where applicable. A check
   that still passes after the behavior breaks needs investigation.
3. Require a finding's location, consequence, evidence and minimal fix, or a clean
   report listing checks and gaps. Resolve every finding against direct evidence
   before starting the next reviewer. Classify it as blocking (a confirmed defect
   in behavior, safety, requirements or evidence), minor (wording or style with
   no behavioral effect) or rejected with a recorded reason. Reproduce blockers
   with concrete inputs and observed results. Record skipped probes and
   limitations. An unrun probe supplies no evidence of a pass.
   If a reviewer or necessary evidence is unavailable, keep review pending.
   Report the blocker. Self-review cannot replace independent review.
4. Run every stance once before repeating any, so no stance is starved. Batch the
   confirmed findings into one repair after the pass. Repair early only when a
   blocker makes the remaining stances pointless. They then review the repaired
   target. Fix minor findings in the batch or record them. They never block
   completion or force a re-run. A stance whose findings were all minor or
   rejected counts as clean. Verify each repair.
5. After each repair, record a reassessment of the diff since each stance's last
   clean run. Re-run, in order, each stance that reported a blocker and each
   stance whose question that diff could plausibly change. Keep the clean result
   of any other stance, such as a gate-integrity stance after a wording fix. Add
   a stance for any new risk the repair introduces. Re-run every stance only for
   a broad or risky diff, such as a redesign or a changed interface.
6. Finish when every stance's latest result is clean and every later change was
   reassessed as outside its question. Never finish with an open blocker. If a
   blocker remains after three repair rounds, stop repairing piecemeal.
   Reassess the design and stances and escalate any unresolved decision.

### Decisions and evidence

Fix confirmed defects within the assignment or return them to the authorized owner.
Route unresolved decisions through active parents. Each checks the evidence first.
Only the highest active participant asks the user via a native picker. Recommend
first, explain alternatives and consequences and allow free text. Reuse pending
questions. Without a picker, reach a capable parent or keep the decision pending.
Silence grants no permission. Continue independent work.

Report the target, stances, reviewer models, outcomes, verified fixes, consequential
rejections and open decisions. For decisive runs include the command, directory,
repository state, exit code and shortest useful output.
