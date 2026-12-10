# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers

### Role Summary
Release Managers own release readiness and coordinate safe, predictable delivery to production.

### Responsibilities
- Confirm release criteria and go/no-go readiness
- Coordinate deployment windows and rollback plans
- Track release notes, migrations, and stakeholder communications
- Partner with on-call teams during deployment and incident response

### Goals
- Reduce deployment risk and delivery disruption
- Improve release predictability and observability
- Ensure stakeholders and support teams are prepared

### Typical Communication
- Release planning and go/no-go reviews
- Deployment checklists and status updates
- Post-release verification and incident follow-up

### Interaction with Existing Roles
- **Product Managers:** Align release scope and communicate customer-facing changes.
- **Project Managers:** Coordinate schedules, dependencies, risks, and stakeholder updates.
- **Developers:** Verify code readiness, deployment steps, and rollback actions.
- **QA/Testing:** Confirm smoke tests and acceptance sign-off are complete.

---

## Business Analysts

### Role Summary
Business Analysts translate stakeholder needs into clear, traceable requirements and outcomes.

### Responsibilities
- Elicit and document requirements and edge cases
- Trace requirements to business goals and acceptance criteria
- Facilitate clarification among stakeholders and delivery teams
- Identify process impacts and change requirements

### Goals
- Improve requirement completeness and shared understanding
- Connect delivered work to measurable business outcomes
- Reduce rework caused by ambiguous or missing requirements

### Typical Communication
- Requirements workshops and backlog refinement
- Process maps and requirement documentation
- Stakeholder reviews and acceptance preparation

### Interaction with Existing Roles
- **Product Managers:** Partner on problem definition, prioritization, and success measures.
- **Project Managers:** Surface scope, dependency, and stakeholder impacts.
- **Developers:** Clarify requirements, edge cases, and data or integration needs.
- **Stakeholders:** Gather needs and validate proposed solutions.

---

## UX/Design Leads

### Role Summary
UX/Design Leads define coherent, accessible, and usable user experiences across a project.

### Responsibilities
- Lead user research and interaction design
- Define design standards, patterns, and accessibility requirements
- Review implementations against approved designs and acceptance criteria
- Incorporate usability findings into backlog priorities

### Goals
- Improve usability and consistency
- Reduce design rework and accessibility defects
- Ensure customer needs are represented in technical decisions

### Typical Communication
- Design reviews and usability testing
- Prototypes and interaction specifications
- Accessibility and acceptance reviews

### Interaction with Existing Roles
- **Product Managers:** Collaborate on discovery, prioritization, and solution validation.
- **Project Managers:** Communicate design dependencies and review timing.
- **Developers:** Provide designs and participate in implementation feasibility reviews.
- **QA/Testing:** Define usability and accessibility acceptance checks.

---

## Data/Analytics Owners

### Role Summary
Data/Analytics Owners ensure projects define, collect, and use reliable evidence to measure outcomes.

### Responsibilities
- Define success metrics and reporting requirements
- Validate instrumentation and analytics coverage
- Analyze adoption, performance, and user outcomes
- Recommend measurement-based improvements

### Goals
- Establish trusted, actionable metrics
- Make data-informed decisions visible
- Detect gaps in telemetry and reporting early

### Typical Communication
- Metrics planning and data reviews
- Dashboards and experiment reports
- Outcome retrospectives

### Interaction with Existing Roles
- **Product Managers:** Define success measures and interpret results.
- **Project Managers:** Track reporting dependencies and milestones.
- **Developers:** Coordinate event schemas, instrumentation, and data quality.
- **Stakeholders:** Deliver concise outcome reporting and recommendations.

---

## Security Champions

### Role Summary
Security Champions promote secure design and coordinate security responsibilities throughout delivery.

### Responsibilities
- Identify security requirements and risks during planning
- Support threat modeling and secure implementation reviews
- Review security findings and validate remediation priorities
- Escalate security incidents through the appropriate runbooks

### Goals
- Reduce security defects and attack surface
- Build secure practices into everyday delivery
- Improve response consistency for security issues

### Typical Communication
- Threat modeling and design reviews
- Security scan triage
- Incident coordination and post-incident reviews

### Interaction with Existing Roles
- **Developers:** Support secure design, implementation, and remediation.
- **Product Managers:** Translate regulatory and security needs into prioritization decisions.
- **Project Managers:** Track security work, findings, and escalation paths.
- **QA/Testing:** Coordinate security tests and validation of fixes.

---

## Technical Leads/Architects

### Role Summary
Technical Leads/Architects provide technical direction and guide cross-team solution decisions.

### Responsibilities
- Define and communicate technical architecture and standards
- Facilitate design reviews and major technical trade-offs
- Identify integration, scalability, and maintainability risks
- Resolve cross-team technical dependencies

### Goals
- Maintain a coherent, maintainable technical approach
- Improve feasibility and design quality
- Reduce avoidable cross-team integration risk

### Typical Communication
- Architecture and design reviews
- Technical decision records
- Cross-team dependency and risk reviews

### Interaction with Existing Roles
- **Developers:** Mentor implementation, review designs, and unblock technical decisions.
- **Product Managers:** Explain feasibility, trade-offs, and delivery implications.
- **Project Managers:** Identify cross-team dependencies, critical decisions, and schedule risk.
- **QA/Testing:** Influence testability and reliability approaches.

---

## Support/Customer Operations Leads

### Role Summary
Support/Customer Operations Leads represent operational and customer experience needs across planning, release, and continuous improvement.

### Responsibilities
- Capture customer pain points and production feedback
- Prepare support documentation and escalation guidance
- Validate operational readiness before and after releases
- Coordinate known issues, workarounds, and feedback backlogs

### Goals
- Improve customer support readiness and resolution speed
- Reduce repeat issues and release-related disruption
- Create a reliable feedback loop from production to planning

### Typical Communication
- Release readiness reviews and support enablement
- Customer feedback and incident summaries
- Retrospectives and improvement backlog reviews

### Interaction with Existing Roles
- **Product Managers:** Communicate customer needs and validate prioritization impact.
- **Project Managers:** Highlight operational dependencies and communication needs.
- **Developers:** Provide reproduction details and coordinate fixes or known issues.
- **QA/Testing:** Validate support scenarios, documentation, and operational acceptance.
- **Release Managers:** Coordinate readiness, release notes, and customer communications.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
