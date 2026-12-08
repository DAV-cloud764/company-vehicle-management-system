# Team Structure and Responsibilities

The project has eight members. Names below are the team's current labels; replace them with each member's preferred name and GitHub username when confirmed.

> Role allocation is a working proposal. Dev-A is listed as project lead for now; change this entry if the project leader uses a different member label.

| Member | Proposed role | Main responsibilities |
|---|---|---|
| Dev-A | Project Lead and Integration Coordinator | Coordinate tasks and milestones; maintain project standards; review and integrate pull requests; coordinate frontend/backend contracts; maintain project overview and decisions. |
| Dev-B | Frontend Lead | Establish React/TypeScript conventions; build shared layout, navigation and dashboard; coordinate frontend integration and review frontend pull requests. |
| Dev-C | Frontend Developer | Build vehicle management and vehicle booking pages; connect these pages to approved API contracts; add form validation and frontend tests. |
| Dev-D | Frontend Developer | Build booking approval, vehicle allocation, trip recording and reports pages; connect pages to APIs; add frontend tests. |
| Dev-E | Backend Developer – Identity and Access | Implement authentication, user management, roles and authorization; add backend tests and document security behaviour. |
| Dev-F | Backend Developer – Vehicles and Bookings | Implement vehicle and booking domain logic, REST endpoints, validation and tests. |
| Dev-G | Backend Developer – Approval, Allocation and Trips | Implement approval, vehicle/driver allocation and trip/mileage operations; add overlap and trip validation tests. |
| Dev-H | Database, QA and CI Coordinator | Coordinate PostgreSQL schema and migrations; establish test data and test strategy; maintain CI workflow with the team; verify end-to-end integration. |

## Shared responsibilities

- Every member writes tests for the behaviour they implement.
- Every member updates their weekly activity log.
- Every member works through a task or issue and a feature branch.
- Every member submits code through a pull request and participates in peer review.
- Frontend and backend members agree on API request/response formats before integration.
- Database changes must be reviewed by the backend developers and database coordinator.

## Communication and coordination

- Hold one short weekly technical meeting.
- Each member reports completed work, next work and blockers.
- Record shared technical decisions in `docs/DECISIONS.md`.
- Report blockers early rather than waiting until the end of a milestone.

## Updating this document

When names, GitHub usernames or responsibilities are confirmed, update this file through a pull request. Do not place passwords, personal phone numbers or other private information in this document.
