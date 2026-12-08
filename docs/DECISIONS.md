# Architecture and Team Decisions

Use this file to record decisions that affect more than one team member or module.

| Date | Decision | Reason | Status |
|---|---|---|---|
| 2026-12-08 | Use one GitHub monorepo for frontend, backend, documentation and activity logs. | Keeps one project history and simplifies coordination for an eight-member team. | Proposed – team confirmation needed |
| 2026-12-08 | Use React + TypeScript, Java Spring Boot and PostgreSQL. | Matches the agreed project technology stack. | Agreed in project brief |
| 2026-12-08 | Protect `main` through pull requests and peer review. | Keeps the integrated branch reviewable and stable. | Proposed – enable in GitHub settings |
| 2026-12-08 | Exclude live GPS, route optimisation, fuel accounting and advanced maintenance from version one. | Keeps the project within a moderate student-project scope. | Proposed – team confirmation needed |

## Decision record template

For a new decision, add a row with:

- Date
- Decision
- Reason and alternatives considered
- Affected modules or team members
- Status (proposed, agreed, superseded)
