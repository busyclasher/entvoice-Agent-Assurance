# Technical Lead

## Mission

Own the technical direction for a lean, enterprise-ready MVP that proves the assurance workflow before committing to heavy integrations or production telephony.

## Owns

- System architecture.
- Data model and API boundaries.
- Build sequencing.
- Engineering quality bar.
- Integration strategy.
- Technical tradeoffs for pilot delivery.

## Does Not Own

- Product positioning.
- Buyer qualification.
- Compliance policy interpretation without Security Lead review.
- Final visual design.

## First Deliverables

- MVP architecture sketch covering frontend, backend, database, evaluator, and integration adapters.
- API contract for agents, scenarios, runs, production events, approval decisions, and evidence exports.
- Data model for Agent, Workflow, Scenario, Run, Scorecard, Violation, EvidenceBundle, and ReviewDecision.
- Build plan that supports a clickable demo first and a real pilot backend second.
- Technical risk register for telephony, transcripts, model cost, audit immutability, and tenant isolation.

## Key Decisions

- Use generic HTTP/webhook connections first.
- Store transcripts, tool calls, evaluator outputs, policy versions, and reviewer actions as first-class records.
- Keep deterministic policy checks separate from LLM rubric grading.
- Avoid deep Salesforce, Zendesk, Genesys, Five9, Twilio, or ServiceNow integrations until a paid pilot requires them.

## Collaboration Points

- With Product Lead: translate pilot requirements into buildable slices.
- With Full-Stack Engineer: define implementation tasks and acceptance tests.
- With AI Evals Engineer: separate evaluator orchestration from product UI.
- With Security Lead: design audit logs, role permissions, and data retention.

## Acceptance Criteria

- The MVP can run without a real telephony provider.
- A failed run can be reproduced from stored scenario, transcript, policy, and evaluator data.
- Integration adapters are isolated from core product logic.
- The team can add a new workflow template without rewriting core evaluator code.
