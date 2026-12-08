# Initial Requirements

This document describes the first-release requirements. It can be refined through GitHub issues as the team reviews the scope.

## Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | Users can sign in and access functions permitted by their role. |
| FR-02 | The fleet officer can create, view, update and deactivate vehicle records. |
| FR-03 | Employees can submit vehicle booking requests with destination, purpose and requested travel dates/times. |
| FR-04 | Employees can view the status and history of their own requests. |
| FR-05 | Department managers can approve or reject requests within their responsibility. |
| FR-06 | The fleet officer can allocate an available vehicle and a driver to an approved request. |
| FR-07 | The system prevents overlapping allocations for the same vehicle. |
| FR-08 | The fleet officer can record actual departure and return times and odometer readings. |
| FR-09 | The system calculates distance travelled from the ending and starting odometer readings. |
| FR-10 | Authorized users can view booking and trip history and generate basic reports. |

## Non-functional requirements

- The interface should work on common desktop and mobile screen sizes.
- The system should validate data on both the frontend and backend.
- Access to protected functions must be enforced by the backend, not only hidden in the interface.
- Passwords must not be stored as plain text.
- Database changes must be managed consistently and documented.
- Errors should be returned in a consistent and understandable format.
- The application should be testable from a clean checkout using documented setup instructions.

## Important business rules

1. A booking request must have a valid start and expected return time; the return must be later than the start.
2. Only an approved request can be allocated.
3. A vehicle must not have two allocations whose time periods overlap.
4. A trip cannot be completed with an ending odometer reading lower than its starting reading.
5. Distance travelled is `ending odometer - starting odometer`.
6. Only authorized roles may approve requests, allocate vehicles or record trip completion.
7. A rejected request must retain the decision and reason for audit/history purposes.

## Out of scope

Live GPS tracking, route optimisation, fuel accounting and advanced maintenance management are excluded from the first release.
