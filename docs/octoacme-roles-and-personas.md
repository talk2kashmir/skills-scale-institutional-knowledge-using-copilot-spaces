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

## UX / Design Lead

### Role Summary
The UX / Design Lead owns user research, interaction design, visual design, and usability validation. This role makes customer needs visible in product decisions and delivery plans.

### Responsibilities
- Research user needs and translate findings into design requirements
- Create interaction flows, prototypes, and visual designs
- Define usability expectations and validate designs with users
- Maintain design consistency and accessibility standards

### Goals
- Improve usability and customer value
- Reduce rework caused by unclear or untested requirements
- Provide an accessible, consistent experience

### Typical Interactions
- Partners with Product Managers on problem framing, success criteria, and prioritization
- Works with Developers on feasibility, implementation details, and design handoff
- Collaborates with QA / Test Leads on usability and accessibility acceptance
- Reviews outcomes with Project Managers and stakeholders to confirm readiness

---

## Engineering / Technical Lead

### Role Summary
The Engineering / Technical Lead sets technical direction and ensures that architecture, integrations, standards, and implementation decisions support reliable delivery.

### Responsibilities
- Establish technical direction and reusable standards
- Coordinate architecture and cross-system integration decisions
- Review technical designs and implementation readiness
- Identify technical dependencies and delivery risks

### Goals
- Deliver maintainable and scalable solutions
- Balance delivery speed with technical quality
- Surface technical trade-offs early

### Typical Interactions
- Guides Developers on implementation approach, code quality, and technical standards
- Aligns with Product Managers on feasibility, scope, and delivery trade-offs
- Shares dependencies and estimates with Project Managers
- Coordinates with QA / Test and Release / DevOps Leads on validation and deployment readiness
- Presents technical options and risks to stakeholders in coordination with Project Managers and Product Managers

---

## QA / Test Lead

### Role Summary
The QA / Test Lead defines the testing strategy and quality gates that demonstrate whether a deliverable meets its acceptance criteria.

### Responsibilities
- Define test scope, strategy, environments, and quality metrics
- Clarify acceptance criteria and testable edge cases
- Coordinate functional, integration, usability, and security validation
- Report defects, quality risks, and release readiness

### Goals
- Prevent defects from reaching production
- Improve test coverage and feedback speed
- Make quality and release risk visible

### Typical Interactions
- Partners with Product Managers to clarify acceptance criteria and desired outcomes
- Works with Developers to shift testing earlier and troubleshoot defects
- Coordinates usability validation with the UX / Design Lead
- Reports quality status and release blockers to Project Managers
- Collaborates with Security and Release / DevOps Leads on security checks and smoke testing
- Communicates acceptance and quality outcomes to stakeholders alongside Project Managers and Product Managers

---

## Release / DevOps Lead

### Role Summary
The Release / DevOps Lead owns deployment planning, automation, release health, and rollback preparedness for a project.

### Responsibilities
- Plan and document release activities and environments
- Automate build, deployment, verification, and rollback workflows
- Monitor release health and coordinate incident response
- Maintain operational readiness and runbooks

### Goals
- Deliver safe, repeatable, and observable releases
- Reduce deployment lead time and recovery time
- Keep rollback and mitigation plans available

### Typical Interactions
- Works with Developers on build and deployment readiness
- Coordinates smoke tests and environment validation with QA / Test Leads
- Aligns release windows and stakeholder communications with Project Managers and Product Managers
- Partners with Security Leads on controls, scanning, and incident escalation
- Provides release status and operational risks to stakeholders with Project Managers

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead defines how the project will measure outcomes, capture reliable data, and evaluate whether delivered work creates the intended value.

### Responsibilities
- Define instrumentation, metrics, dashboards, and experiment plans
- Validate data quality and measurement assumptions
- Analyze outcomes and communicate findings
- Identify missing evidence and data gaps

### Goals
- Establish measurable, trustworthy success criteria
- Turn project and product data into actionable decisions
- Improve learning after releases and retrospectives

### Typical Interactions
- Partners with Product Managers on success metrics, experiments, and outcome reviews
- Works with Developers to implement events, telemetry, and dashboards
- Provides milestone evidence and reporting to Project Managers and stakeholders
- Supplies evidence for retrospective decisions and follow-up actions

---

## Security Lead

### Role Summary
The Security Lead coordinates security requirements, threat analysis, remediation, and incident escalation throughout the project lifecycle.

### Responsibilities
- Define relevant security requirements and threat assumptions
- Coordinate security review, scanning, and remediation
- Support incident triage and escalation
- Track security risks and release gates

### Goals
- Reduce security exposure and unmanaged risk
- Integrate security validation into normal delivery
- Ensure issues are owned, remediated, and communicated

### Typical Interactions
- Works with Developers on secure implementation and vulnerability remediation
- Coordinates security validation with QA / Test Leads
- Aligns release controls and incident actions with Release / DevOps Leads
- Registers security risks and escalation needs with Project Managers
- Communicates material risks and decisions to stakeholders

---

## Shared Accountability and Handoffs

Clear delivery depends on explicit handoffs and shared accountability:

- Product Managers and UX / Design Leads align problem framing, customer needs, and success criteria before detailed planning.
- Engineering / Technical Leads and Developers set implementation direction; Developers and QA / Test Leads validate the resulting behavior and quality.
- QA / Test Leads confirm testing and quality evidence before the Release / DevOps Lead proceeds with release activities.
- Data / Analytics Leads ensure success metrics and instrumentation are established before launch and reviewed after delivery.
- Security Leads, QA / Test Leads, and Release / DevOps Leads agree on security and release gates for the appropriate risk level.
- Project Managers maintain the plan and risk record, while named role owners remain accountable for their domain decisions and follow-through.
- Retrospectives identify improvements that the Project Manager and role owners add to the backlog with a clear owner and due date.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
