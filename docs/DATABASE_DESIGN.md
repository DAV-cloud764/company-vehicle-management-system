# Initial Database Design

This is a conceptual starting point, not the final SQL schema. The team must review it before implementation.

## Proposed entities

| Entity | Purpose | Example attributes |
|---|---|---|
| `users` | People who sign in to the system | id, full_name, email, password_hash, department_id, role_id, active |
| `roles` | Access roles | id, name |
| `departments` | Organizational departments | id, name |
| `vehicles` | Company vehicle records | id, registration_number, make, model, vehicle_type, seating_capacity, active |
| `booking_requests` | Employee requests for a vehicle | id, requester_id, destination, purpose, requested_start, expected_return, status, created_at |
| `booking_approvals` | Manager decisions | id, booking_request_id, manager_id, decision, reason, decided_at |
| `vehicle_allocations` | Vehicle and driver assigned to an approved request | id, booking_request_id, vehicle_id, driver_id, allocated_by, allocated_at |
| `trips` | Actual use of an allocated vehicle | id, allocation_id, actual_departure, actual_return, starting_odometer, ending_odometer, distance_km, status |

## Main relationships

- One role can be assigned to many users.
- One department can contain many users.
- One user can submit many booking requests.
- One booking request can have approval history.
- One approved booking request can have one active vehicle allocation.
- One vehicle can have many allocations over time, but allocations must not overlap.
- One allocation can have one trip record.

## Design notes

- Use primary keys and foreign keys to protect relationships.
- Use unique constraints for user email and vehicle registration number.
- Store passwords only as secure password hashes.
- Store timestamps consistently; agree on the application/database timezone convention before implementation.
- Validate odometer readings and allocation time conflicts in backend business logic, with database safeguards where practical.
- Reports should initially be derived from stored booking and trip records; a separate reporting table is not required.

The detailed ER diagram and SQL migration files will be added after the team reviews this proposal.
