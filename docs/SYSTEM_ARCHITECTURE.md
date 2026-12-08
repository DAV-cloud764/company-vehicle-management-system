# System Architecture

## Overview

The application will use a three-layer architecture:

```text
User's browser
      |
      v
React + TypeScript frontend
      |
      | HTTPS / JSON REST API
      v
Java Spring Boot backend
      |
      | SQL / JPA
      v
PostgreSQL database
```

## Frontend

The React + TypeScript application is responsible for pages, forms, navigation, client-side validation and calling backend REST endpoints. It must not be treated as the security boundary; the backend enforces permissions.

## Backend

Spring Boot provides REST endpoints, application/business rules, authentication and authorization, validation, and database access. Keep business rules in the service layer rather than relying on the frontend.

## Database

PostgreSQL stores users, roles, vehicles, booking requests, approvals, allocations and trip records. Database schema changes should be version-controlled through migration scripts.

## API conventions (initial proposal)

- Use `/api/v1/` as the base path for application endpoints.
- Exchange JSON for request and response bodies.
- Use appropriate HTTP methods: `GET`, `POST`, `PUT` or `PATCH`, and `DELETE` where deletion is permitted.
- Return clear validation and authorization errors.
- Do not expose passwords or sensitive authentication data in API responses.

## Integration rule

Before a frontend page is connected to an endpoint, the frontend and backend owners must agree on the endpoint, fields, data types, status values and error response. Record significant changes in `docs/DECISIONS.md` and update `docs/API_DOCUMENTATION.md` when it is created.
