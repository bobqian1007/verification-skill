---
name: verification-skill
description: Coordinate verification for an OpenSpec change. Initialize artifacts, check test environment readiness, and route deterministic testing and agent or algorithm regression evaluation.
---

# Verify an OpenSpec change

## Operations

- `init --change <id>` resolves an existing change, creates its missing verification artifacts, and reports created and reused files before finishing.
- `check --change <id>` resolves the change and follows [check readiness](#check-readiness) for the applicable workflows. Report readiness and blockers, then finish. Use read-only inspection for this operation. Defer artifact writes, test cases, replay, deployments, and messages to their respective operations.
- `run --change <id>` is the default verification workflow. Resolve the change, initialize missing artifacts, select the workflows, and continue through the requested scope. When no narrower scope is requested, prepare, execute when ready and authorized, and report. Resume from current evidence.

## Resolve the change

Resolve the requested or unambiguous existing OpenSpec change in its owning control worktree. Use the actual OpenSpec status and resolved change directory and artifact paths. Ask for the change when multiple candidates fit. Read available requirements and design and the affected repository or deployment mapping as relevant to the operation.

## Initialize artifacts

Create both directories directly under the resolved change directory. Confirm artifact paths remain inside that directory. Create only missing files and write each title as a Markdown heading followed by its initial state. Preserve existing files and results when repeating initialization. For standalone init, report what was created or reused and finish.

| File | Title | Initial state |
| --- | --- | --- |
| `testing/test-cases.md` | Test Cases | Pending requirements review |
| `testing/test-datas.md` | Test Data and Execution | Pending requirements and technical design |
| `testing/test-report.md` | Test Report | Pending execution |
| `evaluation/evaluation-plan.md` | Evaluation Plan | Pending impact review |
| `evaluation/evaluation-report.md` | Evaluation Report | Pending execution |

## Select workflows

Select [testing-skill](../testing-skill/SKILL.md) for deterministic behavior, contracts, validation, or integration paths. Select [evaluation-skill](../evaluation-skill/SKILL.md) for agent or algorithm changes, including prompts, models, tools, retrieval, ranking, or behavior settings. Select both when both apply. If impact is unclear, identify the decision still needed and continue with the scope that is clear. During run, record `Not applicable` and the reason in the report for each excluded workflow.

## Find verification materials

For the selected workflows, use `knowledge/technology/test/index.md` for cases, fixtures, test targets, and tooling, and `knowledge/technology/evaluation/index.md` for traffic, datasets, runners, and metrics. Resolve both from the owning control worktree. Match components to the requirements, technical design, or repository inventory and follow the linked runbooks.

For each material, use the documented component entry first, then an applicable `Default` entry. If neither supplies it or the index is absent, consult `knowledge/technology/verification.md` and then the affected repository's documented suites or benchmarks. Use this order for direct and delegated calls. If a configured source cannot be used, identify its location, owner when known, and the affected prerequisite. Continue independent preparation and use an alternative source only if it is authorized and satisfies the same requirement. During preparation, link selected sources and stable fixture, dataset, or case identifiers from the relevant change artifacts.

## Check readiness

Find sources for the applicable workflow using the lookup above. Resolve the affected checkout or deployed build, intended test endpoint or local runner, tool and dependency versions, test identity and access, fixture availability, and applicable environment health checks. For evaluation, also inspect traffic-source and dataset access, baseline and candidate identities, and runner configuration. Verify the actual test target before running cases or replay.

Before execution, check the owning change's delivery record and applicable workspace rules. For a normal delivery change, verify explicit approval for the current technical design, test cases, test data, applicable evaluation plan, and scope. Use the recorded revision or file digests to validate the approval. A missing, pending, declined, or stale approval blocks execution even when Testing or Evaluation was invoked directly. Continue planning or read-only preparation where it is in scope. When the operation is check, return findings without persisting them. During run, record blockers in the affected report and continue independently ready work.

## Program slices

For a program backlink in delivery.md, check the linked decisions.md and slices.md for current plan approval, verified dependencies and an unblocked slice before execution, including direct runs. Confirm contract versions against program.md. Pause affected work on a mismatch and return to planning. Require the ordinary slice gate separately.

After local verification, add the slice's observable path to the program.md regression list and rerun all accumulated paths against the combined target. Record revisions, commands, expected and actual results and report links. A failure or missing evidence prevents verified status. Return results and next action to the plan owner for slices.md.

At completion, write a final acceptance section in program.md. Map every source ID to verified delivery evidence for all assigned slices or an explicit deferred or rejected decision with reason. Report each success measure against its target, cumulative suite verdict and unresolved gaps. Pass only with complete coverage, successful measures and passing required verification.

## Run and report

Follow the selected skills through the requested scope. Reuse current artifacts and evidence. Report each workflow's result and link its report. Use `Pass` when all required workflows have current passing evidence, `Fail` for a confirmed required failure, `Blocked` for a missing prerequisite or required evidence, `Pending` while execution is planned, and `Not applicable` if neither workflow applies. Include outstanding blockers even when a confirmed failure determines the overall result.

When a child skill is called directly, it uses this skill's change resolution and relevant readiness checks. Its run also uses this skill's initialization. The child performs its own workflow within the requested scope.
