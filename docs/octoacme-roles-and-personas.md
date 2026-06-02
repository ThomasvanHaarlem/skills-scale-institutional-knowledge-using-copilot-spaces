# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Core Roles

### Developers

#### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

#### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

#### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

#### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

### Product Managers

#### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

#### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

#### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

#### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

### Project Managers

#### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

#### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

#### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

#### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Specialized Roles

### Scrum Master

#### Role Summary
The Scrum Master facilitates agile practices and removes impediments to help the team deliver effectively. They coach the team on continuous improvement and foster a culture of psychological safety and accountability.

#### Responsibilities
- Facilitate daily standups, sprint planning, reviews, and retrospectives
- Identify and help remove blockers that impede team progress
- Coach the team on agile principles and practices
- Protect the team from external interruptions and scope creep
- Track and support action items from retrospectives
- Escalate systemic issues that require leadership intervention

#### Goals
- Maximize team velocity and predictability
- Foster psychological safety and continuous improvement
- Enable self-organizing teams
- Reduce cycle time and increase delivery frequency

#### Interactions
- **With Developers**: Daily collaboration to remove blockers; coaching on team process
- **With Product Managers**: Coordinate sprint priorities and backlog readiness
- **With Project Managers**: Align on timelines and escalation paths
- **With Leadership**: Escalate systemic impediments

#### Typical Communication
- Facilitation of ceremonies (standups, planning, retros)
- One-on-ones with team members
- Impediment tracking and resolution logs
- Retrospective action item ownership and follow-up

---

### Business Analyst

#### Role Summary
Business Analysts bridge the gap between business stakeholders and the delivery team. They elicit, document, and clarify requirements to ensure solutions address real business needs and are implementable.

#### Responsibilities
- Gather and document business requirements from stakeholders
- Translate business needs into clear, testable acceptance criteria
- Conduct interviews and workshops to understand user needs and workflows
- Create process flows, user stories, and requirements documentation
- Validate that solutions meet business objectives
- Identify and flag scope changes or requirement conflicts

#### Goals
- Ensure solutions solve real business problems
- Reduce rework due to requirement ambiguity
- Improve communication between business and engineering
- Increase stakeholder satisfaction with delivered outcomes

#### Interactions
- **With Product Managers**: Collaborate on prioritization and acceptance criteria
- **With Developers**: Clarify requirements and validate feasibility
- **With QA/Testing**: Ensure test cases align with business intent
- **With Stakeholders**: Gather and validate requirements

#### Typical Communication
- Requirements documentation and user stories
- Workshop facilitation and notes
- Requirement traceability matrices
- Stakeholder signoff on specifications

---

### Design Lead / UX Designer

#### Role Summary
Design Leads own the user experience and visual design quality of features and products. They conduct user research, design solutions, and ensure usability standards are met throughout delivery.

#### Responsibilities
- Conduct user research and usability testing
- Create wireframes, prototypes, and visual designs
- Define design system standards and component specifications
- Collaborate with Product and Developers on feasibility and implementation
- Validate designs against user needs and accessibility standards
- Provide design feedback and review throughout development

#### Goals
- Deliver intuitive, accessible user experiences
- Build brand consistency and design quality
- Reduce post-launch usability issues
- Maximize user adoption and satisfaction

#### Interactions
- **With Product Managers**: Define feature requirements from a UX perspective
- **With Developers**: Ensure designs are feasible and implementable
- **With QA/Testing**: Validate that implementations match design specs
- **With Stakeholders**: Gather user feedback and conduct testing

#### Typical Communication
- Design specifications and component libraries
- Wireframes and prototypes
- Usability testing reports
- Design review sessions and feedback

---

### QA Automation Engineer

#### Role Summary
QA Automation Engineers design and maintain automated test suites to ensure quality, prevent regressions, and enable fast, reliable delivery. They work closely with Developers to ensure testability and coverage.

#### Responsibilities
- Design automated test strategies (unit, integration, end-to-end)
- Develop and maintain automated test scripts and frameworks
- Execute and monitor test suites in CI/CD pipelines
- Identify and document defects and quality trends
- Collaborate with Developers on test coverage and testability
- Support manual QA with test data and environment setup

#### Goals
- Achieve high test coverage and regression safety
- Enable fast, confident deployments
- Reduce manual testing effort and cycle time
- Improve code quality through early defect detection

#### Interactions
- **With Developers**: Collaborate on testability; review code for test coverage
- **With QA/Testing**: Coordinate automated and manual test strategies
- **With DevOps**: Integrate tests into CI/CD pipelines
- **With Product Managers**: Define critical test scenarios

#### Typical Communication
- Test automation reports and metrics
- Test case documentation
- Defect logs and quality dashboards
- Code review comments on testability

---

### DevOps Engineer

#### Role Summary
DevOps Engineers build, maintain, and optimize the infrastructure, deployment pipelines, and observability that enable safe, frequent delivery to production.

#### Responsibilities
- Design and implement CI/CD pipelines and automation
- Manage infrastructure as code (IaC) for repeatable, scalable deployments
- Configure monitoring, logging, and alerting for production systems
- Implement backup, disaster recovery, and incident response procedures
- Optimize performance, reliability, and cost of infrastructure
- Support rollback and incident response activities

#### Goals
- Enable fast, reliable, and safe deployments
- Maintain high availability and system performance
- Reduce mean time to recovery (MTTR) from incidents
- Optimize infrastructure cost and efficiency

#### Interactions
- **With Developers**: Support deployment process; provide observability and logging
- **With Project Managers**: Coordinate deployment windows and release timelines
- **With QA Automation Engineers**: Integrate automated tests into pipelines
- **With On-call/SRE teams**: Support incident response and system health

#### Typical Communication
- Deployment runbooks and pipeline documentation
- Infrastructure diagrams and change logs
- Monitoring dashboards and alerting policies
- Post-incident reviews and system health reports

---

### Data Scientist / Analyst

#### Role Summary
Data Scientists and Analysts design experiments, perform analysis, and translate data into insights to drive product decisions, measure outcomes, and optimize performance.

#### Responsibilities
- Design experiments to validate hypotheses and measure feature impact
- Perform data analysis to identify trends, patterns, and opportunities
- Build dashboards and reports to track key metrics and KPIs
- Collaborate with Product on success metrics and measurement strategy
- Provide insights to inform prioritization and product decisions
- Communicate findings clearly to both technical and non-technical audiences

#### Goals
- Drive data-informed product decisions
- Measure and demonstrate value of delivered features
- Identify opportunities for optimization and improvement
- Build a culture of measurement and experimentation

#### Interactions
- **With Product Managers**: Define success metrics and measurement strategy
- **With Developers**: Instrument code for data collection and observability
- **With Project Managers**: Track and report on project outcomes and KPIs
- **With Leadership**: Present insights and business impact findings

#### Typical Communication
- Analysis reports and data visualizations
- Metric definitions and dashboards
- Experiment designs and results
- Executive briefings and insights

---

## How these personas are used in the exercise

- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- When scaling projects, identify which specialized roles are needed and ensure clear ownership and communication pathways.

---

## Persona Interaction Matrix

| Role | Developers | Product Managers | Project Managers | Scrum Master | Business Analyst | Design Lead | QA Auto Engineer | DevOps Engineer | Data Scientist |
|------|-----------|-----------------|-----------------|-------------|-----------------|------------|-----------------|-----------------|----------------|
| **Developers** | Code review | Requirements & acceptance criteria | Scheduling & planning | Blocker removal | Requirement clarity | Design specs | Test coverage | Deployment support | Instrumentation |
| **Product Managers** | Implementation feedback | Prioritization & roadmap | Release planning | Backlog readiness | Requirements validation | Feature definition | QA strategy | Release timing | Success metrics |
| **Project Managers** | Scheduling | Timeline coordination | Risk management | Process facilitation | Scope validation | Timeline impact | Test timelines | Deployment windows | Outcome tracking |
| **Scrum Master** | Process coaching | Backlog preparation | Escalation coordination | Process facilitation | Requirement readiness | Design review prep | Test strategy prep | Pipeline optimization | Metric definition |
| **Business Analyst** | Requirements clarification | Requirements prioritization | Scope documentation | Workshop facilitation | Requirements validation | User needs alignment | Test case creation | Data requirements | Business impact analysis |
| **Design Lead** | Implementation feedback | User research & specs | Timeline impact | Design review facilitation | User workflow documentation | Design standards | Acceptance validation | Design system documentation | UX metrics & insights |
| **QA Auto Engineer** | Test coverage & feedback | Quality metrics & acceptance | Release readiness | Test strategy coordination | Test case definition | Acceptance validation | Test automation planning | CI/CD test integration | Test coverage metrics |
| **DevOps Engineer** | Deployment support | Release coordination | Deployment planning | Pipeline optimization | Infrastructure requirements | Environment setup | Test environment setup | Infrastructure optimization | Monitoring & alerting |
| **Data Scientist** | Code instrumentation | Metric analysis & insights | Outcome reporting | Success metric tracking | Business impact analysis | UX analytics | Test result analysis | System performance analysis | Analytics strategy |
