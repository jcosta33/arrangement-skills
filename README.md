# Workflow skills

Use a workflow to design a change, investigate a claim, review a patch or coordinate
several agents. Each skill works independently. Invoke it by name using your client's syntax.

## Install

Install the catalog globally or pick one skill.

```sh
npx skills add jcosta33/workflow-skills -g
npx skills add jcosta33/workflow-skills --skill work -g
```

## Catalog

| Purpose | Skills |
|---|---|
| Coordination | [orchestrate](skills/orchestrate/SKILL.md), [delegate](skills/delegate/SKILL.md), [work](skills/work/SKILL.md) |
| Reasoning | [bulletproof](skills/bulletproof/SKILL.md), [dissect](skills/dissect/SKILL.md), [settle](skills/settle/SKILL.md) |
| Review | [panel](skills/panel/SKILL.md), [revolver](skills/revolver/SKILL.md) |
| Design and improvement | [drill](skills/drill/SKILL.md), [debloat](skills/debloat/SKILL.md), [despaghettify](skills/despaghettify/SKILL.md) |

## Choose the smallest team

- Use `$work` for one PR or bounded task. The Worker designs the change, directs an embedded Coder and verifies the result.
- Use `$delegate` for a campaign. The Delegator assigns Workers and checks that their changes work together.
- Use `$orchestrate` across campaigns. The Orchestrator sets priorities and resolves shared dependencies.

Only these three skills can also start from a role assignment. Include an `Assignment brief`
block naming the exact receiving skill. An ordinary coding request does not assign a Worker.
The remaining workflows require explicit invocation.

## Verify

Run `python3 tests/check_catalog.py` for structural and isolated-copy checks. Use the
[coordination scenarios](evals/coordination.md) to check behavior in a client.
See the [catalog decision](docs/decisions/0001-workflow-catalog.md),
[historical archive](history/README.md) and [license](LICENSE).

## Related catalogs

Each catalog works independently.

| Catalog | Use | Install |
| --- | --- | --- |
| [atomic-skills](https://github.com/jcosta33/atomic-skills) | Short conversational tasks such as judging a proposal or reporting progress. | `npx skills add jcosta33/atomic-skills -g` |
| [corpus-skills](https://github.com/jcosta33/corpus-skills) | Durable Markdown specs, audits, research and campaign plans. | `npx skills add jcosta33/corpus-skills -g` |
