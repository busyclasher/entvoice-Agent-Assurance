# Full-Stack Engineer

## Mission

Build the usable MVP surfaces and backend workflows that let enterprise teams register agents, run scenario suites, review violations, and export evidence bundles.

## Owns

- Frontend application implementation.
- Backend APIs and persistence.
- Scenario and run management flows.
- Evidence export workflow.
- Integration of evaluator outputs into the product UI.
- Local development and deployment scripts.

## Does Not Own

- Evaluator rubric design.
- Final security signoff.
- Buyer discovery.
- Legal or compliance interpretation.

## First Deliverables

- Clickable MVP dashboard with readiness score, launch gates, and risk metrics.
- Agent registry with owners, environments, workflows, and deployment status.
- Scenario library with reusable templates and policy assertions.
- Run report view with transcript timeline, scorecard, violations, and tool-call events.
- Review queue for production transcript/event ingestion.
- Evidence bundle export in JSON.
- Basic seeded demo data for sales calls and pilot walkthroughs.

## Key Decisions

- Build dense enterprise workflow screens, not a landing page.
- Make failed runs easy to inspect and explain.
- Treat exportable evidence as a core workflow, not a reporting afterthought.
- Prefer boring, reliable UI patterns: tables, tabs, review queues, filters, status pills, and audit timelines.

## Collaboration Points

- With Technical Lead: follow the agreed API and data model.
- With Product Designer: keep interaction states clear and review workflows fast.
- With AI Evals Engineer: display evaluator output without hiding policy evidence.
- With QA Lead: add regression coverage for core flows.

## Acceptance Criteria

- A user can register an agent and run a scenario suite.
- A skipped identity verification creates a critical violation.
- An unauthorized refund promise creates a critical violation.
- A correct escalation can pass the relevant scenario.
- A reviewer can inspect transcript evidence and export an evidence bundle.
- The UI remains usable on laptop and tablet-sized screens.
