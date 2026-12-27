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

## UX/Design Lead

### Role Summary
The UX/Design Lead advocates for users and accessibility throughout discovery, delivery, and validation. They translate customer needs into understandable interaction patterns and usable designs.

### Responsibilities
- Lead user research, journey mapping, interaction design, and prototyping
- Define usability and accessibility requirements
- Review designs against customer needs, design standards, and acceptance criteria
- Facilitate design critiques and incorporate validated feedback

### Goals
- Improve usability, consistency, and accessibility
- Reduce rework caused by unclear or untested interactions
- Ensure delivery decisions reflect customer evidence

### Typical Communication
- Discovery and design reviews with Product Managers
- Design handoffs and feasibility discussions with Developers
- Usability and accessibility acceptance reviews with QA/Testing

### Collaboration and Accountability
- Partners with Product Managers to define the problem, user outcomes, and success criteria.
- Works with Developers on feasibility, interaction specifications, and implementation review.
- Defines usability and accessibility expectations for QA/Testing and documents the user-facing acceptance evidence.
- Keeps Product Managers accountable for product priorities and Project Managers accountable for incorporating design work and review cycles into delivery plans.

---

## Release/Delivery Manager

### Role Summary
The Release/Delivery Manager owns release readiness and coordinated delivery, with particular attention to deployment sequencing, rollback, and stakeholder handoff.

### Responsibilities
- Coordinate release plans, deployment windows, and required approvals
- Maintain rollback and mitigation plans
- Track release dependencies and readiness evidence
- Coordinate production cutover and stakeholder announcements

### Goals
- Release safely and predictably with minimal disruption
- Make release status and blockers visible
- Provide a clear operational handoff

### Typical Communication
- Release readiness reviews with Project Managers, Developers, and QA/Testing
- Deployment and cutover updates for Operations/Support and Stakeholders
- Incident and rollback communications during release events

### Collaboration and Accountability
- Works with Project Managers to align the release plan, risk register, and schedule.
- Coordinates with Developers on build and deployment readiness and with QA/Testing on validation results.
- Partners with Operations/Support on monitoring, runbooks, incident response, and customer-facing handoff.
- Owns release coordination and go/no-go evidence; individual teams remain accountable for their implemented controls and validation.

---

## Security/Compliance Lead

### Role Summary
The Security/Compliance Lead identifies security and regulatory requirements and ensures that delivery decisions and controls are appropriately assessed.

### Responsibilities
- Define applicable security and compliance requirements
- Support threat modeling, risk reviews, and control assessments
- Review exceptions, remediation plans, and evidence
- Advise on security testing and release gates

### Goals
- Reduce security and compliance risk
- Make control expectations and exceptions explicit
- Ensure evidence is complete before delivery milestones

### Typical Communication
- Security design reviews with Architects and Developers
- Compliance and risk reviews with Project Managers
- Security test planning with QA/Testing

### Collaboration and Accountability
- Partners with Technical Leads/Architects and Developers on secure design and implementation.
- Works with QA/Testing to define security test coverage and validate findings.
- Provides Project Managers with release-gate requirements and unresolved risk or exception status.
- Owns security and compliance guidance and acceptance of related exceptions; Developers and Product Managers remain accountable for implementing and accepting residual product risk.

---

## Support/Operations Lead

### Role Summary
The Support/Operations Lead represents operational readiness and the ongoing customer support experience from planning through incident recovery.

### Responsibilities
- Define monitoring, alerting, runbook, and support requirements
- Prepare support processes and customer communications for releases
- Coordinate incident response and operational follow-up
- Consolidate production feedback, known issues, and support trends

### Goals
- Improve service readiness and incident recovery
- Reduce avoidable operational and support impact
- Ensure customer feedback reaches delivery teams

### Typical Communication
- Operational readiness and rollout reviews with Project Managers
- Observability and runbook reviews with Developers
- Production scenario reviews with QA/Testing
- Release status, known-issue, and incident updates for Stakeholders

### Collaboration and Accountability
- Partners with Developers on observability, diagnostics, and remediation runbooks.
- Works with QA/Testing on production scenarios and supportable failure modes.
- Coordinates rollout sequencing with Project Managers and Release/Delivery Managers.
- Shares customer impact and recurring themes with Product Managers and Stakeholders.
- Owns operational handoff, incident coordination, and support readiness; delivery teams own fixes and technical remediation.

---

## Data/Analytics Lead

### Role Summary
The Data/Analytics Lead makes project outcomes measurable through instrumentation, analysis plans, dashboards, and experiment evaluation.

### Responsibilities
- Define instrumentation and event requirements
- Create measurement plans, dashboards, and reporting baselines
- Analyze experiments and product outcomes
- Verify that delivered data supports agreed success metrics

### Goals
- Produce trusted, decision-ready measurement
- Identify and close data-quality gaps
- Connect delivery activity to customer and business outcomes

### Typical Communication
- Success-metric and experiment planning with Product Managers
- Instrumentation and data-model discussions with Developers
- Tracking and reporting validation with QA/Testing

### Collaboration and Accountability
- Partners with Product Managers to translate success metrics into measurable hypotheses and definitions.
- Works with Developers to implement event schemas, data pipelines, and instrumentation.
- Defines tracking validation with QA/Testing and reviews data-quality findings.
- Provides stakeholders with evidence and limitations from analysis; Product Managers remain accountable for outcome decisions.

---

## Technical Lead/Architect

### Role Summary
The Technical Lead/Architect owns technical direction and ensures that architecture, implementation patterns, and dependencies support the project goals.

### Responsibilities
- Lead technical design and architecture decisions
- Establish implementation patterns and quality conventions
- Identify technical dependencies, constraints, and risks
- Coordinate resolution of cross-team technical decisions

### Goals
- Deliver a maintainable, scalable, and reliable technical solution
- Make tradeoffs and constraints visible early
- Reduce avoidable integration and technical debt

### Typical Communication
- Architecture and design reviews with Developers
- Tradeoff and sequencing discussions with Product and Project Managers
- Testability and technical-risk reviews with QA/Testing

### Collaboration and Accountability
- Partners with Developers on design, implementation, code review, and technical risk.
- Works with Product Managers on feasibility and scope tradeoffs and with Project Managers on dependencies, sequencing, and estimates.
- Coordinates with QA/Testing on testability, integration coverage, and technical acceptance criteria.
- Owns architecture decisions and technical guidance; teams remain accountable for implementation quality, and delivery leadership remains accountable for approved scope and schedule tradeoffs.

---

## Working with personas
Teams may combine personas when necessary, especially for smaller projects, but must document who is accountable for each responsibility and handoff. Local role names should map to these personas where practical so planning, risk, release, and retrospective practices remain consistent.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

