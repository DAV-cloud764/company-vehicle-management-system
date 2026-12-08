# API Documentation

API endpoints are not implemented yet. This file will be updated as the backend team agrees and builds the REST API.

## Initial endpoint groups (proposed)

| Area | Proposed base path | Purpose |
|---|---|---|
| Authentication | `/api/v1/auth` | Sign in and identity-related operations |
| Users | `/api/v1/users` | User administration |
| Vehicles | `/api/v1/vehicles` | Vehicle records and availability |
| Bookings | `/api/v1/bookings` | Submit and view booking requests |
| Approvals | `/api/v1/bookings/{id}/approval` | Approve or reject a request |
| Allocations | `/api/v1/allocations` | Assign vehicle and driver |
| Trips | `/api/v1/trips` | Record departure, return and mileage |
| Reports | `/api/v1/reports` | Booking and vehicle-use summaries |

These paths are proposals only. Do not build frontend integrations against them until request/response contracts are agreed and recorded here.
