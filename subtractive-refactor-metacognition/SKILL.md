---
name: subtractive-refactor-metacognition
description: Align an implementation with its design through evidence-backed, reversible pruning. Use when Codex must remove over-implementation, simplify speculative abstractions, review code that exceeds requirements, isolate deleted code safely, or diagnose and minimally recover from regressions caused by refactoring. Preserve security, compatibility, observability, migrations, error handling, concurrency controls, and operational safeguards unless evidence shows they are unnecessary.
---

# Subtractive Refactor Metacognition

Align code with its design by treating every deletion as a testable hypothesis. Preserve evidence, reversibility, and causal traceability throughout the refactor.

## Apply the core rules

1. Extract design anchors before editing.
2. Treat unanchored code as a candidate for investigation, not proof of a defect.
3. Record each proposed deletion with a stable `DEL-NNN` identifier before applying it.
4. Prefer one small, reversible, causally independent change per verification cycle.
5. Preserve the smallest meaningful restoration unit.
6. Use tests or controlled before/after checks to establish causality.
7. Restore only the smallest unit shown to be necessary.
8. Classify uncertainty instead of hiding it behind vague confidence.
9. Ask the user only when an unknown blocks the core requirement or the action is high-risk, irreversible, or externally consequential.
10. Keep reports compact; expose decisions, evidence, risk, verification, and unresolved unknowns rather than private reasoning.

## Use evidence in priority order

Prefer evidence in this order:

1. Explicit user instructions
2. Design documents and acceptance criteria
3. Public contracts, schemas, and compatibility documentation
4. Tests and fixtures
5. Existing callers and observed runtime usage
6. Migration notes and version history
7. Comments
8. Naming and inferred intent
9. Assumptions

When sources conflict, record a typed unknown. Do not silently choose the source that makes deletion easier.

## Follow the pruning workflow

### 1. Establish scope and anchors

Inspect the user request, design sources, relevant implementation, tests, schemas, callers, and nearby operational code. Create stable anchor IDs such as `A-001` for each required behavior or constraint.

Treat the following as valid anchors even when a feature design omits them:

- security and authorization boundaries
- public API and stored-data compatibility
- migration and rollback behavior
- observability and incident diagnosis
- error handling and partial-failure recovery
- ordering, retry, concurrency, and locking guarantees
- performance or cost limits

If no authoritative design exists, derive provisional anchors from the strongest available evidence and record a `Requirement Unknown` or `Context Unknown`.

### 2. Map implementation to anchors

Map every in-scope function, branch, abstraction, configuration point, or module to one or more anchors. Assign one status:

- `anchored`: directly justified by evidence
- `weak_anchor`: indirectly justified or supported by low-authority evidence
- `intent_unknown`: unusual or apparently extra, but plausibly deliberate
- `unanchored`: no supporting evidence found after relevant inspection

Do not delete `intent_unknown` code until impact and risk have been checked. Record the evidence inspected, not merely the conclusion.

### 3. Form deletion hypotheses

Create a `DELETE_CANDIDATE` only after mapping. State:

- stable flag ID
- exact location and smallest restoration unit
- anchor status and removal rationale
- expected behavior change, including an expectation of no change
- risk level and relevant unknowns
- checks capable of detecting a regression

Typical candidates include dead code, duplicate behavior, unused abstractions, speculative features, redundant branches, obsolete compatibility paths, excessive configurability, and unreachable fallbacks.

Treat authorization, payments, data deletion, migrations, public contracts, serialization, compatibility shims, production observability, and concurrency controls as high-risk by default. Defer or request clarification unless authoritative evidence and strong verification make the change safely reversible.

Before recording candidates, read [references/checkpoint-templates.md](references/checkpoint-templates.md) and use only the fields relevant to the task.

### 4. Run a soft checkpoint

Before deletion, verify that the current goal, anchors, candidate, assumptions, unknowns, rollback plan, and tests still agree.

Proceed automatically when the edit is local, reversible, bounded, and testable. Defer or ask when the edit is broad, irreversible, security-sensitive, compatibility-sensitive, destructive to user data, or cannot be evaluated against the core requirement.

A `SOFT_CHECKPOINT` is a review boundary, not a mandatory pause.

### 5. Quarantine before deleting

Preserve enough information to restore the candidate before modifying production code:

1. Assign its `DEL-NNN` flag.
2. Capture the removed diff or code in a quarantine record.
3. Record the smallest restoration unit and why it appeared removable.
4. Record the verification plan.

Prefer this project-local structure when repository policy permits generated metadata:

```text
.codex/subtractive/
  deletion-manifest.md
  checkpoints/
  quarantine/
```

Otherwise, preserve the same information in working notes and the final report. Do not leave large commented-out blocks or dead-code markers in production files. Do not overwrite unrelated user changes.

### 6. Apply one causal unit

Remove or simplify the smallest unit that tests the hypothesis: one branch, helper, wrapper, fallback, validation path, or configuration option.

Do not combine unrelated deletions. Avoid mixing deletion with formatting churn, renames, dependency upgrades, or broad rewrites because those changes weaken causal attribution.

### 7. Verify immediately

Run the narrowest relevant check after each causal unit, then expand verification as risk warrants:

1. Parse, typecheck, or compile
2. Lint and formatting checks
3. Targeted unit tests
4. Regression tests for affected behavior
5. Integration or smoke tests
6. Manual reproduction
7. Acceptance review against design anchors

Record commands, results, failures, skipped checks, and coverage gaps. If the available checks cannot support the conclusion, classify `Verification Adequacy Unknown` rather than claiming success.

### 8. Handle failures causally

When any error or unexpected behavior appears, run an `ERROR_CHECKPOINT` before making more changes:

1. State observed and expected behavior.
2. List changes since the last passing check.
3. Relate the failure to each relevant deletion flag as `direct`, `probable`, `possible`, or `unlikely` with evidence.
4. Select the smallest candidate restoration that can test causality.
5. Restore that unit, rerun the failing check, and record the result.

If restoration fixes the failure, keep only the required unit and update the deletion record. If it does not, revert the trial restoration unless independently justified, then test the next hypothesis. Restore multiple units together only when interaction cannot be isolated, and record that limitation.

### 9. Complete the final review

Before finishing, confirm:

- the result matches the stated goal and anchors
- all deletion flags are `deleted`, `restored`, or `deferred`
- safety, compatibility, and operational behavior were not removed accidentally
- verification supports the causal claims
- remaining assumptions are labeled as assumptions
- unresolved unknowns are typed with impact and resolution paths
- quarantine and manifests comply with repository policy

Read [references/unknown-taxonomy.md](references/unknown-taxonomy.md) whenever uncertainty affects a deletion, restoration, verification claim, or user escalation.

## Report the result

Lead with the implementation outcome. Include only what helps the user evaluate or continue the work:

- changed files and behavior
- deletion flags grouped by deleted, restored, and deferred
- verification performed and gaps
- unresolved typed unknowns and risks
- reusable project-specific lessons as `MEMORY_CANDIDATE`
- generally reusable improvements as `SKILL_UPDATE_CANDIDATE`

Propose memory or skill updates; do not write persistent memory unless the user or active tooling authorizes it.

## Definition of done

Finish only when anchors are explicit or provisional, relevant implementation is mapped, deletions are flagged and restorable, checks have run or gaps are classified, failures have been compared with deletion flags, restoration has been minimal, remaining unknowns are typed, and the final result is reviewed against the design.
