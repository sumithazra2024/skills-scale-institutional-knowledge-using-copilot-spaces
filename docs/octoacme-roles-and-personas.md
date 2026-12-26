# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A persona describes an area of accountability; on smaller projects, one person may cover multiple personas, and not every project needs a dedicated person for each role.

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

## UX/Design Leads

### Role Summary
UX/Design Leads guide user research and experience design so that delivered solutions are useful, accessible, and consistent with product goals.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create and validate user flows, interaction designs, and prototypes
- Define usability and accessibility considerations for designs
- Communicate design rationale, constraints, and open questions

### Goals
- Make the product intuitive and accessible for its intended users
- Validate important experience assumptions before implementation
- Reduce design-related rework through timely collaboration

### Typical Communication
- Research findings, design briefs, prototypes, and design reviews
- Design handoff notes and accessibility considerations
- Usability feedback shared with product and delivery teams

### Interaction with Existing Roles
- Partner with Product Managers to frame user problems, test assumptions, and align design with product outcomes
- Work with Developers to assess feasibility, document behavior, and clarify implementation details
- Coordinate with Project Managers on research, design review, and handoff dependencies and milestones

---

## QA/Test Leads

### Role Summary
QA/Test Leads establish how the team will verify that changes meet requirements and are ready for release. They advise on quality practices; quality remains a shared responsibility across the team.

### Responsibilities
- Define risk-based test strategies and quality gates
- Identify test coverage needs, including automation and exploratory testing
- Coordinate defect triage and communicate quality risks
- Assess test results against agreed acceptance and release criteria

### Goals
- Detect important defects early and reduce escaped defects
- Make release quality and known risks visible
- Ensure testing is repeatable and proportionate to project risk

### Typical Communication
- Test plans, quality reports, and defect-tracking updates
- Test scenarios and coverage discussions during planning and reviews
- Release-readiness assessments and escalations

### Interaction with Existing Roles
- Collaborate with Developers on testability, automated checks, defect reproduction, and fixes
- Work with Product Managers to clarify acceptance criteria and prioritize quality trade-offs
- Coordinate with Project Managers on test dependencies, quality milestones, and escalation of release risks

---

## Release/DevOps Leads

### Role Summary
Release/DevOps Leads coordinate the technical and operational practices needed to build, deploy, observe, and safely operate software.

### Responsibilities
- Identify environment, infrastructure, and deployment requirements
- Plan release steps, automation, monitoring, and rollback options
- Surface operational dependencies and reliability risks
- Coordinate deployment readiness and operational handoffs

### Goals
- Make releases reliable, observable, and recoverable
- Reduce manual deployment effort and operational surprises
- Ensure operational readiness is considered during project planning

### Typical Communication
- Deployment plans, runbooks, and release checklists
- Environment and pipeline updates
- Monitoring, incident, and rollback information

### Interaction with Existing Roles
- Partner with Developers on build pipelines, deployment configuration, observability, and operational requirements
- Align with Product Managers on rollout scope, timing, and customer impact
- Coordinate with Project Managers on release dependencies, readiness milestones, stakeholder updates, and escalation paths

---

## Business/Data Analysts

### Role Summary
Business/Data Analysts clarify business needs and use available data to inform decisions and measure results. Depending on project needs, one person or separate specialists may cover these responsibilities.

### Responsibilities
- Translate business questions into requirements, workflows, or analysis plans
- Identify relevant data sources, definitions, and quality limitations
- Analyze results and communicate evidence, assumptions, and uncertainty
- Support measurement plans for product and project outcomes

### Goals
- Make requirements and decision inputs clear and traceable
- Provide trustworthy evidence for prioritization and evaluation
- Help teams learn whether delivered changes achieved intended outcomes

### Typical Communication
- Requirements and process maps
- Analysis summaries, metric definitions, and dashboards
- Findings and caveats shared in planning and review discussions

### Interaction with Existing Roles
- Work with Product Managers to refine needs, prioritize opportunities, and define outcome measures
- Coordinate with Project Managers on scope, reporting needs, analysis dependencies, and delivery status measures
- Partner with Developers on instrumentation, data definitions, and technical constraints affecting data quality

---

## Customer/Support Liaisons

### Role Summary
Customer/Support Liaisons bring customer feedback and support experience into project decisions and help teams prepare for customer-facing changes.

### Responsibilities
- Summarize customer feedback, support trends, and recurring pain points
- Help clarify customer impact and reproduce reported issues
- Identify support readiness needs, such as help content or escalation guidance
- Share relevant updates with customer-facing teams while respecting communication plans

### Goals
- Ensure customer needs and support impacts are visible in project decisions
- Improve issue triage and continuity between delivery and support
- Help customers and support teams navigate product changes

### Typical Communication
- Feedback summaries, issue trends, and impact assessments
- Support-readiness notes, FAQs, and escalation information
- Coordinated updates with customer-facing teams

### Interaction with Existing Roles
- Share feedback and evidence with Product Managers to inform discovery, prioritization, and validation
- Work with Developers to clarify issue reports, reproduce problems, and communicate resolution details
- Coordinate with Project Managers on customer-facing milestones, support readiness, and escalation timing

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads advise on security, privacy, and regulatory requirements that apply to a project and help teams identify and address related risks.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review designs and plans for relevant risks and required controls
- Advise on evidence, approvals, and remediation needed to meet obligations
- Escalate unresolved material risks through established governance paths

### Goals
- Identify and address security and compliance risks early
- Make requirements and residual risks visible to accountable decision-makers
- Support delivery of trustworthy products without avoidable late-stage surprises

### Typical Communication
- Risk assessments, control requirements, and review findings
- Security and compliance checklists or evidence requests
- Escalations and guidance on remediation priorities

### Interaction with Existing Roles
- Collaborate with Developers on secure design, implementation controls, verification, and remediation
- Work with Product Managers to clarify obligations and weigh customer and product trade-offs; required controls remain constraints, not optional scope choices
- Coordinate with Project Managers on review dependencies, evidence milestones, risk tracking, and timely escalation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign personas according to project needs and team capacity; related responsibilities may be combined when appropriate, while keeping ownership and decision accountability explicit.
