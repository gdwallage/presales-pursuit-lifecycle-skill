# Pre-Sales Pursuit Lifecycle — Governed Bid & Deal-Shaping Skill

> **Author & Owner:** Gary Wallage · **Licence:** Proprietary — All Rights Reserved ([`LICENSE`](LICENSE)). Viewing and evaluation only; licensed use by Gary Wallage only.

An AI agent governance skill for running an IT services pre-sales pursuit end to end — from opportunity intake and pre-RFP deal shaping through tender shredding, executive narrative freeze, solution/pricing/SOW reconciliation, red team scoring, and post-submission delivery handover.

The skill orchestrates **8 pursuit phases**, **6 human-approved stage gates**, **6 mandatory halt conditions**, and **14 governed pre-sales skills** aligned to the **APQC Process Classification Framework (PCF)**, accompanied by an executable-ready **BPMN 2.0.2** process diagram.

---

## Pursuit Lifecycle & Stage-Gate Architecture

```mermaid
flowchart LR
    P0["Phase 0\nIntake & Qualification"] --> G1{"Gate 1\nQualify"}
    G1 -->|Qualify| P1["Phase 1\nPre-RFP Deal Shaping\n(10-Part Deal Shape Pack)"]
    G1 -.->|Monitor / Partner / No-Bid| END1["Hold / Close"]
    P1 --> G2{"Gate 2\nDeal Shape"}
    G2 -->|Approve| P2["Phase 2 (Optional)\nMarket Engagement & RFI"]
    P2 --> P3["Phase 3\nRFP Ingestion &\nBid Qualification"]
    P3 --> G3{"Gate 3\nBid Decision"}
    G3 -->|Bid| P4["Phase 4\nExecutive Narrative Spine\n& Proof Matrix"]
    G3 -.->|No-Bid| END2["Close"]
    P4 --> G4{"Gate 4\nNarrative Spine\n(Drafting Freeze)"}
    G4 -->|Approve| P5["Phase 5\nSolution, Pricing, SOW\n& Reconciliation"]
    P5 --> G5{"Gate 5\nOffer Approval"}
    G5 -->|Approve| P6["Phase 6\nRed Team Evaluation\n& Clearance"]
    P6 --> G6{"Gate 6\nSubmit / Withdraw"}
    G6 -->|Submit| P7["Phase 7\nPost-Submission\n(BAFO, Handover, Debrief)"]
```

---

## Core Governance Rules

These rules override any looser step-level instructions ([`SKILL.md`](SKILL.md)):

1. **Humans Decide & Sign:** The AI analyses, drafts, and cross-checks. Only a named human approver at a gate can approve a decision or sign a commitment.
2. **Every Statement Is Classified:** Every claim carries a type, source pointer, and confidence rating (`high` / `medium` / `low`):
   - `fact` — Verifiable from tender text, signed agreements, audited engagements, or published benchmarks.
   - `assumption` — Working condition needed to scope/price; flows automatically into the risk register and SOW.
   - `hypothesis` — Unconfirmed belief about buyer motive, budget, or competitor stance; must be tested before Gate 4.
   - `recommendation` — Non-binding advice for the bid team.
   - `commitment` — Binding SLA, fixed price, availability target, liability cap, or indemnity; always marked `status: draft` requiring Delegated Authority sign-off.
3. **Halt, Do Not Improvise:** Six hard halt triggers stop work immediately and emit a structured Halt Notice ([`references/output-contracts.md`](references/output-contracts.md)):
   - **Halt 1:** Mandatory tender sections or evaluation criteria are missing.
   - **Halt 2:** Lead Solution Architect capacity is not confirmed by name and period.
   - **Halt 3:** A mandatory client knockout criterion cannot be met.
   - **Halt 4:** An unapproved margin exception, unpriced commitment, or uncapped liability appears without an executive waiver.
   - **Halt 5:** The bid timeline leaves insufficient time for a genuine red team review.
   - **Halt 6:** A required input is missing or a claim lacks a verifiable source.
4. **Gate Discipline:** No RFP response work before Gate 2; no proposal chapter drafting before Gate 4; no submission with an open blocking deficit from Red Team review.
5. **Bidirectional Artifact Reconciliation:** Every claim in the Executive Summary must trace top-down to design, WBS, pricing, and SOW clauses; every client dependency and assumption in design/WBS/pricing must trace bottom-up into the SOW schedule and risk register.
6. **Ethical Competitive Intelligence:** Positioning is built on verifiable strengths; no disparagement or confidential competitor data; every insight is tagged as *public fact*, *customer intelligence*, or *internal hypothesis*.

---

## The Six Human-Approved Stage Gates

Full pass criteria, decision options, and escalation paths are in [`references/gates.md`](references/gates.md):

| Gate | Phase | Decision Owner | Core Evidence Required |
|---|---|---|---|
| **Gate 1 — Qualify** | Phase 0 | Account Director & Pre-Sales Lead | Weighted MEDDPICC memo; named SA capacity; margin hurdle view |
| **Gate 2 — Deal Shape** | Phase 1 | VP Sales & Enterprise Architecture Lead | 10-part Deal Shape Pack (incl. *Postcard from the Future*), labelled value claims, win themes |
| **Gate 3 — Bid Decision** | Phase 3 | Bid Review Board & Managing Director | Shredded Compliance Traceability Matrix; knockout pass/fail results; final-RFP re-qualification |
| **Gate 4 — Narrative Spine** | Phase 4 | Executive Sponsor & Bid Director | Executive Summary; differentiator-to-evidence proof matrix; win-theme attribution |
| **Gate 5 — Offer Approval** | Phase 5 | Delivery Head & Commercial Finance Director | HLD & storyboards; WBS & blend; cost-to-serve; draft SOW; commercial risk scan; zero reconciliation mismatches |
| **Gate 6 — Submit** | Phase 6 | Executive Sign-Off Panel (CEO, CFO, Legal Counsel) | Red team score & punch-list; clear reconciliation; complete gate decision records; zero blocking deficits |

---

## The 14 Governed Pre-Sales Skills (APQC PCF-Mapped)

Detailed outputs and quality checks for every skill are documented in [`references/skill-catalogue.md`](references/skill-catalogue.md):

| APQC ID | Hierarchy | Skill | Owner Role | Phase / Gate | Key Deliverable |
|---|---|---|---|---|---|
| `18116` | `3.5.1.5` | **Deal Shaper** | Lead Enterprise Architect / Deal Shaper | Phase 1 / Gate 2 | 10-part Deal Shape Pack + Postcard from the Future |
| `11785` | `3.5.3.6` | **Customer Outcome Mapper** | Business Value Architect | Phase 1–2 / Gate 2 | Value realisation model (KPI baseline vs target, financial metrics) |
| `11783` | `3.5.3.4` | **Competitor Analyser** | Competitive Intelligence Lead | Phase 1 & 3 | Competitive positioning brief & win-theme ghosting guidance |
| `11781` | `3.5.3.1` | **RFP Shredder** | Bid Manager / Intake Specialist | Phase 3 | Compliance Traceability Matrix, knockout list, clarification register |
| `11782` | `3.5.3.3` | **Bid Qualifier** | Commercial Bid Director / Gatekeeper | Gate 1 & Gate 3 | Weighted MEDDPICC memo, SA capacity & margin check |
| `11784` | `3.5.3.5` | **Executive Summary Builder** | Executive Proposal Strategist | Phase 4 / Gate 4 | Proposal Control Spine, 3–5 win themes, proof matrix |
| `11786` | `3.5.3.6.1` | **Case Study Matcher** | Knowledge & Reference Manager | Phase 4–5 | Audited STAR reference pack with NDA & referenceability status |
| `20015` | `3.5.3.7` | **Solution Storyboarder** | Lead Solution Architect | Phase 5 (post-G4) | C4/TOGAF storyboards, ITIL 4 L1–L3 tiers, waves, RACI, ISO 27001 |
| `11787` | `3.5.3.8` | **Resource Estimator** | Delivery & Resourcing Lead | Phase 5 | Delivery WBS, onshore/nearshore/offshore blend, dependencies |
| `11788` | `3.5.3.9` | **Response Writer** | Proposal Author / Technical SME | Phase 5 (post-G4) | Rubric-compliant proposal chapters bound to approved storyboards |
| `11789` | `3.5.3.10` | **Commercial Risk Scanner** | Commercial Manager / Legal Counsel | Phase 5 / Gate 5 | Redline & variance register (liability, IP, TUPE, SLAs, margin) |
| `20016` | `3.5.3.11` | **Consistency Checker** | Quality Assurance Auditor | Phase 5 / Gate 5–6 | Bidirectional traceability audit & mismatch matrix |
| `20017` | `3.5.3.12` | **Approval Orchestrator** | Bid Governance Director | All Gates (1–6) | Stage-gate decision records, conditional clearances, DoA checks |
| `20018` | `3.5.3.12.1` | **Red Team Evaluator** | Red Team Lead / Independent Auditor | Phase 6 / Gate 6 | Rubric-based numerical score, deficit analysis, remediation punch-list |

---

## Repository Structure

| Path | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | Agent entry point: routing table, governance rules, statement classification, halt conditions, and lifecycle summary |
| [`references/gates.md`](references/gates.md) | Gate 1–6 pass criteria, decision options, approvers, and the 10-part Deal Shape Pack specification |
| [`references/skill-catalogue.md`](references/skill-catalogue.md) | Full specification of all 14 APQC-mapped pre-sales skills, owning roles, deliverables, and mandatory checks |
| [`references/output-contracts.md`](references/output-contracts.md) | Standard machine- and human-readable contracts for classified statements, halt notices, and gate decision records |
| [`assets/presales-pursuit-lifecycle.bpmn`](assets/presales-pursuit-lifecycle.bpmn) | Complete BPMN 2.0.2 XML process diagram (open in [bpmn.io](https://demo.bpmn.io/) or Camunda Modeler) |

---

## Licence & Ownership

**Copyright © 2026 Gary Wallage. All Rights Reserved.**

This repository and all of its contents are **proprietary** and **not open-source or freeware**. Publication on GitHub is for viewing and evaluation only. Any operational, commercial, organisational, or derivative use requires an express written licence from **Gary Wallage**. See [`LICENSE`](LICENSE) for full terms.
