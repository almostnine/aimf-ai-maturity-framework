# AI implementation roadmap template

A working template for building an AI implementation roadmap that starts from reality instead of ambition. It operationalizes the path of AIMF® (AI Maturity Framework) by Marco Di Santo: assess, first impact, scale, re-assess. Copy it, fill it in, and treat it as a living document.

The rule that makes it work: every phase has an exit gate. You do not move to the next phase because time passed; you move because the gate criteria are met.

---

## Phase 0: assessment (the honest snapshot)

**Goal:** know where you actually are before deciding where to go.

| Field | Your answer |
|-------|-------------|
| Overall AIMF level (-3 to +5) | |
| Strongest dimension | |
| Weakest dimension | |
| Where is value being left on the table (top 3 processes) | |
| Who owns AI in the organization today (a person you can name) | |
| What blocked or killed previous AI attempts | |

Use the [self-assessment checklist](self-assessment-checklist.md) for a first pass. Be radically honest: an assessment that flatters you produces a roadmap that fails.

**Exit gate:** leadership has seen and accepted the snapshot, including the uncomfortable parts.

---

## Phase 1: first impact (the first production win)

**Goal:** one use case in production with measurable value, built with the operational scaffold from day one, measured within weeks.

Pick the use case with this filter, in order:

1. Repetitive and frequent work, with a clear input and output
2. A human can review the result quickly
3. The process owner asks for it
4. Value is measurable against a baseline you record BEFORE building

| Field | Your answer |
|-------|-------------|
| Use case | |
| Process owner | |
| Baseline metric (hours/week, cost per task, error rate) | |
| Target | |
| Scaffold: input constraints | |
| Scaffold: decision rules and handover threshold | |
| Scaffold: output schema and validation | |
| Scaffold: human checkpoints | |
| Scaffold: monitoring and rollback | |
| Go-live date | |

**Exit gate:** the use case runs in production, the metric moved against the recorded baseline, and the process owner would object if you switched it off.

---

## Phase 2: scale (the repeatable pipeline)

**Goal:** turn the one proven case into a pipeline with shared components, so every next case ships faster than the last.

| Field | Your answer |
|-------|-------------|
| Next 3 use cases (from the phase 0 value map) | |
| What is shared across cases (patterns, components, guardrails) | |
| Who runs the pipeline (write roles, so the pipeline survives staff changes) | |
| Governance: who approves what, at which autonomy level | |
| Enablement: who gets trained, on what, when | |

**Exit gate:** at least two more cases live, built faster than the first, with shared components.

---

## Phase 3: run and re-assess (day-2)

**Goal:** systems stay reliable after go-live, and the evidence feeds the next investment decision.

Day-2 cadence per production system:

- [ ] Monitoring active (what breaks, who gets paged)
- [ ] Continuous evals (is the output still right, on top of still flowing)
- [ ] Drift control (inputs, model behavior, business rules)
- [ ] Incident handling path defined
- [ ] Human override rate tracked and reviewed
- [ ] Value evidence collected (hours saved, cost cut, revenue amplified)

**Re-assessment:** repeat the AIMF snapshot on a fixed cadence (quarterly works for most). Every case brought to steady state raises the level; the new snapshot justifies and prioritizes the next case.

**Exit gate:** there is no exit. This phase is the operating rhythm.

---

## Anti-patterns this template is designed to prevent

1. **The pilot graveyard.** Many experiments, zero production systems. Prevented by the phase 1 gate: production with a moved metric, or it does not count.
2. **The report card assessment.** A maturity score with no consequence. Prevented by phase 0 feeding directly into a value map and a first use case.
3. **The hero project.** One success that never repeats because it lived in one person's head. Prevented by the phase 2 shared-components gate.
4. **Day-2 amnesia.** Go-live treated as the finish line. Prevented by phase 3 being permanent.

---

Part of [AIMF (AI Maturity Framework) by Marco Di Santo](README.md). AIMF is a registered trademark of Marco Di Santo (EUTM 019347158).
