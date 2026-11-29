---
name: verification-skill
description: Coordinate verification for an OpenSpec change. Initialize artifacts, check test environment readiness, and route deterministic testing and agent or algorithm regression evaluation.
---

# Verify an OpenSpec change

1. Resolve the active change in its owning control worktree. Use the requested or unambiguous change and its OpenSpec status to locate the change directory and schema artifacts. Confirm the change if multiple candidates fit. Read the verification technology notes at `knowledge/technology/verification.md` in the owning control worktree, the available product requirements and design, and the affected repository or deployment mapping.
2. Initialize both directories directly under the change directory. Create only missing files, using the title and initial state below. Repeated initialization preserves existing files and results.

   | File | Title | Initial state |
   | --- | --- | --- |
   | `testing/test-cases.md` | Test Cases | Pending requirements review |
   | `testing/test-datas.md` | Test Data and Execution | Pending requirements and technical design |
   | `testing/test-report.md` | Test Report | Pending execution |
   | `evaluation/evaluation-plan.md` | Evaluation Plan | Pending impact review |
   | `evaluation/evaluation-report.md` | Evaluation Report | Pending execution |

3. Select the workflows from the change impact. Select [testing-skill](../testing-skill/SKILL.md) for deterministic behavior, contracts, validation, or integration paths affected by the change. Select [evaluation-skill](../evaluation-skill/SKILL.md) for any agent or algorithm change, including prompts, models, tools, retrieval, ranking, or behavior settings. Select both when both apply. If a workflow does not apply, record `Not applicable` and the reason in its report for the current scope. If impact is unclear, record the decision still needed and start work whose scope is clear.
4. Check readiness before execution. Resolve the affected checkout or deployed build, the intended test endpoint or local runner, tool and dependency versions, test identity and access, fixture availability, and applicable environment health checks from documented sources. For evaluation, also verify traffic-source and dataset access, baseline and candidate identities, and replay or evaluator configuration. Verify the actual test target before running cases or replay. Missing prerequisites block the affected execution step. Record the check and what is needed in that report, continue available planning, and run independently ready work.
5. Follow the selected skills through the requested stage. Report each workflow's result for the current scope and link its report. Use `Pass` only when all required workflows have current passing evidence, `Fail` for a confirmed required failure, `Blocked` for missing prerequisites or required evidence, `Pending` while execution remains planned, and `Not applicable` if neither workflow applies. Include outstanding blockers even when a confirmed failure determines the overall result.

For a direct call to a child skill, use the change resolution, initialization, and relevant readiness checks above. The child call continues with its own workflow.
