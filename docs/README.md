# OctoAcme Project Management Processes

Welcome to the OctoAcme project management documentation. This folder contains comprehensive guides that standardize how we run projects, manage delivery, and scale institutional knowledge across the team.

## Overview

OctoAcme follows a structured, lifecycle-based approach to project management that emphasizes customer value, iterative delivery, and data-informed decision-making. All projects follow these five core phases:

1. **Initiation** — Validate business need, align stakeholders, and define success criteria
2. **Planning** — Break work into shippable increments, identify risks and dependencies
3. **Execution** — Build, test, review, and deliver incrementally with daily standups and progress tracking
4. **Release** — Deploy to production with proper verification and rollback plans
5. **Close & Retrospective** — Capture learnings and feed improvements back into the process

## Key Principles

- **Customer-first**: Prioritize customer value and usability in all decisions
- **Iterative delivery**: Ship small, testable increments and gather feedback early
- **Clear ownership**: Every project has a named Project Manager (PM) and Product Manager (PdM)
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback, learning, and continuous improvement

## Core Roles

- **Project Manager (PM)**: Coordinates delivery, schedules, risks, and communications
- **Product Manager (PdM)**: Defines outcomes, prioritizes backlog, and measures success
- **Developers**: Implement features, collaborate on design and testability
- **QA/Testing**: Validate quality and acceptance criteria
- **Stakeholders**: Provide inputs, context, and approvals

## Process Documents

### 1. [Project Initiation Guide](octoacme-project-initiation.md)
**When**: Starting a new project or feature proposal
- Confirm business need and measurable outcomes
- Identify stakeholders and champions
- Define success criteria and initial timeline
- Create a Project One-pager and assess go/no-go for planning

### 2. [Project Planning](octoacme-project-planning.md)
**When**: Converting approved initiatives into actionable plans
- Break work into shippable increments
- Create prioritized backlog with acceptance criteria
- Estimate scope and define Definition of Done (DoD)
- Identify dependencies, risks, and milestones

### 3. [Execution & Tracking](octoacme-execution-and-tracking.md)
**When**: Managing day-to-day delivery and tracking progress
- Daily standups (15 min) with focus on blockers and dependencies
- Weekly delivery syncs to show progress and flag risks
- Use project boards (Backlog, Ready, In Progress, In Review, QA, Done)
- Run quality checks: unit tests, integration tests, CI security scanning
- Track velocity and burndown metrics

### 4. [Risk Management & Communication](octoacme-risks-and-communication.md)
**When**: Identifying, tracking, and escalating risks throughout the project
- Maintain a Risk Register with ID, description, impact, likelihood, owner, mitigation
- Three-level escalation: Team → PM → Product Lead → Sponsor
- Weekly stakeholder updates with progress, blockers, and decisions needed
- Clear incident communication and post-incident retrospectives

### 5. [Release & Deployment Guide](octoacme-release-and-deployment.md)
**When**: Preparing features for production release
- Pre-release requirements: acceptance criteria met, CI passing, security scans clean, release notes drafted
- Deployment checklist: schedule window, backup/snapshot, staging smoke tests, production deploy
- Rollback playbook for critical issues
- Release notes template for stakeholder communication

### 6. [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
**When**: After each sprint, release, or important milestone
- Structure: what went well, what could improve, action items
- 45–75 minute timebox with anonymous idea boards for candor
- Track action items in backlog with owners and due dates
- Review and measure impact of improvements in weekly PM syncs

### 7. [Roles & Personas](octoacme-roles-and-personas.md)
**Reference**: Detailed responsibilities, goals, and communication patterns for each role
- Developers, Product Managers, Project Managers
- Used to frame scenarios and provide role-specific guidance

## Communication Cadence

- **Daily**: Team standups (15 min) — blockers, progress, dependencies
- **Weekly**: PM + PdM sync, delivery team standups, risk register review
- **Monthly**: Stakeholder updates and roadmap reviews
- **Ad-hoc**: Escalations and incident communications

## Key Artifacts

Every project maintains:
- **Project Charter / One-pager**: Problem, goal, success metrics, timeline, stakeholders
- **Roadmap & Release Plan**: Milestones and delivery timeline
- **Sprint/Iteration Backlog**: Prioritized work with acceptance criteria
- **Risk Register**: Identified risks with impact, likelihood, owner, and mitigation
- **Definition of Done (DoD)**: Quality and completion standards
- **Retrospective Notes**: Learnings and action items for continuous improvement

## Getting Started

1. **New Project?** Start with [Project Initiation](octoacme-project-initiation.md)
2. **Planning Phase?** Move to [Project Planning](octoacme-project-planning.md)
3. **Actively Executing?** Reference [Execution & Tracking](octoacme-execution-and-tracking.md)
4. **About to Release?** Check [Release & Deployment](octoacme-release-and-deployment.md)
5. **Wrapping Up?** Schedule a [Retrospective](octoacme-retrospective-and-continuous-improvement.md)

For any other questions about roles, responsibilities, or communication, refer to [Roles & Personas](octoacme-roles-and-personas.md) and [Risk Management & Communication](octoacme-risks-and-communication.md).

## Using These Docs in Copilot Spaces

These documents are optimized for use as context in Copilot Spaces. Add them to your Space to:
- Ground Copilot's knowledge in OctoAcme processes
- Get role-specific guidance and checklist prompts
- Accelerate onboarding for new team members
- Standardize project execution across teams

## Contributing to Process Documentation

Process improvements and clarifications are encouraged. When you identify a gap or improvement opportunity:

1. Use the **"Add Content to Project Management Process Docs"** issue template in `.github/ISSUE_TEMPLATE/`
2. Describe the update needed and explain the rationale
3. Submit a pull request with your proposed changes
4. Ensure updates maintain alignment with existing documentation

This living documentation approach ensures OctoAcme processes remain current, accessible, and continuously refined based on team experience and feedback.

---

**Last Updated**: June 2, 2026  
**Maintained by**: OctoAcme Project Management Team
