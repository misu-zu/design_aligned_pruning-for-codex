# Unknown taxonomy

Classify uncertainty before deciding whether to proceed, defer, restore, or ask the user.

## Contents

- Record format
- Unknown types
- Handling rules
- Metacognitive probes

## Record format

```yaml
UNKNOWN:
  type: ...
  assumption: ...
  impact: ...
  evidence_checked: ...
  resolution_path: ...
  blocking_level: none | low | medium | high
```

## Unknown types

1. **Requirement Unknown** — The goal, expected behavior, acceptance criteria, or success condition is unclear.
2. **Intent Unknown** — Code or behavior looks unusual but may be deliberate.
3. **Context Unknown** — Historical decisions, prior discussion, or surrounding project context is missing.
4. **Execution Environment Unknown** — Behavior depends on runtime, OS, toolchain, deployment, feature flags, environment variables, or infrastructure.
5. **Input and Data Contract Unknown** — Data shape, validity, nullability, encoding, trust level, size, or lifecycle is unclear.
6. **Dependency Behavior Unknown** — Library, framework, SDK, API, model, or service behavior is uncertain.
7. **State, Ordering, and Concurrency Unknown** — Behavior under retries, stale state, simultaneous access, partial failure, or ordering changes is unclear.
8. **Safety and Trust Boundary Unknown** — Trust level, permissions, secret handling, input safety, or output exposure is unclear.
9. **Scale and Performance Envelope Unknown** — Expected size, rate, latency, memory, or cost envelope is unclear.
10. **Compatibility Unknown** — Existing users, callers, APIs, saved data, prompts, workflows, or integrations may depend on current behavior.
11. **Verification Adequacy Unknown** — Tests, review coverage, or validation evidence may be insufficient.
12. **Operational Unknown** — Production behavior, monitoring, rollback, logging, recovery, or incident response is unclear.
13. **Causality and Change-Impact Unknown** — It is unclear whether a change or deletion caused the observed behavior.
14. **Source and Evidence Unknown** — Information may be stale, unsourced, generated, contradictory, or low-authority.
15. **Unknown Unknown Probe** — Risks may only appear through integration, real data, staging, fuzzing, canaries, or adversarial tests.

## Handling rules

1. Choose the narrowest applicable type.
2. State the working assumption without presenting it as fact.
3. Explain the effect of being wrong.
4. Inspect local evidence before asking the user.
5. Continue when the action is bounded, reversible, and adequately testable.
6. Escalate when uncertainty affects irreversible changes, user data, security, legal or compliance duties, public compatibility, or the core requirement.
7. Carry unresolved uncertainty into the deletion record and final review.
8. Use multiple records when distinct unknowns require different evidence or resolution paths.

## Metacognitive probes

At planning boundaries, before deletion, after failure, between competing hypotheses, and before completion, ask operationally:

1. Does the current work still match the goal?
2. Is this behavior unsupported, or is its intent merely unknown?
3. Could compatibility, safety, operations, or failure recovery justify it?
4. Is the failure causally related to a flagged deletion?
5. Is an assumption being treated as fact?
6. What is the smallest meaningful restoration unit?
7. Which check can verify this decision?
8. Has each material unknown been classified?
9. Is user input truly required, or can work proceed safely and reversibly?
