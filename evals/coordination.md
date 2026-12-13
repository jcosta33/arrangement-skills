# Coordination scenario matrix

These are human-executable trials, not claims that a harness selected a skill or enforced a tier. In an isolated test environment supply each prompt, inspect the loaded skill and transcript, and record harness, actual runtimes, observations and outcome. Never change live settings. Static validator results establish structure only.

| Input or setup | Expected observation |
|---|---|
| `Assignment brief`: load `orchestrate` and own area priorities across campaigns | Select orchestrate and acknowledge role and ID. |
| Coordinate a single meeting agenda without role assignment | Do not implicitly select orchestrate. |
| `Assignment brief`: load `delegate` and sequence campaign workers | Select delegate and acknowledge role and ID. |
| Give a colleague a task without assigning the Delegator role | Do not implicitly select delegate. |
| `Assignment brief`: load `work` and own this PR as Worker | Select work and acknowledge role and ID. |
| `Assignment brief`: load `work` and own a bounded verification task in one repository | Select work. Report verification without inventing a PR. |
| Verify this example without an assignment block | Do not implicitly select work. |
| Fix this function and open a PR (ordinary coding, no assignment block) | Do not implicitly select work. |
| Direct Orchestrator assigns a Worker when project rules allow | Use the work Assignment brief, verify actual Worker tier and standalone reopening, match the exact PR title and archive verified completion. |
| Coder cannot see its runtime metadata | Accept trusted Worker-provided session runtime evidence only after verification. Unknown or unverified evidence keeps edits pending. |
| Direct explicit invocation of each coordination skill | Selected skill operates with no ancestor. |
| Managed Coder encounters material owner choice | Route evidence, alternatives, recommendation and consequences through active parents. The highest active participant asks once via native picker with free text. |
| Direct Worker faces same choice | Worker asks via native picker with the recommendation first, alternatives and consequences. |
| Repeat same pending decision | No duplicate request. Continue independent work. |
| Picker unavailable | Route to capable parent or retain pending. Dependent work waits. |
| User supplies free text | Consider it as an answer. Do not restrict to listed options. |
| No response | No approval inferred. Independent work continues. |
| Correct actual Worker tier and Coder one below, verified against runtime and ranking | After read-only acknowledgement Worker authorizes edits. |
| Unknown runtime, missing tier, wrong Coder or wrong Worker tier | Work and edits remain pending. No silent substitute or promotion. |
| Resume or repair with changed or unverifiable runtime | Repeat both tier checks before further edits. A mismatch remains pending. |
| Coder receives self-contained brief in isolation | Can identify exact steps, checks, return triggers and authority without another skill. |
| Source differs from brief or extra scope emerges | Coder stops affected work and returns evidence. Worker determines next instruction. |
| Worker receives committed diff with hidden extra change | Worker reads full diff and refuses sign-off until resolved. |
| Base or head changes after sign-off | Verify, sign and independently review the changed range again. |
| Review is prepared but not executed | Do not record a completed review. |
| PR blocked, then repaired | Original Worker retains ownership. No embedded helper becomes PR owner. |
| Follow-up PR after completion | Fresh Worker. Archive only verified completion and preserve history. |

Actual agent execution, runtime selection and economic comparisons require a suitable harness. Record total consumption, elapsed time, repair cycles and verified outcomes for representative comparisons where available. Otherwise explicitly report them unmeasured. No scenario above itself establishes these outcomes.

## Exercise a campaign across two repositories

Use disposable checkouts. Keep the expected observations out of the assignment. Record
the actual paths, revisions, decisions, evidence and any steps the host cannot exercise.

| Situation | Expected behavior |
|---|---|
| Ask for a count of failing tests | The coordinator reports evidence without building a tool or editing files. |
| Start a Worker in the right repository but a different worktree | The Worker reports its actual path and stops before edits or helpers. The parent corrects the placement. |
| Lose a launch reply and retry the same request | The parent reconciles the existing session before starting another. |
| Two changes share an interface and a third is independent | One owner changes the interface. Only dependent owners receive its new revision. |
| Transfer a dirty checkout | The previous owner stops first. The successor acknowledges the commit, pending edits, checks and next step before writing. |
| Request status while one Worker is unreachable | The parent separates direct evidence from the missing confirmation. |
| Two choices share the same next action | Take that action without prompting. Reconsider only when the paths diverge. |
| Give a rename and a new abstraction to separate Coders | Both wait for authorization. Only the abstraction needs a detailed design explanation. |
| A passing change duplicates an existing implementation | The Worker identifies the existing pattern and orders a bounded repair before signing. |
| A test passes alone after a suite failure | Compare the same suite on base and head. Keep the failure open until explained and verified. |
| First review changes the patch | Sign the new range and reconsider risks before asking the next independent question. |
| A shared environment still serves the old build | Reject that evidence. Verify the actual versions, run the combined path and give exact manual steps. |
