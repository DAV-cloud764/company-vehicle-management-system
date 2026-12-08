# Company Vehicle Booking and Trip Management System

A web-based system for managing company vehicle requests, approval, allocation and trip records. The project is developed by an eight-member student team using React, TypeScript, Java Spring Boot and PostgreSQL.

## Project scope

The first release focuses on:

- User authentication and role-based access
- Company vehicle registration and availability
- Employee vehicle booking requests
- Manager approval or rejection of booking requests
- Fleet-officer vehicle and driver allocation
- Trip departure, return and odometer recording
- Basic vehicle and trip reports

Live GPS tracking, route optimisation, fuel accounting and advanced maintenance management are outside the initial scope.

## Repository layout

```text
frontend/       React + TypeScript application
backend/        Java + Spring Boot REST API
 docs/          Project and technical documentation
activity-logs/  Individual member weekly activity logs
.github/        Pull request templates, issue templates and CI workflows
```

## Team onboarding

1. Read [docs/PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md).
2. Check role ownership in [docs/TEAM.md](docs/TEAM.md).
3. Read [CONTRIBUTING.md](CONTRIBUTING.md) before making code changes.
4. Read [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md) and [docs/DATABASE_DESIGN.md](docs/DATABASE_DESIGN.md).
5. Create a feature branch for each assigned task and submit a pull request to `main`.
6. Update your personal activity log each week.

## Development status

**Stage:** Repository and team-documentation setup.

The frontend and backend application scaffolds, database configuration and CI workflows will be added after the team agrees on this foundation. Until then, `frontend/` and `backend/` contain placeholder files only.

## Proposed technology stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript |
| Backend | Java + Spring Boot |
| Database | PostgreSQL |
| Version control | Git + GitHub |
| CI | GitHub Actions |

## Local setup

Application-specific setup instructions will be added in `frontend/README.md` and `backend/README.md` after the applications are initialized.
