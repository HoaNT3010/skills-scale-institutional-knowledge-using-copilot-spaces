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

## UX/Product Designer

### Role Summary
UX/Product Designers turn customer and stakeholder needs into clear, usable experiences. They collaborate across discovery and delivery to ensure that proposed solutions are understandable, feasible, and testable.

### Responsibilities
- Research users and translate findings into workflows, prototypes, and design requirements
- Define interaction patterns and accessibility expectations
- Participate in prioritization, backlog refinement, and acceptance-criteria reviews
- Review implementations for visual and behavioral consistency
- Identify usability risks and recommend validation approaches

### Goals
- Improve user value and ease of use
- Ensure a consistent, accessible experience
- Validate design decisions with evidence

### Typical Communication
- Discovery sessions and design reviews with Product Managers
- Feasibility and implementation reviews with Developers
- Usability and acceptance reviews with QA
- Feedback sessions with stakeholders and users

### Collaboration with Existing Roles
- With Product Managers, turns problem statements and research into prioritized solution options.
- With Project Managers, identifies design dependencies and validation milestones.
- With Developers, supplies requirements and resolves implementation trade-offs.
- With QA, agrees on usability and accessibility acceptance criteria.

---

## QA/Quality Lead

### Role Summary
QA/Quality Leads define and maintain the quality strategy used throughout delivery. They promote testability, validate acceptance criteria, and provide an independent perspective on release readiness.

### Responsibilities
- Define test scope, quality gates, and test planning
- Review acceptance criteria for completeness and measurability
- Coordinate unit, integration, end-to-end, accessibility, and exploratory testing
- Track defects and verify resolution
- Advise delivery teams on quality risks and release readiness

### Goals
- Prevent defects and reduce late-stage quality surprises
- Maintain consistent, evidence-based quality standards
- Improve testability and defect feedback loops

### Typical Communication
- Backlog and acceptance-criteria refinement
- Defect triage and test-status reviews
- Quality-risk updates in delivery and release meetings
- Go/no-go readiness assessments

### Collaboration with Existing Roles
- With Developers, reviews test coverage and coordinates defect investigation and verification.
- With Product Managers, confirms that acceptance criteria reflect customer and business outcomes.
- With Project Managers, identifies quality risks, dependencies, and schedule impacts.
- With UX/Product Designers, validates usability and accessibility requirements.
- With Release/Delivery Managers and Security/Compliance Leads, validates release and security quality gates.

---

## Release/Delivery Manager

### Role Summary
Release/Delivery Managers own the coordination of safe, observable releases. They ensure that deployments, rollback options, operational handoffs, and stakeholder communications are ready.

### Responsibilities
- Plan release windows and coordinate deployment activities
- Confirm that acceptance criteria, CI, security, and smoke-test gates are satisfied
- Maintain rollback and mitigation plans
- Coordinate release announcements and post-deploy verification
- Track release issues and escalate delivery risks

### Goals
- Deliver changes reliably and with low operational risk
- Improve repeatability and traceability of releases
- Reduce recovery time for failed or harmful releases

### Typical Communication
- Pre-release readiness reviews
- Deployment coordination with engineering and operations
- Stakeholder and support announcements
- Post-deployment verification and incident follow-up

### Collaboration with Existing Roles
- With Project Managers, aligns release timing, dependencies, and escalation actions.
- With Product Managers, confirms scope, stakeholder impact, and communication priorities.
- With Developers, confirms implementation readiness and rollback procedures.
- With QA, validates release gates and smoke-test results.
- With Support/Operations Leads and Security/Compliance Leads, coordinates operational handoffs, incidents, approvals, and communications.

---

## Security/Compliance Lead

### Role Summary
Security/Compliance Leads identify and manage security, privacy, and regulatory risks across the project lifecycle. They help teams build appropriate controls into design and delivery rather than adding them only at release.

### Responsibilities
- Define applicable security and compliance requirements
- Review designs and implementation plans for risk
- Coordinate threat modeling, security testing, and remediation
- Advise on risk acceptance and required approvals
- Support incident response and audit evidence

### Goals
- Reduce security and compliance exposure
- Make control and approval requirements explicit
- Resolve risks early and consistently

### Typical Communication
- Security and privacy reviews during planning
- Risk and remediation updates during delivery
- Release approvals and exception reviews
- Security incident coordination

### Collaboration with Existing Roles
- With Developers, reviews secure design and remediation.
- With QA/Quality Leads, identifies security test coverage and coordinates findings.
- With Product Managers, explains customer impact and prioritizes risk work.
- With Project Managers, adds controls and approval dependencies to plans and risk registers.
- With Release/Delivery Managers, confirms release readiness and incident response requirements.

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define how project outcomes are measured and ensure that telemetry and reporting support evidence-based decisions.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate data quality and analytical assumptions
- Establish baselines and reporting methods
- Analyze outcomes and support retrospectives
- Explain measurement limitations and recommended follow-up

### Goals
- Make success measurable and observable
- Improve confidence in product and delivery decisions
- Create consistent feedback loops from release to iteration

### Typical Communication
- Success-metric definition during initiation and planning
- Instrumentation reviews with engineering
- Outcome and trend reviews with Product Managers
- Data summaries for stakeholders and retrospectives

### Collaboration with Existing Roles
- With Product Managers, defines outcome metrics and interprets user and business impact.
- With Developers, specifies telemetry events and validates implementation.
- With Project Managers, provides delivery and risk reporting inputs.
- With QA/Quality Leads, validates measurement quality and test scenarios.
- With stakeholders, communicates findings, limitations, and recommended decisions.

---

## Support/Operations Lead

### Role Summary
Support/Operations Leads represent operational and customer-support readiness throughout delivery. They ensure that teams can monitor, support, troubleshoot, and communicate about the solution after release.

### Responsibilities
- Define support, monitoring, training, and documentation needs
- Review known issues and expected customer impact
- Maintain runbooks and escalation paths
- Coordinate incident triage and customer communications
- Feed operational findings and recurring issues into backlog and retrospectives

### Goals
- Improve operational readiness and customer supportability
- Reduce incident resolution time
- Capture production learning for future work

### Typical Communication
- Operational-readiness reviews before release
- Support and monitoring handoffs
- Incident triage and status updates
- Recurring-issue reviews with Product and delivery teams

### Collaboration with Existing Roles
- With Product Managers, communicates customer impact and priority needs.
- With Developers and QA/Quality Leads, provides production context and validates fixes.
- With Release/Delivery Managers, prepares rollout, rollback, and support notifications.
- With Project Managers, contributes risks, dependencies, and escalation updates.
- With Security/Compliance Leads, participates in incident and disclosure coordination.

---

## Roles in Smaller Teams

The personas above describe accountability, not a requirement to assign every role to a separate person. On smaller teams, responsibilities may be shared or combined with existing roles. The team should still name an owner for each relevant responsibility so that handoffs and decisions remain clear.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

