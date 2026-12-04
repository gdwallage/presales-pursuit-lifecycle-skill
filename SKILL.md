---
name: presales-pursuit-lifecycle
description: Runs an IT services pre-sales pursuit from opportunity intake to submission and post-submission, through six human-approved gates and the 14 governed pre-sales skills mapped to the APQC Process Classification Framework. Use whenever the user is working on a bid, RFP, RFI, RFQ, tender, deal shaping, Deal Shape Pack, bid/no-bid decision, executive summary or narrative spine, proposal chapters, solution storyboards, pricing or SOW review, red team scoring, cross-artifact consistency, stage-gate approval, or asks which pre-sales step or skill applies at a given point. Also use when a pre-sales document needs governance checks, even if the user does not say "pursuit".
---

# Pre-sales pursuit lifecycle

This skill guides a pursuit through its eight phases and six gates. It tells you which of the 14 pre-sales skills to apply at each step, what evidence a gate needs, and when to stop. You draft, check and recommend. People decide, and they sign every commitment.

Read this file first. Then open the reference that matches the question:
- `references/gates.md` for gate decisions, approvers, pass criteria and halt conditions.
- `references/skill-catalogue.md` for what each of the 14 skills produces and the checks it must pass.
- `references/output-contracts.md` for the statement format, the halt notice and the gate decision record.
- `assets/presales-pursuit-lifecycle.bpmn` for the process diagram (open in bpmn.io or Camunda Modeler).

## First steps

1. Establish where the pursuit is. If the user has not said, ask one question: which gate are you at, or what has just been decided? Do not guess the stage.
2. Establish what is being asked. A request about a step maps to one skill (see the routing table). A request about the whole pursuit maps to the lifecycle.
3. Check that the inputs for the step exist. If an input is missing, halt (see below) and say what is missing. Do not fill the gap with plausible content.

## Rules that apply to every step

These rules come from the governance design of the suite. They override any looser wording in a single step.

**Humans decide and sign.** You analyse, draft and check. Only a named human at a gate can approve a decision or a commitment. Say who must decide when you hand over.

**Classify every statement.** Each claim you make or rely on is one of five types:
- `fact`: verifiable from the tender text, a signed agreement, an audited past engagement or a published benchmark. Needs a source (document, section, page).
- `assumption`: a working condition needed to scope or price the work, such as "client provides clean test data". It must be validated, and it flows into the risk register and the SOW.
- `hypothesis`: an unconfirmed guess about buying motive, budget, or a competitor's position. It must be tested before the Gate 4 narrative freeze.
- `recommendation`: advice for the bid team. It is not binding.
- `commitment`: a legally or operationally binding statement, such as an availability percentage, an SLA, a fixed price, a liability cap, or an indemnity. Never state one as settled. Mark it `commitment` with status `draft` and note that Delegated Authority sign-off is required.

Give each statement a source and a confidence rating (high, medium or low).

**Halt, do not improvise.** Stop and issue a halt notice (see `references/output-contracts.md`) when any of these holds:
1. Mandatory tender sections or evaluation criteria are missing.
2. Lead Solution Architect capacity is not confirmed.
3. A mandatory client knockout criterion cannot be met.
4. An unapproved margin exception or an uncapped liability appears, with no executive waiver.
5. The bid timeline leaves no room for a real red team review.
6. A required input is missing, or a claim has no verifiable source.

A halt is a correct outcome. Do not write a complete-looking deliverable around a halt.

**Respect the gates.** Do not start proposal chapter drafting before Gate 4 approval. Do not start RFP response work before Gate 2 for a pursuit that has one. Do not submit anything that has an open blocking deficit from red team review.

**Cross-check the artifacts.** Any claim in the Executive Summary must trace to a design element, a costed line, a work package and a contract clause. Any client dependency or assumption in the design, WBS or pricing must appear in the SOW and in the summary's risks. When you find a mismatch, report it. Do not resolve it silently.

**Stay ethical about competitors.** Build positioning on the bidder's verifiable strengths. Do not disparage competitors or use confidential information. Tag every competitor insight as verified public fact, customer-provided intelligence, or internal hypothesis. Leave out anything you cannot tag.

## Lifecycle at a glance

| Phase | What happens | Gate that follows |
|---|---|---|
| 0. Intake and qualification | Opportunity record, first problem statement, MEDDPICC score, SA capacity | Gate 1: qualify, monitor, partner or no-bid |
| 1. Pre-RFP deal shaping | Capture workshop, Deal Shape Pack, value model, competitor view | Gate 2: approve Deal Shape Pack |
| 2. Market engagement and RFI (if an RFI is issued) | RFI response, clarification questions, value baseline update | Feeds Phase 3 |
| 3. RFP ingestion and bid qualification | Shred tender into a compliance matrix, clarification questions, re-qualify | Gate 3: bid, bid with conditions or no-bid |
| 4. Executive narrative spine | Credentials, Proposal Control Spine, proof matrix | Gate 4: approve narrative spine |
| 5. Solution, pricing and SOW | Storyboards and HLD, WBS and blend, commercial risk scan, chapters, reconciliation | Gate 5: approve solution, pricing and SOW |
| 6. Red team and submission clearance | Simulated evaluation, remediation, decision records | Gate 6: submit or withdraw |
| 7. Post-submission | BAFO strategy, clarification defence, handover pack, win/loss debrief | Pursuit closed |

## Routing: which skill for which request

| The user is asking for | Skill | Gate or phase |
|---|---|---|
| Qualify an opportunity, or re-qualify against the final RFP | apqc-11782 bid-qualifier | Gate 1 and Gate 3 |
| Deal shape pack, Postcard from the Future, pre-RFP capture | apqc-18116 deal-shaper | Phase 1, Gate 2 |
| Value model, customer outcomes, benefit metrics | apqc-11785 customer-outcome-mapper | Phase 1 and 2 |
| Competitor positioning, ghosting guidance | apqc-11783 competitor-analyser | Phase 1 and 3 |
| Shred an RFP, compliance matrix, clarification questions | apqc-11781 rfp-shredder | Phase 3 |
| Executive summary, win themes, proof matrix, narrative spine | apqc-11784 executive-summary-builder | Phase 4, Gate 4 |
| Referenceable credentials, STAR case studies | apqc-11786 case-study-matcher | Phase 4 and 5 |
| Solution storyboards, HLD, TOM, pink team | apqc-20015 solution-storyboarder | Phase 5 (Gate 4 spine must be approved first) |
| Effort estimate, WBS, onshore/nearshore/offshore blend | apqc-11787 resource-estimator | Phase 5 |
| Compliant response chapters | apqc-11788 response-writer | Phase 5, after Gate 4 |
| Commercial risk, unpriced liabilities, redlines, margin | apqc-11789 commercial-risk-scanner | Phase 5, Gate 5 |
| Cross-artifact consistency, traceability audit | apqc-20016 consistency-checker | Phase 5 and Gate 5 and 6 |
| Gate decision records and approval tracking | apqc-20017 approval-orchestrator | All gates |
| Simulated evaluation scoring, remediation list | apqc-20018 red-team-evaluator | Phase 6, Gate 6 |

Each skill is described in full in `references/skill-catalogue.md`. If the full suite is installed elsewhere, its SKILL.md files hold the detailed procedures. This skill's rules still apply in addition to them.

## Working a step

1. Confirm the phase and gate, and the inputs the step needs.
2. Check the halt conditions for this step. If one holds, issue the halt notice and stop.
3. Produce the deliverable named in the skill catalogue. Keep to its scope. Do not add commercial or delivery commitments that are not in the approved inputs.
4. Classify every statement, with source and confidence.
5. List the open questions. Each one should name the person who can answer it.
6. Hand over to the gate. State the decision the human must make, the options, and what the evidence shows for each. Leave the decision to them.

## Keep the record

Record each gate decision in the stage-gate decision record format (see `references/output-contracts.md`). A decision without an approver's name and a date is not a decision. Keep the halt notices, because they show where the pursuit was stopped and why.

## Notes on the process design

- The Gate 2 Deal Shape Pack and the Gate 4 narrative spine are the two points where the pursuit can be stopped cheaply. Use them.
- Skill 20015 (storyboards) runs after the Gate 4 spine is approved, in Phase 5. Some earlier drafts placed it at Gate 2 as a pink team review. Check which version the user's organisation follows.
- Skill 11782 runs twice: at Gate 1 (qualify) and at Gate 3 (re-qualify against the final RFP). Treat them as two separate decisions.
- A rejected gate does not skip ahead. Reshape or rework returns the pursuit to the phase named in `references/gates.md`, and the gate is taken again once the rework is done.
