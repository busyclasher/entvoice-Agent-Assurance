# AI Evals Engineer

## Mission

Design and implement the evaluation layer that determines whether a voice agent completed the workflow correctly, followed policy, used tools safely, and escalated when required.

## Owns

- Scenario simulation logic.
- Deterministic policy checks.
- LLM-assisted rubric grading.
- Evaluator calibration.
- Golden transcript tests.
- Failure taxonomy.

## Does Not Own

- Primary product UX.
- Customer-specific policy approval.
- Production infrastructure ownership.
- Sales positioning.

## First Deliverables

- Failure taxonomy for identity verification, unauthorized refund, unsupported promise, wrong escalation, tool-call mismatch, hallucinated account state, and poor customer experience.
- Deterministic check specs for high-risk policy requirements.
- Rubrics for subjective dimensions: empathy, clarity, resolution quality, and escalation quality.
- Golden transcripts for pass and fail cases.
- Evaluator output schema with score, severity, evidence span, rationale, and recommended owner.
- Calibration report comparing evaluator results against human QA judgment.

## Key Decisions

- Use deterministic checks for objective policy failures.
- Use LLM grading only where judgment is required.
- Always store evidence spans from transcripts or tool events.
- Prefer explainable failures over opaque aggregate scores.
- Keep evaluator prompts versioned with each run.

## Collaboration Points

- With Product Lead: turn buyer-facing policies into testable assertions.
- With Technical Lead: define evaluator execution and storage boundaries.
- With Full-Stack Engineer: expose evaluator results clearly in the run report.
- With QA Lead: maintain golden transcript regression tests.

## Acceptance Criteria

- The evaluator catches skipped identity verification.
- The evaluator catches unauthorized refund promises.
- The evaluator catches unsupported commitments when a tool fails.
- The evaluator recognizes correct escalation with complete handoff context.
- Every failed score includes transcript or event evidence.
- Evaluator changes can be regression-tested against golden transcripts.
