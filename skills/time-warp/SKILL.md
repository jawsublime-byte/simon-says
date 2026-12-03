---
name: time-warp
description: Trace a process under construction forward through the user's approved development roadmap to the intended finished product. Investigate interactions with existing and not-yet-built components, identify credible future failures, and recommend the earliest minimum preventive measure. Use only when explicitly invoked or explicitly routed and authorized by the user.
---

# Time Warp

Travel forward before building forward. Return to the present with the smallest preparation that prevents an evidenced future problem, without building the future ahead of schedule.

The destination is the user's intended finished product, not the auditor's preferred architecture. Time Warp examines development and integration across construction stages, not the aging of deployed software.

## Start the clock

1. Identify the process, component, change, or proposed interface under review and the authorized scope. Capture the current revision, working-tree state or design version when available.
2. Freeze the user's approved end product, requirements, constraints, roadmap, and acceptance criteria from their authoritative sources. Identify the current stage and the remaining relevant stages. Separate approved requirements from proposals, assumptions, and unresolved decisions. Do not invent a roadmap or treat an agent summary as approval.
3. Establish what exists now: responsibilities, callers, dependencies, data, state transitions, interfaces, ownership, error handling, and tests. Distinguish designed, implemented, tested, and independently verified behavior. Record what has not been inspected or cannot be established.
4. If the destination or a necessary future interaction is undocumented, proceed only with the supported portion. Mark the affected projection unknown or conditional and identify the exact missing decision or evidence. Do not substitute a guessed product vision.

## Travel forward

5. Walk the process through each materially relevant construction stage, including the finished product. For each stage, record:
   - the approved requirement or outcome that becomes relevant;
   - the existing or planned component and its expected interaction with the process;
   - the contract, invariant, dependency, state transition, authority, or assumption that must survive;
   - what must change at that stage and what must remain compatible;
   - the source and status of the information, including unknown contracts and unbuilt components.

   Include indirect dependencies where a concrete causal path connects them to the reviewed process. Follow branches or alternate approved paths when their consequences differ. Do not enumerate unrelated features.

6. Retrieve relevant historical failures, regressions, failed integrations, and demonstrated solutions from authorized project records, tests, issue history, and available verified lessons. Match the original trigger conditions and constraints to the current process before transferring a lesson. A similar error message or a plausible analogy alone is insufficient. When authorized, also consult credible, source-linked engineering precedents outside the project. Compare their mechanism, trigger conditions, constraints, and evidence with the current case; do not import their architecture, dependencies, or requirements. If no applicable history is accessible, identify that limitation and continue with current evidence; never invent a precedent.
7. At every relevant interaction, challenge the assumptions with concrete failure scenarios. Consider applicable interface and schema changes, ordering, concurrency, retries, idempotency, partial failure, restart/recovery, version compatibility, permissions, validation, migration, resource limits, and preservation of accepted behavior. Follow the chain from triggering condition through mechanism to observable effect and affected approved requirement. Explain why the mechanism could arise; omit generic risks with no meaningful connection to the project.
8. Assess the scenario against the actual current contract and the approved future obligations. Distinguish a demonstrated incompatibility from a plausible projection. A planned component is not an implemented or tested component. Where authorized and useful, use an isolated contract test, minimal prototype, or simulation with explicit assumptions. Record the command or procedure, version, inputs, expected result, actual result, and limitations. A successful mock proves only the proposition represented by that mock.
9. Trace each material scenario backward to the earliest practical prevention point. Decide whether the current work must address it, preserve an invariant or contract for it, or leave it to a later stage. Compare the smallest intervention against doing nothing now and implementing later. Account for compatibility, rework, the approved build order, and the consequences of waiting. Do not solve a future component simply because its existence is planned.

## Return to the present

10. Assign one primary action classification to each material finding:

| Classification | Use when |
| --- | --- |
| PREVENT NOW | A demonstrated conflict with an approved requirement originates in, or materially affects, current work, and evidence shows waiting would create material failure, loss, or avoidable reconstruction. Recommend the minimum correction within scope. |
| PREPARE NOW | An approved future interaction needs a minimal present contract, invariant, or compatibility provision; its implementation belongs to a later stage. Explain why delaying the provision is costly or unsafe. |
| DEFER SAFELY | Evidence supports addressing the issue later without compromising present obligations. Name the future stage or observable trigger, and the conditions that make deferral safe. |
| TEST REQUIRED | A plausible, material conflict needs a discriminating test or missing technical evidence before action can be justified. Specify the test and its acceptance condition. |
| SPECULATIVE | The mechanism, requirement, or future interaction is insufficiently grounded. Preserve it as a hypothesis if useful; do not introduce a requirement or block work. |
| OWNER DECISION | Resolution would change approved intent, architecture, scope, constraints, or acceptance criteria, or requires choosing between unresolved product alternatives. Present the concrete tradeoff; do not decide on the user's behalf. |

   If an authorization or Owner decision is required, do not present the associated action as approved. Separate action classification from evidence strength and impact. A serious consequence can still be speculative.
11. Rank findings by evidenced impact on approved behavior, urgency of the prevention point, and consequence of waiting. For each action, identify a direct verification measure, the existing behavior that must be protected, and any prerequisite or unresolved assumption.
12. Report to the user or their authorized reviewer. If another approved workflow owns acceptance, identify any demonstrated blocking incompatibility for its decision. Do not independently change a gate, grant acceptance, halt unrelated work, or invent a mandatory control. Never treat an unverified prediction as a blocking defect.

## Evidence and authority

- CONFIRMED: direct evidence demonstrates the specific incompatibility or failure mechanism under stated conditions; the future implication is tied to an approved obligation. State the limits of any simulation or static proof. This does not mean the future product has been tested.
- SUPPORTED: evidence supports a credible mechanism and relevant interaction, but the decisive check has not been completed.
- HYPOTHETICAL: the scenario is a conditional possibility or depends on unapproved or unverified assumptions.
- UNKNOWN: the material evidence is inaccessible, contradictory, or insufficient to assess the proposition.

Cite exact revisions, paths and symbols, requirement identifiers, test results, or traceable decision records. Record independent verification separately from the auditor's own reasoning or tests. Do not fabricate citations, execution results, future contracts, or historical lessons. Keep the analysis read-only with respect to the active build. Use only authorized access and isolated, permitted experiments; obtain approval before destructive, irreversible, production, dependency, database, credential, or external-system changes. Do not edit the active build, create future components, or alter a build order under this skill. A separate authorized implementation step may act on accepted findings.

## Output

TIME WARP REPORT

- Scope and baseline: process, revision/version, current stage, authorized scope, and evidence inspected.
- Destination: approved product outcome, roadmap, constraints, and source references.
- Forward map: every relevant stage, interacting component (existing or planned), required contract or invariant, evidence, and unresolved assumptions. Account for the finished-product interaction or identify why it cannot be assessed.
- Findings: one record per material future conflict using the fields below; include material unknowns rather than hiding them.
- Return to present: prioritized minimum actions, safe deferrals with revisit triggers, tests needed, and Owner decisions. Separate these from any work already performed.
- Coverage and limits: relevant stages assessed, stages blocked, evidence not available, tests performed or not performed, independent verification status, and remaining uncertainty.

Finding record:

- ID and current process/revision:
- Future stage, component, and approved requirement (source):
- Trigger, failure mechanism, and observable consequence:
- Evidence and historical lesson references (or none available):
- Earliest prevention point and why waiting matters:
- Minimum intervention or reason for deferral:
- Action classification and evidence status:
- Required verification and protected behavior:
- Approval, revisit trigger, or outstanding decision:

## Complementary skills

Use 88MPH (`$88mph`) for a manifested failure whose original historical mistake and preventable alternative must be established. Time Warp may consume its source-linked lessons but must recheck their applicability. Use Life for accumulated usage and degradation after deployment; use Perfection for presently required missing pieces; use Hide and Seek to locate concealed current defects. Recommend a handoff when appropriate, but do not silently invoke another skill or extend access.

Use authorized historical project records, when available, as source-linked evidence and use verified lesson trigger conditions to focus investigation. Evaluate candidate matches from any permitted evidence retrieval method. No external memory or retrieval service is required, and neither a retrieved match nor a past lesson is automatically a current requirement. Return candidate lessons or records to the user or authorized record custodian for review; do not write authoritative records or create automation implicitly.

## Completion

Finish when the process is traced from the current state to the approved finished product across all material stages in scope, or each unavailable stage is explicitly identified. Every material interaction must be assessed or marked unknown; every finding must have a grounded cause, classification, prevention point, verification measure or precise evidence blocker, and any required decision. Report no material conflict only within the assessed scope and assumptions. If essential evidence is missing, return a bounded partial report instead of declaring the future safe. Stop at the investigation boundary; do not perform unapproved repair or construction.
