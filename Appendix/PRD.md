# RA-Assist PRD

## Product
RA-Assist: AI-Powered Risk Adjustment Chart Review & Audit Triage Copilot

## Problem
Reviewers spend time locating evidence, interpreting variable documentation, ranking candidate coding opportunities, and deciding what needs escalation.

## Goal
Reduce review friction while preserving human accountability.

## Users
- Medical coder
- Auditor
- Audit lead
- Operations / quality manager

## Functional Requirements
1. Accept synthetic/de-identified chart input.
2. Identify candidate items.
3. Retrieve and display source evidence.
4. Produce confidence and risk signals.
5. Recommend next action.
6. Route low-confidence/high-risk cases to manual review.
7. Allow accept/reject/edit/escalate.
8. Capture override reason.
9. Maintain audit trail.

## Non-Functional Requirements
- No production PHI in prototype.
- Explainable evidence lineage.
- Configurable thresholds.
- Deterministic fallback.
- Versioned prompts/models/configuration.
- Audit logging.

## AI-Specific Requirements
- Evidence-grounded generation.
- Retrieval quality evaluation.
- Confidence/routing evaluation.
- Prompt/model change monitoring.
- Human approval for final decision.

## Out of Scope
Autonomous coding submission, live EHR/claims integrations, production certification, and broad multi-workflow automation.

## Acceptance Criteria
- A reviewer can open a candidate and see its source evidence.
- The UI distinguishes high/medium/low confidence.
- Low confidence can be escalated.
- Reviewer actions are logged.
- The system does not present unsupported claims as verified facts.
- The prototype operates entirely on synthetic demonstration data.
