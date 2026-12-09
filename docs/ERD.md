
# Entity Relationship Diagram (ERD)

## 1. Introduction

This document describes the database structure of the Company Vehicle Booking and Trip Management System.

The database will use PostgreSQL to store and manage information about users, departments, vehicles, drivers, booking requests, approvals, vehicle allocations and trips.

The system will initially contain nine main database tables.

## 2. Database Entities

The system consists of the following entities:

| No. | Entity | Description |
|---|---|---|
| 1 | roles | Stores the roles available in the system. |
| 2 | departments | Stores organization departments. |
| 3 | users | Stores system user information. |
| 4 | vehicles | Stores company vehicle information. |
| 5 | drivers | Stores registered company drivers. |
| 6 | booking_requests | Stores employee vehicle booking requests. |
| 7 | booking_approvals | Stores manager approval decisions. |
| 8 | vehicle_allocations | Stores assigned vehicles and drivers. |
| 9 | trips | Stores actual trip and mileage records. |

## 3. Entity Relationship Diagram

The following diagram illustrates the relationships between the nine database entities.

```mermaid
erDiagram

    ROLES ||--o{ USERS : assigns
    DEPARTMENTS o|--o{ USERS : contains

    USERS ||--o{ BOOKING_REQUESTS : submits

    BOOKING_REQUESTS ||--o| BOOKING_APPROVALS : receives
    USERS ||--o{ BOOKING_APPROVALS : decides

    BOOKING_REQUESTS ||--o| VEHICLE_ALLOCATIONS : allocated_as

    VEHICLES ||--o{ VEHICLE_ALLOCATIONS : assigned_to
    DRIVERS ||--o{ VEHICLE_ALLOCATIONS : assigned_to
    USERS ||--o{ VEHICLE_ALLOCATIONS : allocates

    VEHICLE_ALLOCATIONS ||--o| TRIPS : produces
    USERS ||--o{ TRIPS : records

    ROLES {
        bigint id PK
        varchar name UK
        varchar description
    }

    DEPARTMENTS {
        bigint id PK
        varchar name UK
        text description
        timestamptz created_at
    }

    USERS {
        bigint id PK
        varchar full_name
        varchar email UK
        varchar password_hash
        bigint role_id FK
        bigint department_id FK
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    VEHICLES {
        bigint id PK
        varchar registration_number UK
        varchar make
        varchar model
        varchar vehicle_type
        integer seating_capacity
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    DRIVERS {
        bigint id PK
        varchar full_name
        varchar license_number UK
        varchar phone_number
        date license_expiry_date
        boolean is_active
    }

    BOOKING_REQUESTS {
        bigint id PK
        bigint requester_id FK
        varchar destination
        text purpose
        timestamptz requested_start_at
        timestamptz expected_return_at
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    BOOKING_APPROVALS {
        bigint id PK
        bigint booking_request_id FK, UK
        bigint manager_id FK
        varchar decision
        text reason
        timestamptz decided_at
    }

    VEHICLE_ALLOCATIONS {
        bigint id PK
        bigint booking_request_id FK, UK
        bigint vehicle_id FK
        bigint driver_id FK
        bigint allocated_by FK
        timestamptz allocated_at
    }

    TRIPS {
        bigint id PK
        bigint allocation_id FK, UK
        timestamptz actual_departure_at
        timestamptz actual_return_at
        numeric starting_odometer
        numeric ending_odometer
        bigint recorded_by FK
        varchar status
    }
```

## 4. Relationship Descriptions

### 4.1 User Management Relationships

- One role can be assigned to many users.
- One department can contain many users.
- A user belongs to one role and may belong to one department.

### 4.2 Booking Relationships

- One employee can submit many booking requests.
- One booking request can have zero or one final approval decision.
- One manager can approve or reject many booking requests.

### 4.3 Vehicle Allocation Relationships

- One approved booking request can have at most one vehicle allocation.
- One vehicle can be allocated to many requests over time.
- One driver can be assigned to many trips over time.
- One fleet officer can create many vehicle allocations.

### 4.4 Trip Relationships

- One vehicle allocation can have zero or one trip record.
- One fleet officer can record many trips.

## 5. Important Database Rules

The following rules will be enforced when implementing the database and backend:

1. Every user must have an assigned role.
2. User email addresses must be unique.
3. Vehicle registration numbers must be unique.
4. Driver licence numbers must be unique.
5. Booking return time must be later than the requested departure time.
6. Only approved booking requests can be allocated.
7. A vehicle cannot be allocated to overlapping trips.
8. A driver cannot be assigned to overlapping trips.
9. Ending mileage cannot be lower than starting mileage.
10. A completed trip must have return information and ending mileage.

## 6. Distance Calculation

The system will calculate the distance travelled using the vehicle's odometer readings.

Distance = Ending Odometer - Starting Odometer

Example:

Starting Odometer = 125,000 km

Ending Odometer = 125,180 km

Distance Travelled = 180 km

## 7. Scope

The ERD represents the initial database design for the first release of the system.

Advanced features such as GPS tracking, fuel management and vehicle maintenance scheduling are not included in this database design.

The detailed database attributes, constraints and PostgreSQL data types are documented in [DATABASE_DESIGN.md](DATABASE_DESIGN.md).
