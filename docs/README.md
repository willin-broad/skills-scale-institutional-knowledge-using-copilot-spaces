# OctoAcme Project Management Docs

This folder contains OctoAcme’s guidance for initiating, planning, executing, releasing, and improving cross-functional projects.

## Project management process summary

OctoAcme manages projects through a consistent lifecycle: initiation validates the problem and business need, planning turns the approved initiative into an actionable backlog and delivery plan, and execution, release, and closeout turn work into measurable outcomes. Initiation produces a Project One-pager, stakeholder and communication plans, milestones, initial risks, and resource estimates. Planning adds a kickoff, acceptance criteria, estimates, a Definition of Done, dependency tracking, a test approach, and a release plan. Work proceeds in small, testable increments while risks and cross-team dependencies are recorded and reviewed.

Delivery uses a GitHub-based workflow with project-board stages from Backlog and Ready through In Progress, Review, QA, and Done. Pull requests should be small, include linked issues and acceptance criteria, pass automated tests and linting, and receive approval. Daily standups address progress and blockers, while weekly delivery and PM–PdM syncs review plans and risks; demos occur at sprint or milestone boundaries. Retrospectives after releases, incidents, or significant milestones capture action items and track their impact over time.

Accountability is distributed across clear roles. The Project Manager maintains schedules, risks, dependencies, and stakeholder communications; the Product Manager owns outcomes, prioritizes the backlog, and measures success; developers implement and test features and surface technical risks; QA validates acceptance criteria; and stakeholders provide inputs and approvals. Regular status updates, risk registers, decision logs, and a single source of truth maintain transparency, with escalation from the delivery team to the PM, Product Lead, and Sponsor.

Quality is built into execution and release. Unit and integration tests support new logic, critical flows receive end-to-end smoke tests, and CI enforces automated tests, linting, and security scans. Feature work follows documented acceptance criteria and the team’s Definition of Done, with manual QA used when appropriate. Before release, teams confirm merged work, passing checks, release notes, rollback plans, deployment readiness, and smoke-test preparation. Deployments include staging verification and post-release checks; failures trigger incident response, rollback when needed, and blameless retrospectives with tracked follow-up actions.

## Documents

- [Project Management Overview](octoacme-project-management-overview.md) — principles, roles, artifacts, and lifecycle.
- [Project Initiation Guide](octoacme-project-initiation.md) — business need, stakeholders, success criteria, and approval to plan.
- [Project Planning](octoacme-project-planning.md) — backlog, estimates, Definition of Done, milestones, risks, and dependencies.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — team rhythm, project-board workflow, quality, metrics, and blocker escalation.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — risk lifecycle, stakeholder updates, and escalation paths.
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — release readiness, deployment checklist, rollback, and release notes.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — retrospectives and tracking improvement actions.
- [Roles and Personas](octoacme-roles-and-personas.md) — responsibilities, goals, and communication patterns for key roles.

Keep this index updated when process documents are added, renamed, or removed.
