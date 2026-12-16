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

## Additional Project Roles

These roles provide expertise and accountable ownership for work that commonly crosses product, delivery, technical, quality, and operational concerns. The project should identify an owner for each responsibility; one person may cover multiple roles when appropriate. Combining roles does not remove the need to make decision authority and handoffs clear.

### Project Sponsor / Business Owner

#### Role Summary
Provides business direction, sponsorship, and resources for the project, and remains accountable for the business case and high-level outcomes.

#### Responsibilities
- Confirm the business need, expected value, and continued sponsorship
- Secure or escalate resource and funding needs
- Make or escalate decisions about strategic scope, priority, and material trade-offs
- Resolve escalations that exceed the project team's authority

#### Interactions
- Works with the Project Manager (PM) on governance, status, major risks, and escalations
- Aligns with the Product Manager (PdM) on desired outcomes and priority changes
- Provides timely decisions to the team and relevant stakeholders; does not replace the PdM's day-to-day backlog prioritization

### Business Analyst

#### Role Summary
Translates business needs into clear requirements, workflows, and acceptance criteria that can be delivered and verified.

#### Responsibilities
- Elicit and document stakeholder needs, business rules, and current or target workflows
- Clarify requirements, assumptions, and dependencies and maintain traceability to acceptance criteria
- Identify gaps or conflicting requirements and bring them to the appropriate decision makers

#### Interactions
- Partners with stakeholders and the PdM to clarify problems, outcomes, and requirements
- Coordinates with the PM to surface requirement dependencies and planning impacts
- Works with Developers and QA/Testing to clarify acceptance criteria and ensure requirements can be implemented and validated

### UX / Product Designer

#### Role Summary
Researches user needs and shapes accessible, usable product experiences that support the intended outcomes.

#### Responsibilities
- Plan or conduct user research and synthesize user needs
- Create and validate user flows, prototypes, and interaction designs
- Incorporate accessibility and usability considerations into design decisions

#### Interactions
- Collaborates with the PdM on user problems, product direction, and prioritization
- Works with Developers and the Technical Lead / Architect on feasibility and implementation details
- Coordinates with QA/Testing on usability and accessibility validation, and with the PM on design dependencies and timing

### Technical Lead / Architect

#### Role Summary
Guides technical design and engineering practices so the solution is maintainable, secure, reliable, and aligned with project requirements.

#### Responsibilities
- Lead technical design and communicate architectural decisions
- Identify technical risks, quality needs, and integration dependencies
- Support estimation and promote appropriate engineering and testing practices

#### Interactions
- Guides Developers through design choices and implementation without replacing their ownership of code
- Shares technical estimates, risks, and dependencies with the PM
- Aligns with the PdM on technical trade-offs affecting scope or outcomes, and with QA/Testing on testability and technical quality
- Consults Security / Privacy Lead and DevOps / Release Manager when their expertise is needed

### DevOps / Release Manager

#### Role Summary
Coordinates deployment readiness and release operations, including the operational handoff and recovery approach.

#### Responsibilities
- Coordinate release plans, deployment windows, and readiness checks
- Ensure deployment, monitoring, and rollback or mitigation procedures are understood
- Surface operational dependencies and release risks before deployment

#### Interactions
- Works with Developers and QA/Testing on CI, environment readiness, and deployment verification
- Coordinates with the PM on release timing, dependencies, and risks
- Partners with Customer Support / Operations Representative on support readiness and handoff
- Aligns with the Technical Lead / Architect on technical release and recovery considerations

### Security / Privacy Lead

#### Role Summary
Advises the team on security and privacy requirements, risk management, and appropriate controls throughout delivery.

#### Responsibilities
- Identify applicable security and privacy requirements and review relevant design or data flows
- Advise on threat and privacy risks, mitigations, and verification needs
- Coordinate escalation through the established security or privacy incident process when needed

#### Interactions
- Works with the PM to record security and privacy risks, owners, and mitigations
- Partners with the PdM and stakeholders to clarify requirements and risk acceptance decisions
- Advises Developers and QA/Testing on implementation controls and verification; coordinates with the Technical Lead / Architect on design concerns
- Does not replace the designated Security on-call or incident response process

### Data / Analytics Lead

#### Role Summary
Defines how project outcomes will be measured and how the product or service will collect and report the required data.

#### Responsibilities
- Translate success metrics into measurement definitions and instrumentation needs
- Advise on data quality, interpretation, and reporting limitations
- Coordinate analysis of results after delivery to inform decisions

#### Interactions
- Aligns with the PdM and stakeholders on outcomes, metric definitions, and interpretation
- Works with Developers on instrumentation and with QA/Testing on measurement verification
- Coordinates with the PM on dependencies, reporting cadence, and communicating results

### Customer Support / Operations Representative

#### Role Summary
Represents customer-facing support and service operations in planning, release readiness, and post-release feedback.

#### Responsibilities
- Identify support, documentation, training, and operational readiness needs
- Prepare or coordinate support materials and escalation guidance
- Share customer feedback and recurring issues with the project team

#### Interactions
- Coordinates with the PM on readiness activities, handoffs, and release risks
- Works with the PdM to communicate customer impact and feed support insights into prioritization
- Partners with Developers and QA/Testing on issue triage and reproduction, and with the DevOps / Release Manager on operational handoff

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
