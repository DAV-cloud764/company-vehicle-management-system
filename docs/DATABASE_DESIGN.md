
# Database Design

## 1. Introduction

This document describes the database structure of the Company Vehicle Booking and Trip Management System.

The system will use PostgreSQL to store and manage information about users, departments, vehicles, drivers, booking requests, approvals, vehicle allocations and trips.

The database will initially contain nine main tables.

## 2. Database Tables

The following tables will be implemented:

| No. | Table | Description |
|---|---|---|
| 1 | roles | Stores the roles available in the system. |
| 2 | departments | Stores organization departments. |
| 3 | users | Stores information about system users. |
| 4 | vehicles | Stores company vehicle information. |
| 5 | drivers | Stores registered company drivers. |
| 6 | booking_requests | Stores employee vehicle booking requests. |
| 7 | booking_approvals | Stores manager approval decisions. |
| 8 | vehicle_allocations | Stores assigned vehicles and drivers. |
| 9 | trips | Stores actual trip and mileage records. |

## 3. Table Structures

### 3.1 Roles Table

Table name: `roles`

Stores the different roles available in the application.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| name | VARCHAR(50) | NOT NULL, UNIQUE |
| description | VARCHAR(255) | Optional |

The system will initially support four roles:

- ADMIN
- EMPLOYEE
- DEPARTMENT_MANAGER
- FLEET_OFFICER

### 3.2 Departments Table

Table name: `departments`

Stores the departments within an organization.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| name | VARCHAR(100) | NOT NULL, UNIQUE |
| description | TEXT | Optional |
| created_at | TIMESTAMPTZ | NOT NULL |

### 3.3 Users Table

Table name: `users`

Stores information about employees and system administrators.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| full_name | VARCHAR(150) | NOT NULL |
| email | VARCHAR(150) | NOT NULL, UNIQUE |
| password_hash | VARCHAR(255) | NOT NULL |
| role_id | BIGINT | Foreign Key |
| department_id | BIGINT | Foreign Key, Nullable |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

Each user must have one assigned role and may belong to a department.

Passwords will be stored as secure password hashes, never as plain text.

### 3.4 Vehicles Table

Table name: `vehicles`

Stores information about company vehicles.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| registration_number | VARCHAR(30) | NOT NULL, UNIQUE |
| make | VARCHAR(100) | NOT NULL |
| model | VARCHAR(100) | NOT NULL |
| vehicle_type | VARCHAR(50) | NOT NULL |
| seating_capacity | INTEGER | NOT NULL |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

The active status indicates whether a vehicle is eligible for allocation. Actual availability will depend on existing bookings and allocations.

### 3.5 Drivers Table

Table name: `drivers`

Stores information about registered company drivers.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| full_name | VARCHAR(150) | NOT NULL |
| license_number | VARCHAR(50) | NOT NULL, UNIQUE |
| phone_number | VARCHAR(30) | NOT NULL |
| license_expiry_date | DATE | NOT NULL |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

Drivers will not require login accounts in the first version of the system.

### 3.6 Booking Requests Table

Table name: `booking_requests`

Stores vehicle booking requests submitted by employees.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| requester_id | BIGINT | Foreign Key |
| destination | VARCHAR(200) | NOT NULL |
| purpose | TEXT | NOT NULL |
| requested_start_at | TIMESTAMPTZ | NOT NULL |
| expected_return_at | TIMESTAMPTZ | NOT NULL |
| status | VARCHAR(30) | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

Possible booking statuses:

- PENDING
- APPROVED
- REJECTED
- CANCELLED

The expected return time must be later than the requested departure time.

### 3.7 Booking Approvals Table

Table name: `booking_approvals`

Stores decisions made by department managers.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| booking_request_id | BIGINT | Foreign Key, UNIQUE |
| manager_id | BIGINT | Foreign Key |
| decision | VARCHAR(20) | NOT NULL |
| reason | TEXT | Optional |
| decided_at | TIMESTAMPTZ | NOT NULL |

Possible decisions:

- APPROVED
- REJECTED

A rejected request must include a reason.

Each booking request can have at most one final approval decision in the first version.

### 3.8 Vehicle Allocations Table

Table name: `vehicle_allocations`

Stores the assignment of vehicles and drivers to approved booking requests.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| booking_request_id | BIGINT | Foreign Key, UNIQUE |
| vehicle_id | BIGINT | Foreign Key |
| driver_id | BIGINT | Foreign Key |
| allocated_by | BIGINT | Foreign Key |
| allocated_at | TIMESTAMPTZ | NOT NULL |

Only approved booking requests can receive vehicle allocations.

The system must check that the assigned vehicle and driver are available for the requested travel period.

### 3.9 Trips Table

Table name: `trips`

Stores information about actual journeys made by company vehicles.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key |
| allocation_id | BIGINT | Foreign Key, UNIQUE |
| actual_departure_at | TIMESTAMPTZ | NOT NULL |
| actual_return_at | TIMESTAMPTZ | Nullable |
| starting_odometer | NUMERIC(10,1) | NOT NULL |
| ending_odometer | NUMERIC(10,1) | Nullable |
| recorded_by | BIGINT | Foreign Key |
| status | VARCHAR(30) | NOT NULL |

Possible trip statuses:

- IN_PROGRESS
- COMPLETED

When a trip is completed, the actual return time and ending odometer must be recorded.

## 4. Primary Keys and Foreign Keys

Primary keys uniquely identify records in each table.

Foreign keys establish relationships between related tables.

The following foreign key relationships will be implemented:

| Table | Foreign Key | References |
|---|---|---|
| users | role_id | roles(id) |
| users | department_id | departments(id) |
| booking_requests | requester_id | users(id) |
| booking_approvals | booking_request_id | booking_requests(id) |
| booking_approvals | manager_id | users(id) |
| vehicle_allocations | booking_request_id | booking_requests(id) |
| vehicle_allocations | vehicle_id | vehicles(id) |
| vehicle_allocations | driver_id | drivers(id) |
| vehicle_allocations | allocated_by | users(id) |
| trips | allocation_id | vehicle_allocations(id) |
| trips | recorded_by | users(id) |

## 5. Database Constraints and Business Rules

The following rules will be implemented to maintain data accuracy and consistency:

1. User email addresses must be unique.
2. Vehicle registration numbers must be unique.
3. Driver licence numbers must be unique.
4. Booking return time must be later than departure time.
5. Only approved requests can receive vehicle allocations.
6. A vehicle cannot be allocated to overlapping trips.
7. A driver cannot be assigned to overlapping trips.
8. Inactive vehicles and drivers cannot receive new allocations.
9. A driver must have a valid driving licence.
10. Ending mileage cannot be lower than starting mileage.
11. A completed trip must have return information and ending mileage.
12. Only authorized users can approve requests and allocate vehicles.

## 6. Distance Calculation

The system will calculate the distance travelled using the vehicle's odometer readings.

Formula:

Distance Travelled = Ending Odometer - Starting Odometer

Example:

Starting Odometer = 125,000 km

Ending Odometer = 125,180 km

Distance Travelled = 180 km

Distance will be calculated from the two odometer readings rather than stored as a separate database value.

## 7. Data Integrity and Security

The database will use primary keys, foreign keys, unique constraints and validation rules to maintain data consistency.

Important records such as completed trips and booking history should not be permanently deleted during normal application operations.

Inactive users, vehicles and drivers will be retained for historical records.

All important database operations, such as approval and vehicle allocation, should be handled using backend transactions.

## 8. Database Implementation

The database will be implemented using PostgreSQL.

Java Spring Boot will communicate with the database through Spring Data JPA and Hibernate.

Database schema changes will be managed through version-controlled migration scripts.

The database will support the main application functions, including:

- User and role management.
- Department management.
- Vehicle and driver registration.
- Vehicle booking and approval.
- Vehicle allocation.
- Trip recording and mileage calculation.
- Vehicle usage and trip reports.

## 9. Scope Limitations

The first version of the system will focus on vehicle booking, approval, allocation and trip management.

Advanced features such as live GPS tracking, route optimization, fuel accounting and advanced vehicle maintenance management are outside the current project scope.
