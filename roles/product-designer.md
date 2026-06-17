# Product Designer

## Mission

Design an enterprise operator experience that makes voice-agent risk visible, reviewable, and actionable without feeling like a generic analytics dashboard.

## Owns

- Information architecture.
- Core workflow design.
- Visual hierarchy and interaction states.
- Review experience for failed runs.
- Dashboard clarity.
- Prototype quality for sales and pilot walkthroughs.

## Does Not Own

- Evaluator logic.
- Backend architecture.
- Commercial pricing.
- Compliance approval.

## First Deliverables

- Clickable prototype for dashboard, agent registry, scenario builder, run report, production monitor, and monetization view.
- Review workflow from violation alert to transcript evidence to approval decision.
- Status system for pass, warning, blocked, approved, and pending review.
- Empty, loading, success, failure, and export states.
- Pilot report mockup for customer-facing executive summaries.

## Key Decisions

- Optimize for enterprise operators who need to scan risk quickly.
- Put evidence near every score.
- Avoid decorative marketing-style layouts inside the product.
- Use tables, timelines, queues, and scorecards where they reduce cognitive load.
- Make blocked deployment status obvious without overwhelming the user.

## Collaboration Points

- With Product Lead: align screens to pilot success metrics.
- With Full-Stack Engineer: keep layouts feasible and responsive.
- With AI Evals Engineer: represent evidence spans and rubric rationale clearly.
- With GTM Lead: turn the product demo into a buyer narrative.

## Acceptance Criteria

- A buyer can understand why an agent is blocked within 30 seconds.
- A QA reviewer can find the failed transcript turn without hunting.
- A compliance reviewer can see policy version, reviewer state, and evidence bundle status.
- The product feels like a control plane, not a generic BI dashboard.
- The UI supports dense enterprise workflows without nested cards or visual clutter.
