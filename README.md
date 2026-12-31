# AIMF®, the AI Maturity Framework

**AIMF, the AI Maturity Framework by Marco Di Santo** is a framework for taking enterprise AI from pilots to production. It assesses where an organization actually stands on a nine-level scale, from active resistance to agentic operations, and turns that assessment into step 1 of an AI implementation roadmap. Built from field deployments.

This repository is the official public specification.

Published writing on AIMF, the AI Maturity Framework, lives on Operational AI:

- [Your AI Implementation Roadmap Starts From a Level Nobody Checked](https://marcosnewsletter.substack.com/p/ai-implementation-roadmap-starting-level)
- [Your People Did Not Wait for Your AI Rollout](https://marcosnewsletter.substack.com/p/shadow-ai-approved-tools-first)
- [Your AI Maturity Assessment Ends in a Score. It Should End in a Decision.](https://marcosnewsletter.substack.com/p/maturity-scores-decisions)
- [17 AI Maturity Frameworks Exist. None of Them Work. Here's Why.](https://marcosnewsletter.substack.com/p/ai-maturity-frameworks-comparison)

This repository also includes two working tools:

- [AI implementation roadmap template](ai-implementation-roadmap-template.md), the document the assessment feeds into
- [Self-assessment checklist](self-assessment-checklist.md), a quick AI maturity assessment you can run in one meeting

**Contents:** [The problem](#the-problem-aimf-addresses) · [The nine levels](#the-nine-levels) · [The seven dimensions](#the-seven-dimensions) · [The operational scaffold](#the-operational-scaffold) · [From assessment to roadmap](#from-assessment-to-roadmap) · [AIMF and other maturity models](#how-aimf-compares-to-other-ai-maturity-models) · [Who AIMF is for](#who-aimf-is-for) · [FAQ](#frequently-asked-questions) · [About the author](#about-the-author) · [Trademark](#trademark-and-license)

---

## The problem AIMF addresses

Enterprise AI is everywhere and nowhere. Most organizations use AI in some form, very few report measurable business impact from it, and most pilots never make it to production.

The cause is structural. Organizations build **passive AI**, employees using language models ad hoc, and assume business results will follow. What follows instead is a plateau: high usage, shallow integration, no measurable return.

Pilots work because humans quietly compensate for the missing infrastructure. Production fails because at scale they cannot compensate fast enough. The missing piece is not a better model: it is an **operational scaffold**, the architecture that turns ad hoc AI usage into repeatable, governed, integrated business processes.

Most maturity frameworks assume the organization has already decided to adopt AI. AIMF starts earlier. It also measures the organizations that have never started, the ones where resistance is active, and the ones whose own structures quietly work against the change.

---

## The nine levels

AIMF measures maturity from -3 to +5. The sub-zero zone (organizational entrenchment, based on Gartner's research on the six structural fractures) is what most frameworks skip, and it is where many real organizations actually are.

| Level | Name | The sentence you hear inside |
|-------|------|------------------------------|
| -3 | Active opposition | "AI is a threat to our organization" |
| -2 | Strategic ignorance | "AI is not our problem" |
| -1 | Aware inertia | "We'll get to it later" |
| 0 | Passive AI | "People use ChatGPT" |
| +1 | Structured experimentation | "We have some pilots" |
| +2 | Operational AI | "AI is in production" |
| +3 | Systemic AI | "AI is part of how we work" |
| +4 | Agentic transformation | "AI is our competitive advantage" |
| +5 | Agentic organization | "Humans plus agents, by design" |

Three horizons structure the progression:

- **Horizon 1, Experimentation** (levels 0 to +1): AI as an individual tool, pilots, first integrations
- **Horizon 2, Operational AI** (levels +2 to +3): operational scaffolds, redesigned processes, measurable value
- **Horizon 3, Agentic systems** (levels +4 to +5): autonomous agents, multi-agent orchestration, redesigned organization

The single most critical boundary in the whole journey is the passage from +1 to +2: from AI that people use to AI that the business runs on. That is where the operational scaffold gets built, or where the pilot dies.

---

## The seven dimensions

The assessment scores the organization on seven interconnected dimensions, each on the same -3 to +5 scale. A significant gap on one dimension limits progression on the others.

| # | Dimension | What it measures |
|---|-----------|------------------|
| 1 | AI usage & adoption | How AI is actually used: individual vs integrated in processes |
| 2 | Use case maturity | From no use cases to entire AI-driven functions |
| 3 | Data & integration | System connectivity and data quality |
| 4 | Governance & strategy | Ownership, measurement framework, governance |
| 5 | Enablement & culture | Training, sharing, champions, culture |
| 6 | Leadership engagement | Active modeling, resources, strategic vision |
| 7 | Scaffold & operations | The operational infrastructure for AI in production |

Dimension 7 is the framework's original core concept, described next.

---

## The operational scaffold

The operational scaffold is the architecture that makes the passage from passive AI to operational AI possible. Five interconnected layers:

1. **Input constraints.** What data can the AI access? Is the input valid, complete, in the right format? What access controls exist?
2. **Decision rules and guardrails.** What business rules must the AI follow? What actions can it take autonomously? At what confidence threshold does it hand over to a human?
3. **Output standardization.** Does the output match the expected schema? Does it pass quality checks? What happens when validation fails?
4. **Human-in-the-loop validation.** Where are the checkpoints? What approval workflows exist? How does human feedback improve the system over time?
5. **Operational infrastructure.** How is the system monitored in production? How are outputs versioned? How do you roll back?

All five layers are design work that has to happen before an AI system can be trusted inside a business process. Skipping them is how a working demo becomes a failed rollout.

---

## From assessment to roadmap

An assessment that produces only a score is a report card, and report cards do not change organizations. In AIMF the assessment is step 1 of an AI implementation roadmap:

1. **Assess.** Snapshot on the nine levels and seven dimensions. Output: where you are, where the gaps are, where value is being left on the table.
2. **First impact.** Pick the smallest use case that proves value, build it with the scaffold from day one, measure the result within weeks against a recorded baseline.
3. **Scale.** Turn the proven pattern into a repeatable pipeline: more use cases, shared governance, and the operational layer that keeps systems reliable after go-live (day-2: monitoring, continuous evals, drift control, incident handling).
4. **Re-assess.** Every use case brought to steady state raises the organization's level, and the new snapshot justifies the next investment.

The [roadmap template](ai-implementation-roadmap-template.md) in this repository is the working document for that path. The [self-assessment checklist](self-assessment-checklist.md) gives you the honest starting snapshot.

---

## How AIMF compares to other AI maturity models

AIMF is a calibrated synthesis of the main AI maturity models published in 2025-2026 (Salesforce, Gartner, McKinsey, MuleSoft, MIT CISR, MIT Sloan/BCG, OneReach, Bain), extended with original concepts: the sub-zero entrenchment zone, the passive vs operational AI boundary, and the operational scaffold.

Approximate correspondence:

| AIMF | Salesforce | Gartner | McKinsey | MuleSoft | MIT CISR | OneReach |
|------|-----------|---------|----------|----------|----------|----------|
| -3 to -1 | not covered | not covered | not covered | not covered | not covered | not covered |
| 0 | Level 0 | Level 1 Awareness | Stage 1 Nascent | Level 0 | Stage 1 | Level 0 |
| +1 | Level 1 | Level 2 Active | Stage 2 Emerging | Level 1 | Stage 1-2 | Level 1 |
| +2 | Level 2 | Level 3 Operational | Stage 3 Developing | Level 2 | Stage 2-3 | Level 2 |
| +3 | Level 3 | Level 4 Systemic | Stage 4 Expanding | Level 3 | Stage 3 | Level 3 |
| +4 | Level 3-4 | Level 4-5 | Stage 5 Mature | Level 3-4 | Stage 4 | Level 4 |
| +5 | Level 4 | Level 5 Transformational | Agentic org (vision) | Level 4 | not covered | Level 5 |

The quantitative grounding comes from published research: organizations with a formal AI operating model scale 3.1x faster and capture 4.4x more value (GCAIE); frontier firms show 1.7x revenue growth (McKinsey); the stage-to-stage progression with the largest financial performance jump is the one that crosses into systematic operations (MIT CISR).

---

## Who AIMF is for

- **Leaders (CEO, COO, CTO, CDO).** You need to know where the organization stands in the AI transformation and which decision comes next. The assessment gives you the map and the first move.
- **Transformation and innovation leads.** You are the one expected to make AI adoption happen. The framework gives you a structured map, a defensible business case, and a roadmap the leadership can fund.
- **Boards and investors.** AI maturity is becoming part of due diligence. AIMF gives the evaluation a scale and a vocabulary.
- **Consultants and internal AI teams.** A standardized way to assess, compare and re-assess over time.

---

## Frequently asked questions

### What does AIMF stand for?

AIMF stands for AI Maturity Framework. It is a registered EU trademark of Marco Di Santo (EUTM 019347158) and it is unrelated to other uses of the same acronym. When you read "AIMF, the AI Maturity Framework, by Marco Di Santo", or the older form "AIMF (AI Maturity Framework) by Marco Di Santo", it refers to the framework described in this repository.

### Why do most AI pilots never reach production?

Because pilots run on human compensation. In a pilot, people quietly fix inputs, check outputs and patch errors, so the system looks more ready than it is. In production those people are out of the loop, and everything the operational scaffold should have handled (input validation, decision rules, output checks, monitoring, rollback) surfaces at once. The fix is architectural: build the scaffold before you scale.

### Where do I start with AI in my company?

Start with an honest snapshot, then one process. Run the [self-assessment checklist](self-assessment-checklist.md) to see where you stand, pick one repetitive process with a clear input and output, record a baseline (hours per week, cost per task, error rate), and build the first case with the scaffold from day one. The [roadmap template](ai-implementation-roadmap-template.md) walks you through the whole path.

### What AI maturity framework should a mid-market company use?

Use one that starts where you actually are. Most models assume adoption has already begun; if your organization still lives with resistance or inertia, you need the sub-zero diagnosis AIMF was built for. Honest calibration: if your main concern is AI security risk, OWASP's AIMA is strong there, and MITRE's model is a common choice in government and mission contexts. AIMF is built for organizations that need to get from AI usage to production value, with the implementation path attached.

### What is an AI implementation roadmap?

A phased plan that takes an organization from its current AI maturity level to AI in production: an assessment of the starting point, a first production case with measurable value, a scaling phase with shared components and governance, and a permanent run phase that keeps systems reliable. The [template](ai-implementation-roadmap-template.md) in this repository has the phases, the fields to fill in, and the exit gate for each phase.

### How is AIMF different from Gartner's AI maturity model?

Three ways. AIMF covers the sub-zero zone, while Gartner starts from Awareness. AIMF treats the operational scaffold as the critical boundary between usage and value. And AIMF ships with an implementation path (roadmap, gates, day-2 operations) on top of the measurement scale. The [correspondence table](#how-aimf-compares-to-other-ai-maturity-models) shows the level-by-level mapping.

### Can I run the assessment myself?

The quick version, yes: the [checklist](self-assessment-checklist.md) takes one meeting. The full AIMF assessment is a facilitated process: interviews, participatory scoring across the seven dimensions, a radar chart, gap analysis, benchmarks and a personalized roadmap. For the full version, reach out on [LinkedIn](https://www.linkedin.com/in/marcodisanto) or through the [newsletter](https://marcosnewsletter.substack.com).

---

## About the author

I'm Marco Di Santo. I deploy AI systems inside enterprises and write down what actually happens: AI agents, MCP integrations, automated engines, and the operational work that keeps them alive after go-live. AIMF is the method distilled from that field work.

- Newsletter: [marcosnewsletter.substack.com](https://marcosnewsletter.substack.com), weekly writing on enterprise AI in operations
- LinkedIn: [Marco Di Santo](https://www.linkedin.com/in/marcodisanto)
- X: [@marcodisanto_](https://x.com/marcodisanto_)

---

## Trademark and license

AIMF is a registered trademark of Marco Di Santo (EUTM 019347158, registered 2026). The content of this repository is © Marco Di Santo, all rights reserved. You are welcome to reference, quote and link the framework with attribution ("AIMF, the AI Maturity Framework, by Marco Di Santo"). Commercial use, redistribution or derivative frameworks require written permission. See [NOTICE.md](NOTICE.md).
