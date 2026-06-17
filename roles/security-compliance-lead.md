# Security And Compliance Lead

## Mission

Ensure AssureVoice can pass early enterprise trust reviews by protecting sensitive conversation data, maintaining audit evidence, and defining practical compliance boundaries for pilots.

## Owns

- Security requirements.
- Role and permission model.
- Data retention defaults.
- Audit log requirements.
- Customer data handling policy.
- Security questionnaire readiness.

## Does Not Own

- Final legal advice.
- Product roadmap prioritization.
- Sales qualification.
- Evaluator scoring logic.

## First Deliverables

- Pilot security brief for prospects.
- Data classification policy for transcripts, audio references, tool events, reviewer notes, and evidence bundles.
- Role model for admin, engineer, QA reviewer, compliance reviewer, and read-only executive.
- Audit log requirements for configuration changes, runs, policy versions, approvals, exports, and production ingest.
- Retention and deletion defaults for MVP pilots.
- Security risk register for tenant isolation, PII, secrets, prompt leakage, model providers, and export controls.

## Key Decisions

- Treat transcripts and evidence bundles as sensitive by default.
- Log policy version and reviewer decisions for every state-changing review workflow.
- Do not claim full SOC 2, HIPAA, or regulated certification in MVP unless actually obtained.
- Design for future enterprise SSO and private deployment without blocking the first pilot.

## Collaboration Points

- With Technical Lead: define permission checks, audit trails, and retention controls.
- With Product Lead: align compliance language with product claims.
- With QA Lead: validate role-based access and audit behavior.
- With GTM Lead: support security review during pilots.

## Acceptance Criteria

- Every evidence export is attributable to a user and timestamp.
- Every policy change is versioned.
- Sensitive transcript data has clear retention and deletion behavior.
- Pilot customers receive honest security documentation.
- The product avoids unsupported compliance claims.
