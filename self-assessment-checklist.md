# AIMF self-assessment checklist

A quick AI maturity assessment you can run in one meeting: an honest snapshot of where your organization stands on the scale of AIMF® (AI Maturity Framework) by Marco Di Santo. The full assessment is a facilitated process, with interviews and scoring across seven dimensions; this quick version is enough to know which conversation you should be having first.

Answer each statement with yes or no, and count the yes answers per block. The rule of the game is radical honesty: answer for how the organization behaves on a normal Tuesday.

---

## Block A: the adoption line

1. [ ] Leadership talks about AI as an opportunity, without framing it primarily as a risk or a threat
2. [ ] Someone is explicitly responsible for AI, a single person you could name
3. [ ] There is at least one budgeted AI initiative this year
4. [ ] Employees are allowed to use AI tools without hiding it

**Mostly no:** you are in the sub-zero zone (levels -3 to -1). The blocker is organizational, and no tool purchase will fix it. The first move is a leadership conversation about what the resistance is protecting.

---

## Block B: from usage to experimentation

1. [ ] People use AI tools regularly for their individual work
2. [ ] There is a list, anywhere, of the AI use cases being tried
3. [ ] At least one pilot has a defined owner and a defined goal
4. [ ] You have recorded a baseline metric (time, cost, errors) for at least one process you want AI to improve

**Mostly yes to block A, mostly no here:** you are at level 0, passive AI. Usage is real but value is invisible, because nothing is measured and nothing is integrated.

---

## Block C: the critical boundary (pilot to production)

1. [ ] At least one AI system runs inside a business process in production, with real inputs and real consequences
2. [ ] That system has defined input constraints (what data it can access, in what format)
3. [ ] That system has explicit decision rules, including the threshold at which it hands over to a human
4. [ ] Its outputs are validated against a schema or quality checks before they reach the next step
5. [ ] Someone monitors it, and there is a way to roll back
6. [ ] If you switched it off tomorrow, a process owner would object within a day

**Mostly no:** you are at level +1, structured experimentation. This is the boundary where most organizations stall, and what is missing is the operational scaffold. **Mostly yes:** you have crossed into level +2, operational AI.

---

## Block D: from systems to system

1. [ ] More than one AI system is in production, in more than one function
2. [ ] New use cases reuse shared components, guardrails and patterns, so each one ships faster than the last
3. [ ] There is a governance path: who approves what, at which level of autonomy
4. [ ] AI performance (value delivered, override rate, incidents) is reviewed on a fixed cadence
5. [ ] Training and enablement exist for the people whose work changed

**Mostly yes:** you are at level +3 or above, and the conversation shifts to agentic readiness: autonomy levels, multi-agent orchestration, and the organizational redesign they require.

---

## Reading your result

| Your profile | Level band | The move that matters next |
|--------------|-----------|-----------------------------|
| Block A mostly no | -3 to -1 | Leadership conversation about the resistance, before any tool |
| Block A yes, B mostly no | 0 | Pick one process, record a baseline, structure one experiment |
| Block B yes, C mostly no | +1 | Build the operational scaffold around your best pilot |
| Block C mostly yes | +2 | Repeat the pattern: shared components, second and third case |
| Block D mostly yes | +3 and up | Day-2 discipline and agentic governance |

Whatever your profile, the number is the least important part of the result. What matters is that it hands you the first line of your [AI implementation roadmap](ai-implementation-roadmap-template.md).

---

Part of [AIMF (AI Maturity Framework) by Marco Di Santo](README.md). AIMF is a registered trademark of Marco Di Santo (EUTM 019347158).
