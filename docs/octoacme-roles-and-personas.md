# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assign these roles according to project size and needs; one person may hold multiple roles when responsibilities and decision boundaries remain clear.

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

### Key Interactions
- Clarify requirements and acceptance criteria with the Product Manager.
- Coordinate scope, estimates, dependencies, and risks with the Project Manager and Delivery Lead.
- Work with QA/Test Lead on testability, defects, and quality expectations.
- Consult UX/Design and Security leads on experience and security requirements.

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

### Key Interactions
- Partner with the Project Manager on scope, milestones, risks, and stakeholder updates.
- Consult the Delivery Lead on feasibility, technical options, and implementation sequencing.
- Work with UX/Design on user needs and with QA/Test Lead on acceptance criteria.
- Align release scope and customer communication with Release/Deployment and Support/Customer Success roles.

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

### Key Interactions
- Integrate plans and surface trade-offs with the Product Manager and Delivery Lead.
- Coordinate readiness and handoffs with QA/Test, Release/Deployment, Security, and Support roles.
- Escalate unresolved cross-team dependencies or decisions through the agreed sponsor and governance path.

---

## Delivery Lead / Engineering Lead

### Role Summary
The Delivery Lead coordinates technical implementation and engineering readiness. This role may be held by an engineering lead and does not replace the Project Manager's ownership of the integrated project plan.

### Responsibilities
- Coordinate technical implementation plans, architecture decisions, and engineering dependencies.
- Help the team assess technical feasibility, effort, sequencing, and capacity.
- Identify technical risks and coordinate mitigation with the appropriate owners.
- Ensure engineering work is ready for integration and handoff.

### Goals
- Deliver technically sound, maintainable increments.
- Make engineering dependencies and trade-offs visible early.
- Support predictable implementation without compromising quality.

### Typical Communication
- Technical design discussions, backlog refinement, and delivery planning.
- Engineering readiness updates and technical risk reviews.

### Key Interactions and Boundaries
- Advises the Product Manager on feasibility and options; the Product Manager retains ownership of product outcomes and backlog priority.
- Works with the Project Manager on schedule, dependencies, capacity, and risk; the Project Manager retains ownership of integrated planning and stakeholder coordination.
- Coordinates implementation with Developers and partners with QA/Test, UX/Design, and Security roles on technical requirements.

---

## QA Lead / Test Lead

### Role Summary
The QA/Test Lead coordinates the test approach and quality gates for the project. The role complements, rather than replaces, every team member's responsibility for quality.

### Responsibilities
- Define a risk-based test strategy covering applicable unit, integration, end-to-end, and manual testing.
- Clarify test ownership, environments, and quality gates.
- Coordinate test execution, defect triage, and evidence of acceptance.
- Identify quality risks and communicate readiness concerns.

### Goals
- Verify that delivered work meets acceptance criteria and quality expectations.
- Detect defects and risks early, efficiently, and transparently.

### Typical Communication
- Test plans, defect reports, quality status, and release-readiness discussions.

### Key Interactions and Boundaries
- Collaborates with the Product Manager to make acceptance criteria testable.
- Works with Developers on testability, automation, and defect resolution; Developers remain responsible for tests for their code.
- Coordinates with the Release/Deployment Manager on evidence and quality gates. Any release exception follows the team's established decision and escalation process.

---

## UX / Design Lead

### Role Summary
The UX/Design Lead represents user needs and experience quality throughout discovery and delivery.

### Responsibilities
- Research user needs and translate them into workflows, prototypes, and design guidance.
- Maintain design consistency and identify usability risks.
- Validate designs with users or other appropriate evidence.
- Support implementation and review delivered experiences for alignment with agreed designs.

### Goals
- Make the product useful, accessible, and coherent for its intended users.
- Identify usability issues before they become costly to address.

### Typical Communication
- Design reviews, research readouts, prototypes, and collaboration with product and engineering.

### Key Interactions and Boundaries
- Partners with the Product Manager on user problems and requirements; the Product Manager owns product outcomes and priority.
- Works with Developers and the Delivery Lead to assess feasibility and implementation trade-offs.
- Shares usability and acceptance considerations with QA/Test Lead and stakeholders.

---

## Scrum Master / Agile Facilitator

### Role Summary
The Scrum Master / Agile Facilitator helps the team use its agreed ways of working, improve flow, and address impediments. This role is facilitative and does not assume project decision authority.

### Responsibilities
- Facilitate team ceremonies and collaborative planning when requested.
- Help identify and remove impediments or route them to the right owner.
- Encourage continuous improvement and make workflow issues visible.
- Support healthy, focused team collaboration.

### Goals
- Improve delivery flow and team learning.
- Enable effective collaboration without adding unnecessary process.

### Typical Communication
- Team ceremonies, impediment follow-ups, and retrospective action tracking.

### Key Interactions and Boundaries
- Facilitates planning with Developers and the Product Manager, who retains backlog priority and product decisions.
- Coordinates with the Project Manager to avoid duplicating schedule, risk, and stakeholder-management responsibilities.
- Raises cross-team impediments to the Project Manager or agreed escalation owner; does not independently change scope or commitments.

---

## Security Lead / Security Champion

### Role Summary
The Security Lead or Security Champion helps the team identify and address security requirements and risks. For security incidents, the established security incident runbook and Security on-call take precedence.

### Responsibilities
- Advise on security requirements, threat modeling, and secure design.
- Help identify vulnerabilities and coordinate remediation and verification.
- Promote secure development practices and security readiness.
- Escalate significant security risks through the designated security process.

### Goals
- Reduce security risk across design, implementation, and release.
- Make security responsibilities and escalation paths clear to the team.

### Typical Communication
- Design and threat-model reviews, security findings, remediation tracking, and incident channels.

### Key Interactions and Boundaries
- Advises Developers and the Delivery Lead on secure implementation; Developers remain responsible for implementing and testing secure changes.
- Partners with QA/Test and Release/Deployment roles on security verification and release readiness.
- Coordinates with the Project Manager on project-level risk visibility, while security incidents follow the security incident runbook and Security on-call.

---

## Release / Deployment Manager

### Role Summary
The Release/Deployment Manager coordinates release readiness and execution, ensuring that deployment steps, verification, communication, and rollback planning are aligned.

### Responsibilities
- Coordinate release scope, timing, readiness checks, and deployment responsibilities.
- Confirm that release notes, smoke tests, monitoring, and rollback or mitigation plans are prepared.
- Coordinate deployment and post-deployment verification, and communicate release status.
- Record release issues and follow-up actions.

### Goals
- Make releases predictable, observable, and recoverable.
- Ensure teams and stakeholders know the release status and required actions.

### Typical Communication
- Release checklists, deployment plans, readiness reviews, and release announcements.

### Key Interactions and Boundaries
- Coordinates release execution with Developers, QA/Test Lead, Security Lead, Support/Customer Success, and stakeholders.
- Works with the Product Manager to confirm release scope and with the Project Manager to align schedule and communications.
- Coordinates deployment but does not independently accept product scope or waive required quality or security gates; exceptions follow established governance.

---

## Support / Customer Success Representative

### Role Summary
The Support/Customer Success Representative brings customer-facing operational knowledge into planning and helps prepare teams to support and learn from releases.

### Responsibilities
- Share customer feedback, common support issues, and operational needs.
- Identify support documentation, training, and readiness requirements.
- Coordinate customer-facing feedback and issue trends after launch.
- Route urgent incidents through the established support and incident processes.

### Goals
- Make releases supportable and customer communications useful.
- Close the feedback loop between customers and product teams.

### Typical Communication
- Support readiness reviews, knowledge-base updates, customer feedback summaries, and incident coordination.

### Key Interactions and Boundaries
- Partners with the Product Manager to convey customer needs and assess outcomes.
- Works with the Project Manager and Release/Deployment Manager on readiness, timing, and communications.
- Coordinates with Developers and QA/Test on reproducible issues and verification; uses the established incident process for critical issues.

---

## Stakeholder Liaison / Governance Lead

### Role Summary
The Stakeholder Liaison / Governance Lead coordinates required approvals, decision forums, and cross-organizational alignment when a project has complex governance needs. This role may be unnecessary for smaller projects.

### Responsibilities
- Identify decision-makers, approval requirements, and governance checkpoints.
- Coordinate stakeholder inputs and ensure decisions and rationale are recorded.
- Surface unresolved cross-organizational dependencies and approval risks.
- Clarify the route for decisions that exceed the team's authority.

### Goals
- Enable timely decisions with the right people involved.
- Maintain transparent, traceable approvals and alignment.

### Typical Communication
- Decision logs, governance reviews, stakeholder briefings, and escalation summaries.

### Key Interactions and Boundaries
- Works with the Project Manager on stakeholder coordination, status, and escalation; the Project Manager retains ownership of integrated delivery coordination.
- Partners with the Product Manager on product decisions and with the Sponsor or designated governance body on approvals within their authority.
- Does not replace accountable decision-makers; records and routes decisions to the appropriate owner.

---

## Role Assignment and Collaboration
- Assign roles based on project needs; a person may hold multiple roles, but document who owns each decision and handoff.
- The Product Manager owns product outcomes and backlog priority. The Project Manager owns integrated delivery planning, risks, schedule, and stakeholder coordination.
- Domain leads advise and coordinate within their areas, make decisions delegated to them, and raise cross-functional risks or decisions to the accountable owner.
- Use the project's agreed escalation paths for unresolved blockers, security incidents, and release exceptions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
