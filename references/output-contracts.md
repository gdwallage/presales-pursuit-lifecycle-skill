# Output contracts

Use these formats so that every step produces comparable, auditable output.

## Epistemic statement

Every claim in a deliverable is a statement object:

```json
{
  "statement_id": "S-014",
  "statement": "Client requires availability of 99.9% for the service desk",
  "statement_type": "fact",
  "source": "RFP section 4.2, page 17",
  "confidence": "high",
  "validated_by": null,
  "validation_status": "draft"
}
```

Allowed values:
- `statement_type`: fact, assumption, hypothesis, recommendation, commitment
- `confidence`: high, medium, low
- `validation_status`: draft, verified, rejected

A `commitment` must have `validation_status` set to `draft` until Delegated Authority sign-off is recorded.

## Deliverable envelope

Wrap each step's output:

```json
{
  "framework": "APQC PCF IT Services (Draft) and Cross-Industry v8.0",
  "pcf_id": "18116",
  "pcf_hierarchy": "3.5.1.5",
  "phase": "Phase 1 - Pre-RFP deal shaping",
  "gate": "Gate 2 - Deal Shape approval",
  "execution_status": "SUCCESS",
  "halt_reason": null,
  "epistemic_statements": [],
  "open_questions": [
    {"question": "Who is the economic buyer?", "owner": "Account Director"}
  ],
  "deliverables": {}
}
```

`execution_status` is one of SUCCESS, ACTION_REQUIRED or HALT_EXCEPTION_TRIGGERED.

## Halt notice

Use this when a halt condition holds. Do not produce the deliverable.

```
HALT_EXCEPTION_TRIGGERED
Step: apqc-20015 solution storyboarder (Phase 5)
Trigger: (2) Lead Solution Architect capacity is not confirmed
Evidence: no named SA in the opportunity record for the delivery period
Needed to proceed: named SA, confirmed availability, approver
Decision owner: Enterprise Architecture lead
```

## Stage-gate decision record

Use this for every gate decision.

```
Gate: 2 - Deal Shape approval
Pursuit: [name and reference]
Date: [date]
Decision: approve | reshape | stop
Conditions: [list, or none]
Evidence reviewed: [documents and versions]
Blocking deficits open: [list, or none]
Approver: [name, role]
Delegated authority reference: [reference]
Notes: [short]
```

## Traceability line

When one artifact depends on another, cite it in this form, so reconciliation can follow the chain:

`Exec Summary claim S-014 -> HLD component H-07 -> BOM line B-22 -> WBS package W-03 -> SOW clause 6.2`
