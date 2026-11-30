# OctoAcme Project Management Docs

OctoAcme manages work through a lightweight project lifecycle that begins with initiation and project authorization. Teams validate the problem, objective, measurable success criteria, stakeholders, initial risks, and resource needs before moving to planning. The Project Manager coordinates planning and delivery, the Product Manager owns outcomes and backlog prioritization, Developers implement and test the solution, and QA/Testing validates acceptance criteria and quality.

Approved work is converted into an actionable backlog with clear acceptance criteria, estimates, ownership, dependencies, milestones, and a Definition of Done. Delivery follows a regular team rhythm: short daily standups for progress and blockers, weekly delivery and PM–PdM syncs, milestone demos, and stakeholder updates. GitHub Projects or another shared project board provides one visible source of truth, from Backlog through Ready, In Progress, In Review, QA, and Done.

OctoAcme uses proactive risk and communication practices to keep work aligned. Risks are maintained in a register with impact, likelihood, ownership, mitigation, and status, while dependencies and decisions are communicated through shared plans and weekly updates. Blockers follow a defined escalation path from team triage to the PM, Product Lead or dependent teams, and sponsors when there is significant business impact.

Quality is built into planning and execution through unit and integration tests, end-to-end smoke tests for critical flows, CI-based linting and security scanning, small reviewed pull requests, and manual QA when needed. Before deployment, teams verify acceptance criteria, passing CI, release notes, rollback plans, and smoke tests. Releases are staged and verified, then announced to stakeholders and support; retrospectives after sprints, releases, incidents, or milestones produce owned, timed improvements that are tracked back into the project backlog.

## Process documents

- [Project Management Overview](docs/octoacme-project-management-overview.md) — principles, roles, lifecycle, core artifacts, and communication cadence.
- [Project Initiation Guide](docs/octoacme-project-initiation.md) — validate the need, align stakeholders, define outcomes, and decide whether to proceed to planning.
- [Project Planning](docs/octoacme-project-planning.md) — turn approved work into a prioritized backlog, estimates, milestones, and delivery plan.
- [Execution & Tracking](docs/octoacme-execution-and-tracking.md) — manage day-to-day delivery, quality, reporting, and blocker escalation.
- [Risk Management & Communication](docs/octoacme-risks-and-communication.md) — identify, assess, mitigate, monitor, and communicate risks and dependencies.
- [Release & Deployment Guide](docs/octoacme-release-and-deployment.md) — prepare, deploy, verify, announce, and roll back releases when needed.
- [Retrospective & Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md) — capture learnings and track actionable improvements.
- [OctoAcme Personas](docs/octoacme-roles-and-personas.md) — responsibilities and communication patterns for developers, product managers, and project managers.
