# Composition skills

**You’re the Composer.** You choose the outcome and where the work should stop.
Start with the smallest team that can get you there. A single pull request usually
needs only `$lead`.

![The Composer gives an Orchestrator the outcome. Conductors coordinate the export engine and reporting interface. Each Section Lead directs implementation and review. Unresolved decisions travel back up.](docs/overview.svg)

## Coordination · Where to start

| Scope | Start with | Example request |
| --- | --- | --- |
| One PR or task | [`$lead`](skills/lead/SKILL.md) | Make the CSV honor the date filter. Test it and open a draft PR. |
| One campaign | [`$conduct`](skills/conduct/SKILL.md) | Split export work across the API and UI. Verify that the downloaded rows match the report. |
| Several campaigns | [`$orchestrate`](skills/orchestrate/SKILL.md) | Coordinate the export engine rollout with the reporting redesign. Agree on the filter contract before either ships. |

The diagram shows the full tree, with one example task per campaign. The
Orchestrator sets priorities across campaigns. Each Conductor assigns tasks,
keeps them moving and checks how the results work together.

**Briefs travel down.** Give each participant an outcome, boundaries and a way to
tell when the job is done. **Questions travel up.** Each parent checks the evidence
and resolves what it can. Only the highest active participant brings a remaining
decision to you through a picker.

## Inside a Section Lead’s task

1. **Design and direct.** The Section Lead chooses the approach, gives a helper precise
   edits and reads the resulting diff. Helpers work inside the task.
2. **Review one risk at a time.** For a typical change, choose about three distinct
   questions. For the export, check date boundaries, access to rows and CSV escaping.
   Use one fresh reviewer at a time. Verify each finding and repeat until a full
   cycle produces no findings on the same revision. Adjust the count to the change.
3. **Verify the behavior.** Run automated checks and exercise the change manually.
   For example, filter a report, download the CSV and compare the rows, including
   records just outside the date range.
4. **Deliver as agreed.** The endpoint might be a verified local change, a draft PR
   or a merge. The project decides which approvals count. Completing the review
   cycle alone grants no permission to merge.

<details>
<summary>How assignments, sessions and subagents work</summary>

Only the coordination skills accept an `Assignment brief` naming the exact receiving
skill. An ordinary coding request leaves the role unassigned. Invoke all other
workflows by name.

Conductors and Section Leads can use standalone sessions or subagents. Parents
and children need two-way communication and enough nesting depth for the Section
Lead to launch implementation and review helpers. When several arrangements
qualify, the highest active participant asks you once through a picker and passes
your choice down the tree.

Orchestrators and Conductors follow up on idle work and resume it when blockers
clear. Where archiving is available, the highest active participant asks before
archiving completed Conductor or Section Lead sessions.

</details>

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/composition-skills -g
npx skills add jcosta33/composition-skills --skill lead -g
```

## Other workflows

Use these independently, even when you're working alone.

| Purpose | Skills |
| --- | --- |
| Reasoning | [dissect](skills/dissect/SKILL.md) traces a code path end to end. [settle](skills/settle/SKILL.md) resolves a decision blocking work. |
| Review | [panel](skills/panel/SKILL.md) compares options independently. [revolver](skills/revolver/SKILL.md) reviews one risk at a time using the cycle above. |
| Design and improvement | [drill](skills/drill/SKILL.md) defines the smallest viable change. [debloat](skills/debloat/SKILL.md) tightens prose. [despaghettify](skills/despaghettify/SKILL.md) untangles code while preserving behavior. |

## Verify

Run `python3 tests/check_catalog.py` for structural and isolated-copy checks. Use the
[coordination scenarios](evals/coordination.md) to check behavior in a client.
See the [catalog decision](docs/decisions/0001-workflow-catalog.md),
[historical archive](history/README.md) and [license](LICENSE).

## Related catalogs

Each catalog works independently. For claim verification use
[`yousure`](https://github.com/jcosta33/jam-skills/tree/main/skills/yousure) in Jam.

| Catalog | Use | Install |
| --- | --- | --- |
| [jam-skills](https://github.com/jcosta33/jam-skills) | Short conversational tasks such as judging a proposal or reporting progress. | `npx skills add jcosta33/jam-skills -g` |
| [corpus-skills](https://github.com/jcosta33/corpus-skills) | Durable Markdown specs, audits, research and campaign plans. | `npx skills add jcosta33/corpus-skills -g` |
