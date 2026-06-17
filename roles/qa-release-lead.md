# QA And Release Lead

## Mission

Own product quality, regression coverage, and release readiness for an MVP that customers will use to make launch decisions about their own voice agents.

## Owns

- Test strategy.
- Regression suite.
- Release checklist.
- Acceptance testing.
- Demo data quality.
- Bug triage process.

## Does Not Own

- Product scope decisions.
- Evaluator rubric ownership.
- Security policy interpretation.
- Customer sales process.

## First Deliverables

- Acceptance test checklist for agent registration, scenario suite execution, run report review, production event ingest, and evidence export.
- Golden transcript regression suite with known pass and fail cases.
- Release checklist for demo and pilot environments.
- Bug severity definitions for critical policy failures, broken evidence, incorrect scores, and UI blockers.
- Manual QA script for founder-led sales demos.

## Key Decisions

- Prioritize tests around trust-breaking failures.
- Treat incorrect pass results as more severe than incorrect fail results.
- Make evidence export and audit trail behavior release blockers.
- Keep demo data realistic and consistent across walkthroughs.

## Collaboration Points

- With Full-Stack Engineer: automate high-risk product flows.
- With AI Evals Engineer: maintain golden transcript expectations.
- With Security Lead: validate role permissions and audit logs.
- With Product Lead: confirm acceptance criteria match pilot promises.

## Acceptance Criteria

- Product tests cover the seven MVP acceptance scenarios.
- Failed identity verification and unauthorized refund cases cannot regress silently.
- Evidence export includes transcript, scorecard, policy version, and reviewer state.
- A release cannot ship with broken launch gates.
- Demo flows can be completed reliably in front of a buyer.
