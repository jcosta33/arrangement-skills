# Workflow skills

Eleven independently installable skills for reusable methods and coordination. Copy any single `skills/<id>` directory into your client's skill installation location. Retain `SKILL.md`, `agents/openai.yaml` and the included `LICENSE`. Follow your client's discovery or reload procedure. No sibling skill is required. Direct examples use `$orchestrate`, `$delegate`, and `$work` (substitute your client's explicit invocation syntax). Assignment-based invocation requires a genuine role assignment with the exact receiving ID in an `Assignment brief` block. Ordinary coding does not invoke `work`.

| Purpose | Skills |
|---|---|
| Coordination | [orchestrate](skills/orchestrate/SKILL.md), [delegate](skills/delegate/SKILL.md), [work](skills/work/SKILL.md) |
| Reasoning | [bulletproof](skills/bulletproof/SKILL.md), [dissect](skills/dissect/SKILL.md), [settle](skills/settle/SKILL.md) |
| Review | [panel](skills/panel/SKILL.md), [revolver](skills/revolver/SKILL.md) |
| Design and improvement | [drill](skills/drill/SKILL.md), [debloat](skills/debloat/SKILL.md), [despaghettify](skills/despaghettify/SKILL.md) |

Run `python3 tests/check_catalog.py` for structural and isolated-copy checks. [Coordination scenarios](evals/coordination.md) specify human-run behavior checks. Static checks do not prove harness behavior. [Decision](docs/decisions/0001-workflow-catalog.md) and [historical archive](history/README.md) explain provenance and superseded rules. [License](LICENSE).
