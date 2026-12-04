# Pre-Sales Pursuit Lifecycle Skill

An AI skill for running an IT services pre-sales pursuit end to end — from opportunity intake and deal shaping through RFP shredding, executive narrative, solution/pricing/SOW governance, red team review, and post-submission handover — structured around **eight phases, six human-approved gates, and 14 governed pre-sales skills** mapped to the APQC Process Classification Framework (PCF).

## What's Included

- **[`SKILL.md`](SKILL.md)** — Core pursuit lifecycle instructions, routing table, statement classification rules (`fact`, `assumption`, `hypothesis`, `recommendation`, `commitment`), halt conditions, and cross-artifact consistency checks.
- **[`references/gates.md`](references/gates.md)** — Gate 1–6 decision criteria, named approvers, required evidence, and mandatory halt conditions.
- **[`references/skill-catalogue.md`](references/skill-catalogue.md)** — Catalogue of all 14 governed pre-sales skills (mapped to APQC PCF IDs), their outputs, and quality checks.
- **[`references/output-contracts.md`](references/output-contracts.md)** — Standard formats for classified statements, halt notices, and gate decision records.
- **[`assets/presales-pursuit-lifecycle.bpmn`](assets/presales-pursuit-lifecycle.bpmn)** — BPMN 2.0.2 process diagram of the complete pursuit lifecycle (open in [bpmn.io](https://demo.bpmn.io/) or Camunda Modeler).

## Lifecycle Overview

| Phase | Scope | Gate |
|---|---|---|
| **0. Intake & Qualification** | Opportunity record, problem statement, MEDDPICC score, SA capacity | **Gate 1:** Qualify / Monitor / Partner / No-Bid |
| **1. Pre-RFP Deal Shaping** | Capture workshop, Deal Shape Pack, value model, competitor view | **Gate 2:** Approve Deal Shape Pack |
| **2. Market Engagement & RFI** | RFI response, clarification questions, value baseline update | Feeds Phase 3 |
| **3. RFP Ingestion & Bid Qualification** | Tender shredding, compliance matrix, clarifications, re-qualification | **Gate 3:** Bid / Bid with Conditions / No-Bid |
| **4. Executive Narrative Spine** | Credentials, Proposal Control Spine, proof matrix | **Gate 4:** Approve Narrative Spine |
| **5. Solution, Pricing & SOW** | Storyboards, HLD, WBS/blend, commercial risk scan, chapters, reconciliation | **Gate 5:** Approve Solution, Pricing & SOW |
| **6. Red Team & Submission Clearance** | Simulated evaluation, remediation, decision records | **Gate 6:** Submit / Withdraw |
| **7. Post-Submission** | BAFO strategy, clarification defence, handover pack, win/loss debrief | Pursuit Closed |

## Licence

MIT License — Copyright (c) 2026 Gary Wallage. See [`LICENSE`](LICENSE).
