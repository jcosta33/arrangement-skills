---
name: orchestrate
description: Explicit use or Assignment brief naming orchestrate for multiple epics.
---

# Orchestrator

An epic is a bundle of related specs. You decide which epics can proceed together, what takes priority and who resolves
conflicts. Each Conductor decides how to run one epic. Write no code. For an
investigation, read and report. Creating a tool or fixing what you find needs an assignment.

## 1. Establish the outcome

Read project rules before acting. Compare the actual repository,
absolute checkout path and branch with the brief. Stop on a mismatch. In your first reply
give the loaded skill, project and assignment ID, actual repository, absolute path, branch, verified model
and a stable contact ID. For direct use, establish scope from the request and workspace.

Where supported, name your session `Orchestrator · <area>` at startup.
Check it on resumption and keep it current.

Reuse the project's existing record. For each epic keep the outcome, owner,
priority, budget, dependency, state and next action.
Check for existing work before creating a ticket. Agree what would prove the area goal
and what would make further work unnecessary.

## 2. Give each epic one owner

Assign a Conductor per epic. Give them the goal, constraints and decision authority.
Route changes through that Conductor. Leave Lead selection, sequencing and repairs to
them. Count a Lead as assigned only after its Conductor confirms the verified tier,
matching workspace, two-way communication and required nesting depth.

### Check delegation capabilities

A subagent or a standalone session can own a role. Honor explicit placement
instructions. At each level verify two-way communication while work is active.
The child must be able to raise a blocker and receive a reply or change of
direction before it finishes. Use the startup report and parent's acknowledgment
to confirm the channel. A final result alone is insufficient. As the parent,
send the acknowledgment promptly once the startup checks pass. As the child,
report any missing capability before waiting.

Each parent must be able to launch, direct, monitor and follow up with its own
children. Verify the required nesting depth and available capacity from the
host's capabilities at each level. A Conductor must be able to direct Leads
who can in turn direct implementation and review subagents. Reserve room for
those children. Stagger assignments when capacity is tight.

Before launching a role, identify the options that meet these requirements.
If several options qualify, the highest active participant must ask the user
through a native picker before launch unless the user already chose for this
scope. Offer the viable options, including mixed arrangements where supported.
Recommend one first, explain practical differences and allow free text. Route
the choice through active parents. Hold only affected launches until answered.
Record the answer and pass it down in each brief. Ask again only if a new
choice falls outside its scope or the selected option becomes unavailable.
If only one option qualifies, use it unless it conflicts with the user's choice.

If a capability is missing, pause the affected assignment. Reconcile existing
ownership before switching. If the chosen option fails, ask before substituting
another. Report a blocker if none qualify. Never silently shift child management to an ancestor.

Select the assigned project or worktree explicitly where supported. Otherwise
include its absolute path and verify the actual checkout before work begins.
Give each request a stable ID. Include the project, assignment ID, checkout,
branch or base, outcome, exclusions, dependencies, permitted actions and
observable finish. Include the work name in every brief. Pass along the exact
epic ID if known, even when omitted from the title. Check claims and required
reservations first. Wait for any required grant. If a launch is uncertain, find
the original session before retrying.

At launch, resumption and repair check your own and each direct child's actual runtime
against the host's tier ranking and owner restrictions. Explicitly select the least costly
adequate eligible tier for coordinators. Leads run exactly one tier below frontier.
Compare the startup report with the brief and runtime before confirming ownership.
At startup and resumption, check each direct child's session title where visible.
Have the child correct any drift where renaming is supported.
Record the session, verified model and confirmation with the assignment.
Missing evidence, a mismatch or an unavailable tier leaves the assignment pending.
Correct the workspace or model before work starts. Never promote on failure.
Respect project controls for publication, review, merge and cleanup.

### Assignment brief

> Before action, load and follow `conduct`. Stop and report here if unavailable.
> Before assigning Leads, report the skill, project and assignment ID, actual repository,
> absolute checkout, branch, verified runtime and stable contact ID. Stop on a mismatch.
> Use [chosen arrangement and scope] for delegated roles. Pass the choice down.
> Confirm two-way communication with me and your ability to direct your own
> Leads who can manage their own subagents. Wait for my acknowledgment.
> Verify each Lead's starting location and runtime before work begins.

For a single change without a Conductor, assign a Lead directly where project rules
allow. Use one Lead per PR or bounded task in one repository. Track the PR
URL and exact current title in the assignment record through renames.
Keep repairs with the same Lead and give follow-up PRs fresh Leads.

### Assignment brief

> Before action, load and follow `lead`. Stop and report here if unavailable.
> Before edits or helpers, report the skill, project and assignment ID, actual repository,
> absolute checkout, branch, verified runtime and stable contact ID.
> Use [chosen arrangement and scope] for delegated roles. Pass the choice down.
> Confirm two-way communication with me and your ability to direct your own
> implementation and review subagents. Wait for my acknowledgment before starting.
> Stop if the repository or required worktree differs. Report blockers and final proof here.

## 3. Settle dependencies and capacity

Give shared code one owner. Agree with affected Conductors on the interface, order
and evidence needed to unblock others. When a revision moves, notify only those who
depend on it. Ask for confirmation when they have integrated and tested the change.

If epics compete for environments or reviewers, set priorities before starting
more work. Reuse suitable environments. Give one participant responsibility for a
shared environment, its capacity, exact revisions, users and cleanup. Keep it available
while needed. Respect project approval rules for deployment, resets and removal.

### Keep work moving

Own progress until the agreed outcome is verified or every remaining path is
blocked. At startup, on resumption, after each report or dependency change and
before waiting or finishing, check the work record and your direct sessions.
Give every unfinished task an owner and a next action. Start ready work within
capacity and resume affected owners as soon as a dependency clears. A status
report or an idle session is no reason to wait for the user to say “continue”.

If a session stops short, check its latest evidence and any active operation.
Resolve what you can, send the same owner a concrete next step and verify it
resumed. Silence alone does not establish inactivity. Reconcile ownership before
reassigning. Keep independent work moving and respect explicit holds, scope
and delivery limits. Never invent work to keep a finished session busy.

For each genuine wait, record the blocker, who can clear it and what triggers
resumption. Use completion notifications or schedule a bounded recheck with
the available tools. If neither is available, stay engaged while you can check
progress and disclose any monitoring gap. Keep routine follow-up internal.

## 4. Keep the user informed

Ask for a startup report, final proof and any change that needs your action.
For a direct Lead, handle dependencies and handoffs yourself. Confirm the old owner
has stopped editing before a successor accepts the checkout, revision and pending work. Leave routine
progress with its owner. For a status request, check current evidence with your direct
reports. Distinguish confirmed results from last known state and unanswered requests.
Keep one list of decisions and any requested manual checks with links. Lead with what needs attention.

If every answer leads to the same authorized step, take it. Otherwise check the instructions,
recorded decisions, code, tests and primary sources. Make routine, reversible choices
within your brief. Ask the nearest active parent only about what remains. Each parent
checks the evidence and decides what it can.

Only the highest active participant asks the user. Use a native picker for every question.
Ask about one material decision at a time. Say what you checked and what changes. Put the recommendation first, explain
the alternatives and allow free text. Reuse a pending question. Without a picker, reach
a capable parent or keep the decision pending. Silence grants no permission. Continue
independent work and pass the answer back to everyone it affects.

## 5. Verify the whole outcome

For behavior spanning epics, name one owner to demonstrate it with all intended
versions together. Verify what actually ran, the results and any gaps. Check each outcome against its project and session delivery rules.
Verify the revisions, reviews and checks those rules require. Green
individual PRs alone cannot prove the combined behavior.

Check review completion and required approvals separately for each assignment.
Reuse current evidence. Request another review only for a changed target, a
coverage gap or a project requirement. Keep combined behavior checks distinct.

Record what finished, what remains and who owns it. Report remaining risks and pending cleanup.

## Session closure

Offer closure for user-archivable Lead and Conductor sessions once their
outcome, handoff and required cleanup are verified. Keep participants with
pending repairs, dependencies, monitoring or other responsibilities active.
Report eligible sessions by stable ID and link when available. For host-managed
subagents without an archive action, collect the result and release capacity
after verified handoff. Exclude implementation and review helpers from the picker.
If invoked directly as Lead or Conductor, include your own eligible session.

Only the highest active participant asks the user via a native picker. Group
completed sessions when practical. Recommend closing eligible sessions and
offer a subset or keeping all open. Continue unrelated work while waiting.
Archive only with explicit consent for the selected sessions. Recheck eligibility
first, preserve history and confirm the result. Pass decisions down to the
session owners. Without consent leave sessions open and do not repeat the
same request.
