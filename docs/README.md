# OctoAcme Project Management Docs

Welcome to OctoAcme's program and project management process documentation. This folder contains the authoritative guidance for how we plan, execute, release, and continuously improve our projects.

## OctoAcme Project Management Processes

### Overview & Lifecycle
OctoAcme follows a structured project lifecycle spanning five key phases: **Initiation, Planning, Execution, Release, and Close & Retrospective**. Projects begin with a lightweight Project One-pager that validates business need, identifies stakeholders, and confirms success metrics before advancing to planning. Once approved, the team breaks work into shippable increments, estimates scope, and creates a prioritized backlog with clear acceptance criteria. This iterative approach enables teams to deliver customer value incrementally while maintaining alignment across stakeholders, from project kickoff through post-release reviews.

### Roles & Communication Structure
Three core personas drive OctoAcme projects: **Project Managers** coordinate schedules, risks, and communications; **Product Managers** define what should be built and prioritize based on customer value; and **Developers** design, build, and test solutions while contributing to planning and risk identification. Communication occurs through multiple channels—daily standups for team-level progress, weekly PM/PdM syncs for coordination, and monthly stakeholder updates for visibility. Risks and blockers follow a three-level escalation path from team triage, to PM involvement with Product Lead, and finally to sponsor-level escalation for business-critical issues.

### Quality, Testing & Delivery Standards
OctoAcme emphasizes quality through a combination of automated and manual validation: unit tests for new logic, integration tests where applicable, and end-to-end smoke tests before release. Pull requests must be small (≤400 lines when possible), include issue links and acceptance criteria, and pass CI/linting before requiring at least one approval. Releases are governed by pre-deployment checklists covering acceptance criteria verification, security scanning, smoke testing, and rollback planning. A comprehensive Risk Register tracks dependencies and mitigation strategies, reviewed weekly to ensure proactive management of delivery threats.

### Continuous Improvement Culture
Following each sprint, release, or milestone, OctoAcme conducts retrospectives to capture learnings and convert them into actionable improvements. These sessions prioritize 2-3 top action items with clear owners and due dates, tracked through the project backlog or GitHub issues. The organization measures the impact of improvements and celebrates wins, fostering a culture of psychological safety where feedback is encouraged and small, iterative changes drive ongoing operational excellence.

## Process Documents

### Core Process Docs

- **[octoacme-project-management-overview.md](./octoacme-project-management-overview.md)** — Start here for an overview of roles, principles, the project lifecycle, and how to use these process documents.

- **[octoacme-project-initiation.md](./octoacme-project-initiation.md)** — Guidance and templates for validating new project ideas, aligning stakeholders, and creating a Project One-pager.

- **[octoacme-project-planning.md](./octoacme-project-planning.md)** — Planning activities, backlog templates, estimation, Definition of Done, and risk/dependency management.

- **[octoacme-execution-and-tracking.md](./octoacme-execution-and-tracking.md)** — Day-to-day execution, team rhythm, workflows, quality assurance, and blocker escalation.

- **[octoacme-release-and-deployment.md](./octoacme-release-and-deployment.md)** — Release types, pre-release requirements, deployment checklist, and rollback playbook.

- **[octoacme-retrospective-and-continuous-improvement.md](./octoacme-retrospective-and-continuous-improvement.md)** — Retrospective structure, running effective retros, and tracking improvements.

### Supporting Reference Docs

- **[octoacme-risks-and-communication.md](./octoacme-risks-and-communication.md)** — Risk register templates, risk lifecycle, stakeholder communication, and escalation paths.

- **[octoacme-roles-and-personas.md](./octoacme-roles-and-personas.md)** — Detailed role descriptions and responsibilities for Developers, Product Managers, and Project Managers.

## How to Use These Docs

- **New to OctoAcme?** Start with [octoacme-project-management-overview.md](./octoacme-project-management-overview.md) for the big picture, then reference specific docs as needed.

- **Starting a project?** Follow [octoacme-project-initiation.md](./octoacme-project-initiation.md) to begin, then move to [octoacme-project-planning.md](./octoacme-project-planning.md).

- **In execution?** Use [octoacme-execution-and-tracking.md](./octoacme-execution-and-tracking.md) and [octoacme-risks-and-communication.md](./octoacme-risks-and-communication.md) as your daily reference.

- **Preparing a release?** Review [octoacme-release-and-deployment.md](./octoacme-release-and-deployment.md) before deploying.

- **Running a retrospective?** See [octoacme-retrospective-and-continuous-improvement.md](./octoacme-retrospective-and-continuous-improvement.md).

## Contributing to Process Docs

To propose updates or new content for these process documents, open an issue using the **"Add Content to Project Management Process Docs"** issue template. Include:
- Which document you're updating (or note if it's a new document)
- A summary of the proposed content
- The rationale for the update
- Suggested content or examples

## Questions?

If you have questions about OctoAcme's project management processes, please reach out to your Product Manager or Project Manager, or open an issue in this repository.
