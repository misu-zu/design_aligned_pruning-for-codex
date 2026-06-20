# Checkpoint and record templates

Use these schemas selectively. Omit fields that do not improve reversibility, risk assessment, or causal verification.

## Contents

- Anchor and implementation mapping
- Deletion planning
- Checkpoints and verification
- Restoration and final review
- Reusable lessons

## Anchor and implementation mapping

```yaml
ANCHOR_MAP:
  - id: A-001
    source: design.md#section
    requirement: ...
    expected_behavior: ...
    verification: ...

IMPLEMENTATION_MAP:
  - location: src/example.ts:parseInput
    anchors: [A-001]
    anchor_status: anchored | weak_anchor | intent_unknown | unanchored
    evidence_checked: [...]
    notes: ...
```

## Deletion planning

```yaml
DELETE_CANDIDATE:
  id: DEL-001
  location: ...
  anchor_status: unanchored | weak_anchor | intent_unknown
  reason: ...
  expected_effect: ...
  risk: low | medium | high
  restore_unit: ...
  tests_to_run: [...]
  unknowns: [...]

SOFT_CHECKPOINT:
  goal: ...
  design_anchors_in_scope: [...]
  planned_deletions: [...]
  assumptions: [...]
  unknowns: [...]
  rollback_plan: ...
  blocking_level: none | low | medium | high
  decision: proceed | defer | ask_user

DELETION_RECORD:
  id: DEL-001
  location: ...
  removed_summary: ...
  reason: ...
  design_anchor_relation: no_anchor | duplicate_of_A-003 | obsolete_under_A-002
  quarantine_ref: ...
  restore_unit: ...
  verification_plan: ...
  status: isolated | deleted | restored | deferred
```

## Checkpoints and verification

```yaml
VERIFY:
  commands_or_checks: [...]
  passed: true | false
  failures: [...]
  coverage_gaps: [...]

ERROR_CHECKPOINT:
  observed_behavior: ...
  expected_behavior: ...
  failing_check: ...
  recent_changes: [...]
  related_deletion_flags:
    - id: DEL-001
      relation: direct | probable | possible | unlikely
      reason: ...
  unknowns: [...]
  next_action: restore_minimal | investigate_non_deletion_cause | ask_user
```

## Restoration and final review

```yaml
RESTORE_ATTEMPT:
  flag_id: DEL-001
  restored_unit: ...
  reason: ...
  verification: ...
  result: fixed | not_fixed | partially_fixed
  next_action: keep_restored | revert_restore | test_next_candidate

FINAL_REVIEW:
  goal_matched: true | false
  anchors_covered: [...]
  remaining_unanchored_code: [...]
  deletion_flags:
    deleted: [...]
    restored: [...]
    deferred: [...]
  tests_run: [...]
  unresolved_unknowns: [...]
  compatibility_risks: [...]
  recommendation: ...
```

## Reusable lessons

```yaml
MEMORY_CANDIDATE:
  trigger: ...
  lesson: ...
  evidence: ...
  scope: project_specific | general_skill
  caution: ...

SKILL_UPDATE_CANDIDATE:
  trigger: ...
  proposed_change: ...
  evidence: ...
  expected_benefit: ...
  caution: ...
```
