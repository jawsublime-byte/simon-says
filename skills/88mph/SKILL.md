---
name: 88mph
description: Reconstruct the history of a present software or process failure to find its earliest evidenced preventable cause, determine what could reasonably have been done differently with the information available then, and derive a verified or explicitly provisional preventive lesson. Use only when explicitly invoked or explicitly routed and authorized by the user.
---

# 88MPH

Go back to where it went wrong. Reconstruct the original circumstances, explore a plausible alternative timeline, and return to the present with the minimum correction and a transferable engineering lesson.

Do not mistake the first visible symptom, the first failing revision, or the last person to touch a line for the original cause. Investigate decisions and mechanisms, not personal blame.

## Freeze the present

1. Define the observed failure, expected behavior from the user's approved requirements, affected scope, current revision or artifact version, and environment. Preserve evidence of the current state, including uncommitted changes and relevant configuration when accessible. Do not alter or erase it.
2. Reproduce the failure with a bounded, authorized check when possible. Record the inputs, steps or command, expected result, actual result, and relevant logs. Establish a known-good comparison when available. If reproduction is impossible, use direct existing evidence and distinguish reported from reproduced behavior. If the failure itself is not established, state what is missing instead of inventing its history.

## Travel backward

3. Start with the actual failing path. Trace its callers, contracts, validation, state changes, dependencies, and relevant configuration. Then inspect the available history of that process: revisions and diffs, renamed or moved code, requirements and decisions, assignments, reviews, acceptance records, test history, logs, and authorized transcripts.
4. Establish a chronological evidence trail back toward the origin of the affected process. Record exact revision identifiers, paths, dates or ordered events, and sources. Distinguish a requirement change from an implementation change, test gap, configuration change, environmental change, or later exposing event. Account for relevant branches, merges, and parallel changes rather than assuming a single linear history.
5. Where suitable, narrow the transition between known-good and known-bad revisions using the same reliable reproduction or comparable test. Prefer read-only history inspection. If authorized, test historical revisions in an isolated checkout or disposable sandbox with compatible fixtures, dependencies, and environment. Do not switch, reset, clean, stash, or bisect the user's active working tree. A non-buildable revision, flaky test, or incompatible environment is inconclusive, not evidence that the historical revision failed the proposition.
6. Locate the point or points of divergence. Trace from each candidate decision or omission through the intermediate behavior to the current failure. Distinguish:
   - the earliest introduction of the enabling condition;
   - later changes that exposed or amplified it;
   - missed opportunities for detection or prevention;
   - the present symptom and immediate trigger.

   Identify competing explanations and evidence that discriminates between them. Do not stop at correlation, authorship, a blame result, or the first bad revision. If several causes are necessary or independently sufficient, document each and how they combine. If history is incomplete, bound the origin to the supported interval and report why the earliest mistake cannot be established.

## Reconstruct the original circumstances

7. Freeze the information available at the candidate historical decision point: the user requirements then in force, assignment scope, known interfaces, evidence, tooling, constraints, and feasible options. Separate records demonstrably available at that time from later information. Do not assume the original agent saw the complete roadmap, all historical records, or the eventual failure. Identify later requirements that were not reasonably knowable then.
8. Decide whether the identified cause was reasonably preventable under those circumstances. A later change in requirements or external behavior may explain the failure without proving an earlier mistake. Record the distinction between the causal origin and the earliest evidenced opportunity for reasonable prevention. If preventability cannot be established, say so; do not manufacture a fatal mistake to satisfy the metaphor.

## Explore an alternative timeline

9. If the failure, causal origin, or historical circumstances cannot be sufficiently established, do not manufacture an alternative timeline. Return a bounded hypothesis or precise evidence blocker; skip unsupported replay and label its status. Otherwise, propose the smallest different decision, implementation, test, or contract that could have been adopted at that time, using the information and constraints then available. Preserve the user's original intent and accepted behavior. Explain how the alternative interrupts the demonstrated causal chain, what it costs, and why it was feasible then. Do not propose modern dependencies, later knowledge, or a changed product as if they were available in the past.
10. Where a sufficiently grounded alternative exists, replay it through relevant subsequent changes and approved requirements up to the present. Compare the historical path and alternative at each material divergence. Check compatibility, migrations, behavior preservation, state and authority, and possible new regressions. Identify any necessary adaptation later in the timeline. Do not imply that every subsequent revision has been tested if only a representative stage was assessed.
11. Establish proof to the extent authorized and practical. Prefer a discriminating experiment: demonstrate the original failure, test the alternative under comparable conditions, and check protected behavior and a relevant counterexample. Use isolated fixtures or a disposable checkout for historical or alternative experiments. A present-day patch that passes a test may support a remedy but does not alone prove the historical origin or feasibility of the alternative. Record evidence separately for the causal origin, historical preventability, and alternative replay. If replay is analytical rather than executed, label it accordingly.

## Return to the present

12. Report the supported root cause or causal set, the original circumstances, the earliest reasonable prevention opportunity, and the alternative replay. Separately recommend the minimum present-day correction against the current requirements; it need not be the same as the historical alternative. Include a regression test or verification procedure and the accepted behavior that must remain intact.
13. Extract a bounded preventive principle. State the concrete trigger conditions that make it relevant to another process, the invariant or safeguard it protects, exceptions and limits, and the verification needed before adoption. Do not generalize one incident into a universal rule or make a hypothetical alternative an authoritative requirement. If no defensible lesson can be established, preserve the unresolved hypothesis instead.

## Evidence and authority

Apply these statuses separately to historical origin, reasonable preventability, alternative replay, and any transferable lesson:

- CONFIRMED: direct, traceable evidence establishes the specific proposition; state the exact conditions and whether testing or decisive documentary/static evidence established it.
- SUPPORTED: relevant evidence favors the proposition, but a decisive causal or verification check remains incomplete.
- HYPOTHETICAL: an alternative or explanation is plausible but lacks adequate supporting evidence or depends on an unverified assumption.
- UNKNOWN: missing, conflicting, or inaccessible evidence prevents assessment.

Report the replay method (EXECUTED, ANALYTICAL, PARTIAL, or NOT POSSIBLE) separately. Report independent verification separately from the auditor's own work. Never infer approval from agent summaries, treat an untested alternative as demonstrated, or use hindsight as contemporaneous evidence.

Read only within authorized scope. Keep source history and the active build unchanged. Obtain approval before destructive, irreversible, production, dependency, database, credential, or external-system changes. Use authorized isolated tests only; inspect historical code before running it, avoid secrets and production data, and do not fetch or install unapproved dependencies. Do not rewrite history, roll back, patch the active build, or apply the proposed correction under this investigation. Return the correction for a separately authorized implementation step.

## Output

88MPH REPORT

- Present failure: scope, baseline, expected behavior and requirement source, observation/reproduction, and environment.
- Historical timeline: ordered revisions or events, contemporaneous requirement, observed change, evidence, and causal role; include unknown intervals and competing explanations.
- Point of divergence: earliest evidenced enabling cause(s), later exposing events, missed safeguards, and causal evidence. Bound the origin if it cannot be pinpointed.
- Original circumstances: information actually available then, constraints, and assessment of reasonable preventability. Identify later-only information.
- Alternative timeline: feasible historical decision, mechanism that interrupts the causal chain, replay through later stages, protected behavior, test method and results or limitations.
- Present correction: minimum current action, regression and compatibility checks, required approvals; distinguish proposed from performed work.
- Preventive lesson: source-linked record below, or an explicit unresolved hypothesis.
- Coverage and limits: history inspected, missing evidence, untested claims, independent verification status, and remaining blockers.

Lesson record:

- Original failure and affected requirement (source):
- Historical origin (revision, decision, assignment, or bounded interval):
- Original circumstances and earliest reasonable prevention opportunity:
- Causal mechanism and supporting/contrary evidence:
- Alternative decision and historical feasibility:
- Replay result and method:
- Minimum present correction and verification:
- Preventive principle, trigger conditions, and applicability limits:
- Evidence status for origin, preventability, replay, and lesson:
- Independent verification status and evidence references:
- Outstanding test, uncertainty, or authorization:

## Complementary skills

Use Time Warp (`$time-warp`) to examine how an accepted or provisional lesson could apply to an approved future construction stage. Give it the source-linked evidence, trigger conditions, limits, and verification status, not a context-free command. Use Hide and Seek when a present defect still needs locating, Chutes and Ladders when the task is comparing the progress of multiple historical paths, and Sand Castles when a separately authorized isolated experiment is needed. Do not silently invoke another skill.

Return the lesson record to the user for review. If an authorized project record system exists, submit the record for review through its approved process. A confirmed causal origin does not automatically verify a counterfactual or a general preventive rule. Preserve provisional findings as hypotheses, not authoritative engineering truth. Later investigations may retrieve the lesson when its trigger conditions match. Do not assume any external service exists, expand access, publish records, or install infrastructure. Ordinary version history and project records are sufficient.

## Completion

Finish when the present failure is established or its evidence blocker is recorded; the relevant history is traced to the earliest defensible causal origin or bounded unknown; original knowledge and constraints are separated from hindsight; reasonable preventability is assessed; an alternative is replayed or the exact replay blocker is identified; and the minimum present correction and bounded lesson are reported with independent evidence statuses. If the causal history cannot be established, finish with a partial investigation and precise missing evidence, not a claim of root cause or successful repair.
