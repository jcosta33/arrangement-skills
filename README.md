# Arrangement skills

Use a workflow to design a change, investigate a claim, review a patch or coordinate
several agents. Each skill works independently. Invoke it by name using your client's syntax.

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/arrangement-skills -g
npx skills add jcosta33/arrangement-skills --skill lead -g
```

## Catalog

| Purpose | Skills |
|---|---|
| Coordination | [orchestrate](skills/orchestrate/SKILL.md), [conduct](skills/conduct/SKILL.md), [lead](skills/lead/SKILL.md) |
| Reasoning | [dissect](skills/dissect/SKILL.md), [settle](skills/settle/SKILL.md) |
| Review | [panel](skills/panel/SKILL.md), [revolver](skills/revolver/SKILL.md) |
| Design and improvement | [drill](skills/drill/SKILL.md), [debloat](skills/debloat/SKILL.md), [despaghettify](skills/despaghettify/SKILL.md) |

## Choose the smallest team

- Use `$lead` for one PR or bounded task. The Section Lead designs the change, directs implementation through subagents, reviews one risk at a time and validates the result.
- Use `$conduct` for a campaign. The Conductor assigns Section Leads and checks that their changes work together.
- Use `$orchestrate` across campaigns. The Orchestrator sets priorities and resolves shared dependencies.

Only these three skills can also start from a role assignment. Include an `Assignment brief`
block naming the exact receiving skill. An ordinary coding request does not assign a Section Lead.
The remaining workflows require explicit invocation.

As Composer, the user sets intent and makes the final decisions. Delivery follows the project and
session instructions. A verified local change, a draft PR and a merged change are
different possible endpoints. Use the one the assignment calls for.

Both `lead` and `revolver` use three distinct review stances for a typical
medium change. Adjust the count to the risks. Run one fresh reviewer at a time
until a complete cycle finds nothing on the same revision.

A complete review and a project approval answer separate questions. The Section Lead
checks the change and runs independent review. The project identifies who may
approve and which verdicts count for delivery. A draft handoff can leave formal
approval to a later reviewer. No delivery tool is required by these skills.

Conductors and Section Leads can run as subagents or standalone sessions. Each
parent and child must be able to exchange messages during work. Each parent
must be able to launch and direct its own children through the required depth.
Allow capacity for the Section Lead’s implementation and review subagents.
When multiple arrangements qualify, ask the user once via a native picker
before launch. Pass their choice down the tree and respect its scope.

Orchestrators and Conductors keep authorized work moving, follow up on idle
sessions and resume work when blockers clear. The highest active participant
asks through a picker before archiving completed Section Lead or Conductor sessions where the host supports it.

## Verify

Run `python3 tests/check_catalog.py` for structural and isolated-copy checks. Use the
[coordination scenarios](evals/coordination.md) to check behavior in a client.
See the [catalog decision](docs/decisions/0001-workflow-catalog.md),
[historical archive](history/README.md) and [license](LICENSE).

## Related catalogs

Each catalog works independently. For claim verification use
[`yousure`](https://github.com/jcosta33/motif-skills/tree/main/skills/yousure) in Motif.

| Catalog | Use | Install |
| --- | --- | --- |
| [motif-skills](https://github.com/jcosta33/motif-skills) | Short conversational tasks such as judging a proposal or reporting progress. | `npx skills add jcosta33/motif-skills -g` |
| [corpus-skills](https://github.com/jcosta33/corpus-skills) | Durable Markdown specs, audits, research and campaign plans. | `npx skills add jcosta33/corpus-skills -g` |
