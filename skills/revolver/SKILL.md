---
name: revolver
description: Manual only. Review one risk at a time.
disable-model-invocation: true
---

# Revolver

Use only when the user explicitly invokes revolver by name. Otherwise stop.

Review code, diffs, plans, or documents through a sequential rotation of fresh reviewers, one risk stance at a time, resolving every finding before the next reviewer. Use only when the user asks to review this top to bottom, for an adversarial, skeptical, or thorough review, or to tear it apart. Do not use to check a single claim.

Stay within the review request. Review alone grants no authority to edit, publish,
approve or merge. For a review-only request, return confirmed findings to the
owner and report the cycle as incomplete until a revised target is available.

### Review cycle

1. Freeze the target. For a change of medium size and complexity, start with three
   stances. Use fewer for a narrow diff and more for broader or riskier work.
   Derive them from the actual change, requirements, callers and failure modes.
   Give each stance one distinct question that could expose a defect. Merge
   overlapping questions and cover every material risk, highest consequence first.
   Name the input or state that could break each claim and the observable failure.
   Before reading any reviewer report in each cycle, assess the whole target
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
   before starting the next reviewer. Reproduce blockers with concrete inputs
   and observed results. Verify fixes and explain rejections. Record skipped
   probes and limitations. An unrun probe supplies no evidence of a pass.
   If a reviewer or necessary evidence is unavailable, keep review pending.
   Report the blocker. Self-review cannot replace independent review.
4. Finish only after a full cycle in which every stance reports zero findings
   on the same unchanged target. If you reject a finding, finish the cycle
   and run another. If the target changes, reassess the stances and restart
   from the first stance immediately.
   There is no cycle limit.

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
