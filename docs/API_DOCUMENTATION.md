# REST API Documentation

## 1. Introduction

This document defines the REST API contracts for the Company Vehicle Booking and Trip Management System.

The API enables the React frontend to communicate with the Java Spring Boot backend and access information stored in PostgreSQL.

The API follows REST architectural principles and uses JSON for data exchange.

This document defines the API endpoints, request structures, response structures, authorization requirements, validation rules and expected system behaviour.

## 2. API Standards

| Specification | Technology / Standard |
|---|---|
| API Architecture | REST |
| API Version | v1 |
| Base Path | `/api/v1` |
| Data Format | JSON |
| Authentication | JWT Bearer Token |
| Backend | Java Spring Boot |
| Database | PostgreSQL |
| Request Fields | camelCase |
| Database Identifiers | BIGINT |
| Timestamp Format | ISO 8601 with timezone information |

## 3. Authentication and Authorization

The system uses JSON Web Token (JWT) authentication.

Users must provide a valid access token when accessing protected endpoints.

**HTTP Header:**

```http
Authorization: Bearer <access_token>
```

The backend verifies the authenticated user's identity and role before allowing access to protected resources.

### 3.1 Supported Roles

| Role | Description |
|---|---|
| ADMIN | Manages users, departments and overall system operations. |
| EMPLOYEE | Submits and monitors personal vehicle booking requests. |
| DEPARTMENT_MANAGER | Reviews and decides on booking requests from their department. |
| FLEET_OFFICER | Manages vehicles, drivers, allocations and trip records. |

The backend enforces role-based access control (RBAC). The frontend must not be treated as the security boundary.

### 3.2 General Authorization Rules

- ADMIN has organization-wide administrative access.
- EMPLOYEE can submit and view their own booking requests.
- DEPARTMENT_MANAGER can view and approve booking requests belonging to their department.
- FLEET_OFFICER manages fleet operations across the organization.
- Users cannot access records outside their authorized scope.

## 4. Request and Response Standards

- All request and response bodies use JSON.
- JSON properties use camelCase.
- Database identifiers use BIGINT values.
- Dates and timestamps use ISO 8601 format with timezone information.
- Passwords and password hashes must never be included in API responses.
- The backend must validate incoming data before processing requests.
- The backend determines the identity of the authenticated user from the JWT, rather than trusting a user ID supplied by the frontend.
- Server-generated timestamps should be assigned by the backend.

## 5. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information. |
| POST | Create a new record or submit an action. |
| PUT | Update a complete resource. |
| PATCH | Update selected fields or perform a defined state transition. |
| DELETE | Delete a resource only where deletion is explicitly permitted. |

Historical bookings, allocations and trips will be retained rather than permanently deleted.

Users, vehicles and drivers will be deactivated instead of permanently deleted.

## 6. Standard HTTP Status Codes

| Code | Description |
|---|---|
| 200 | Request completed successfully. |
| 201 | Resource successfully created. |
| 204 | Operation completed without a response body. |
| 400 | Invalid request or validation error. |
| 401 | Authentication required or invalid token. |
| 403 | User does not have permission. |
| 404 | Requested resource not found. |
| 409 | Business rule conflict. |
| 500 | Internal server error. |

## 7. Standard Error Response

The API returns consistent error information.

**Example:**

```json
{
  "timestamp": "2026-12-09T08:30:00Z",
  "status": 400,
  "code": "VALIDATION_ERROR",
  "message": "Request validation failed.",
  "path": "/api/v1/bookings",
  "fieldErrors": [
    {
      "field": "expectedReturnAt",
      "message": "Expected return must be later than departure."
    }
  ]
}
```

The `fieldErrors` property may be empty or omitted when an error is not related to a specific input field.

Common error codes include:

| Error Code | Description |
|---|---|
| VALIDATION_ERROR | Submitted data failed validation. |
| INVALID_CREDENTIALS | Email or password is incorrect. |
| ACCOUNT_INACTIVE | User account is inactive. |
| ACCESS_DENIED | User does not have permission. |
| RESOURCE_NOT_FOUND | Requested record does not exist. |
| DUPLICATE_RESOURCE | A unique value already exists. |
| BOOKING_CONFLICT | Booking conflicts with an existing operation. |
| VEHICLE_UNAVAILABLE | Selected vehicle is unavailable. |
| DRIVER_UNAVAILABLE | Selected driver is unavailable. |
| INVALID_STATE_TRANSITION | Requested operation is not allowed for the current status. |

## 8. Pagination

Endpoints returning large collections support pagination.

### Query Parameters

| Parameter | Description |
|---|---|
| page | Page number, starting from 0. |
| size | Number of records per page. |
| search | Optional search term where supported. |

**Example Request:**

```http
GET /api/v1/vehicles?page=0&size=20
```

**Example Response:**

```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 45,
  "totalPages": 3
}
```

The backend should apply a reasonable maximum page size to prevent excessively large requests.

## 9. API Endpoint Groups

| Module | Base Endpoint | Description |
|---|---|---|
| Authentication | `/api/v1/auth` | User authentication. |
| Users | `/api/v1/users` | User management. |
| Departments | `/api/v1/departments` | Department management. |
| Vehicles | `/api/v1/vehicles` | Vehicle management. |
| Drivers | `/api/v1/drivers` | Driver management. |
| Bookings | `/api/v1/bookings` | Vehicle booking requests. |
| Approvals | `/api/v1/bookings/{id}/approval` | Booking decisions. |
| Allocations | `/api/v1/allocations` | Vehicle and driver allocation. |
| Trips | `/api/v1/trips` | Trip and mileage records. |
| Dashboard | `/api/v1/dashboard` | Role-specific dashboard information. |
| Reports | `/api/v1/reports` | System reports. |

## 10. Security Requirements

- Only authenticated users can access protected endpoints.
- The backend must validate user roles and permissions.
- Passwords must be securely hashed before storage.
- Passwords, access tokens and sensitive credentials must not be returned in API responses or committed to GitHub.
- The backend must verify ownership and department access where applicable.
- Sensitive operations must use appropriate validation and database transactions.
- Authentication failures must not reveal whether a particular email address exists.
- The backend must validate all client-supplied identifiers against the authenticated user's permissions.
- Frontend route protection does not replace backend authorization.

---

## 11. Authentication API Contracts

Authentication allows registered users to securely access the system.

Only users created by an administrator can log in. Public self-registration is not supported in version 1.

### 11.1 Login

**Endpoint**

```http
POST /api/v1/auth/login
```

**Access:** Public.

**Request Body**

```json
{
  "email": "employee@company.com",
  "password": "SecurePassword123"
}
```

**Successful Response — 200 OK**

```json
{
  "accessToken": "<jwt_access_token>",
  "tokenType": "Bearer",
  "expiresInSeconds": 1800,
  "user": {
    "id": 15,
    "fullName": "John Peter",
    "email": "employee@company.com",
    "role": "EMPLOYEE",
    "department": {
      "id": 2,
      "name": "Information Technology"
    }
  }
}
```

**Business Rules**

- Email and password must be supplied.
- The backend verifies the password against the stored password hash.
- Inactive accounts cannot authenticate.
- The backend returns an access token after successful authentication.
- Passwords must never be returned.

### 11.2 Get Current User

**Endpoint**

```http
GET /api/v1/auth/me
```

**Access:** All authenticated users.

Returns information about the currently authenticated user.

**Successful Response — 200 OK**

```json
{
  "id": 15,
  "fullName": "John Peter",
  "email": "employee@company.com",
  "role": "EMPLOYEE",
  "department": {
    "id": 2,
    "name": "Information Technology"
  }
}
```

**Business Rules**

- The user is identified using the JWT.
- The frontend must not supply another user's ID to identify the current user.

### 11.3 Logout

For version 1, logout is handled by the frontend by discarding the stored access token.

There is no server-side token revocation endpoint in the initial API contract. A discarded token remains valid until it expires.

---

## 12. User Management API Contracts

User management allows administrators to create, retrieve, update and deactivate system users.

**Access:** ADMIN only.

### 12.1 Create User

**Endpoint**

```http
POST /api/v1/users
```

**Request Body**

```json
{
  "fullName": "Jane Michael",
  "email": "jane@company.com",
  "initialPassword": "TemporaryPassword123",
  "role": "EMPLOYEE",
  "departmentId": 2
}
```

**Successful Response — 201 Created**

```json
{
  "id": 21,
  "fullName": "Jane Michael",
  "email": "jane@company.com",
  "role": "EMPLOYEE",
  "department": {
    "id": 2,
    "name": "Information Technology"
  },
  "isActive": true,
  "createdAt": "2026-12-09T08:30:00Z"
}
```

**Business Rules**

- Email must be unique.
- Password must be securely hashed before storage.
- The supplied role must be one of the supported system roles.
- The department must exist when a department is supplied.
- The response must not contain the initial password or password hash.

### 12.2 Get All Users

**Endpoint**

```http
GET /api/v1/users?page=0&size=20&search=jane&role=EMPLOYEE&departmentId=2&active=true
```

**Access:** ADMIN only.

Supported filters:

| Parameter | Description |
|---|---|
| page | Page number. |
| size | Number of records per page. |
| search | Search by name or email. |
| role | Filter by user role. |
| departmentId | Filter by department. |
| active | Filter by account status. |

Returns a paginated list of users.

### 12.3 Get User by ID

**Endpoint**

```http
GET /api/v1/users/{id}
```

**Access:** ADMIN only.

Returns the details of a specific user.

### 12.4 Update User

**Endpoint**

```http
PUT /api/v1/users/{id}
```

**Access:** ADMIN only.

**Request Body**

```json
{
  "fullName": "Jane Michael",
  "email": "jane.michael@company.com",
  "role": "EMPLOYEE",
  "departmentId": 2
}
```

Updates the user's general information.

### 12.5 Activate or Deactivate User

**Endpoint**

```http
PATCH /api/v1/users/{id}/status
```

**Request Body**

```json
{
  "isActive": false
}
```

**Access:** ADMIN only.

Deactivated users cannot authenticate.

User records are retained in the database rather than permanently deleted.

---

## 13. Department Management API Contracts

Department management allows administrators to create, retrieve and update departments.

**Access:** ADMIN only.

### 13.1 Create Department

**Endpoint**

```http
POST /api/v1/departments
```

**Request Body**

```json
{
  "name": "Information Technology",
  "description": "Responsible for the company's IT operations."
}
```

**Successful Response — 201 Created**

```json
{
  "id": 2,
  "name": "Information Technology",
  "description": "Responsible for the company's IT operations.",
  "createdAt": "2026-12-09T08:30:00Z"
}
```

**Business Rules**

- Department name must be unique.
- Department name is required.
- A department referenced by users must not be permanently deleted.

### 13.2 Get All Departments

**Endpoint**

```http
GET /api/v1/departments?page=0&size=20
```

Returns a paginated list of departments.

### 13.3 Get Department by ID

**Endpoint**

```http
GET /api/v1/departments/{id}
```

Returns information about a specific department.

### 13.4 Update Department

**Endpoint**

```http
PUT /api/v1/departments/{id}
```

**Request Body**

```json
{
  "name": "Information Technology",
  "description": "Manages IT infrastructure and systems."
}
```

Updates department information.

---

## 14. Vehicle Management API Contracts

Vehicle management allows Fleet Officers to register and manage company vehicles.

**Access:** FLEET_OFFICER only.

### 14.1 Register Vehicle

**Endpoint**

```http
POST /api/v1/vehicles
```

**Request Body**

```json
{
  "registrationNumber": "T123 ABC",
  "make": "Toyota",
  "model": "Land Cruiser",
  "vehicleType": "SUV",
  "seatingCapacity": 7
}
```

**Successful Response — 201 Created**

```json
{
  "id": 10,
  "registrationNumber": "T123 ABC",
  "make": "Toyota",
  "model": "Land Cruiser",
  "vehicleType": "SUV",
  "seatingCapacity": 7,
  "isActive": true,
  "createdAt": "2026-12-09T08:30:00Z"
}
```

**Business Rules**

- Registration number must be unique.
- Seating capacity must be greater than zero.
- Newly registered vehicles are active by default.
- A vehicle must be active before it can be allocated.

### 14.2 Get All Vehicles

**Endpoint**

```http
GET /api/v1/vehicles?page=0&size=20&search=Toyota&vehicleType=SUV&active=true
```

Supported filters:

| Parameter | Description |
|---|---|
| page | Page number. |
| size | Number of records per page. |
| search | Search by registration number, make or model. |
| vehicleType | Filter by vehicle type. |
| active | Filter by activation status. |

### 14.3 Get Vehicle by ID

**Endpoint**

```http
GET /api/v1/vehicles/{id}
```

Returns a vehicle's details.

### 14.4 Update Vehicle

**Endpoint**

```http
PUT /api/v1/vehicles/{id}
```

**Request Body**

```json
{
  "registrationNumber": "T123 ABC",
  "make": "Toyota",
  "model": "Land Cruiser Prado",
  "vehicleType": "SUV",
  "seatingCapacity": 7
}
```

Updates vehicle information.

### 14.5 Activate or Deactivate Vehicle

**Endpoint**

```http
PATCH /api/v1/vehicles/{id}/status
```

**Request Body**

```json
{
  "isActive": false
}
```

Deactivated vehicles cannot receive new allocations.

Existing historical allocation and trip records are retained.

**Important:** An active vehicle is not automatically available for every booking period. Availability must be checked against existing allocations and trips.

---

## 15. Driver Management API Contracts

Driver management allows Fleet Officers to register and manage drivers who operate company vehicles.

Drivers do not have separate login accounts in version 1.

**Access:** FLEET_OFFICER only.

### 15.1 Register Driver

**Endpoint**

```http
POST /api/v1/drivers
```

**Request Body**

```json
{
  "fullName": "Peter Joseph",
  "licenseNumber": "DL123456",
  "phoneNumber": "+255712345678",
  "licenseExpiryDate": "2027-12-31"
}
```

**Successful Response — 201 Created**

```json
{
  "id": 5,
  "fullName": "Peter Joseph",
  "licenseNumber": "DL123456",
  "phoneNumber": "+255712345678",
  "licenseExpiryDate": "2027-12-31",
  "isActive": true,
  "createdAt": "2026-12-09T08:30:00Z"
}
```

**Business Rules**

- Licence number must be unique.
- Required driver information must be provided.
- A driver's licence must be valid at the planned departure time before allocation.
- Inactive drivers cannot receive new allocations.

### 15.2 Get All Drivers

**Endpoint**

```http
GET /api/v1/drivers?page=0&size=20&search=Peter&active=true
```

Supported filters:

| Parameter | Description |
|---|---|
| page | Page number. |
| size | Number of records per page. |
| search | Search by driver name, licence number or phone number. |
| active | Filter by activation status. |

### 15.3 Get Driver by ID

**Endpoint**

```http
GET /api/v1/drivers/{id}
```

Returns a driver's details.

### 15.4 Update Driver

**Endpoint**

```http
PUT /api/v1/drivers/{id}
```

**Request Body**

```json
{
  "fullName": "Peter Joseph",
  "licenseNumber": "DL123456",
  "phoneNumber": "+255712345678",
  "licenseExpiryDate": "2028-12-31"
}
```

Updates driver information.

### 15.5 Activate or Deactivate Driver

**Endpoint**

```http
PATCH /api/v1/drivers/{id}/status
```

**Request Body**

```json
{
  "isActive": false
}
```

Driver records are retained rather than permanently deleted.

---

## 16. Vehicle Booking API Contracts

The booking module allows employees to submit vehicle requests and monitor their booking status.

### 16.1 Create Booking Request

**Endpoint**

```http
POST /api/v1/bookings
```

**Access:** EMPLOYEE only.

**Request Body**

```json
{
  "destination": "Dodoma",
  "purpose": "Official company meeting",
  "requestedStartAt": "2026-12-15T07:00:00+03:00",
  "expectedReturnAt": "2026-12-15T18:00:00+03:00"
}
```

**Successful Response — 201 Created**

```json
{
  "id": 25,
  "requester": {
    "id": 15,
    "fullName": "John Peter"
  },
  "destination": "Dodoma",
  "purpose": "Official company meeting",
  "requestedStartAt": "2026-12-15T07:00:00+03:00",
  "expectedReturnAt": "2026-12-15T18:00:00+03:00",
  "status": "PENDING",
  "createdAt": "2026-12-09T08:30:00Z"
}
```

**Business Rules**

- The requester is identified from the authenticated user's JWT.
- The employee cannot submit a booking on behalf of another user.
- Destination and purpose are required.
- Expected return must be later than requested departure.
- New booking requests receive the `PENDING` status.
- Every booking belongs to the requester's department through their user record.

### 16.2 Get My Booking Requests

**Endpoint**

```http
GET /api/v1/bookings/mine?page=0&size=20
```

**Access:** EMPLOYEE only.

Returns booking requests submitted by the authenticated employee.

### 16.3 Get Booking by ID

**Endpoint**

```http
GET /api/v1/bookings/{id}
```

**Access:**

- ADMIN: organization-wide access.
- EMPLOYEE: their own booking requests.
- DEPARTMENT_MANAGER: booking requests from their department.
- FLEET_OFFICER: booking requests required for authorized fleet allocation operations.

Returns booking details and available approval/allocation information where applicable.

### 16.4 Cancel Booking Request

**Endpoint**

```http
PATCH /api/v1/bookings/{id}/cancel
```

**Access:** EMPLOYEE only, for their own request.

No request body is required.

**Successful Response — 200 OK**

```json
{
  "id": 25,
  "status": "CANCELLED"
}
```

**Business Rules**

- Only pending requests can be cancelled by the employee.
- Employees cannot cancel another employee's request.
- Approved and rejected requests cannot be cancelled through this endpoint.
- Cancelled requests remain in the database.

### 16.5 Get Pending Approval Requests

**Endpoint**

```http
GET /api/v1/bookings/pending-approvals?page=0&size=20
```

**Access:** DEPARTMENT_MANAGER only.

Returns pending booking requests belonging to the authenticated manager's department.

### 16.6 Get Approved Requests Ready for Allocation

**Endpoint**

```http
GET /api/v1/bookings/ready-for-allocation?page=0&size=20
```

**Access:** FLEET_OFFICER only.

Returns approved booking requests that have not yet been allocated.

---

## 17. Booking Approval API Contracts

The approval module allows Department Managers to approve or reject booking requests submitted by employees in their department.

### 17.1 Approve or Reject Booking

**Endpoint**

```http
POST /api/v1/bookings/{id}/approval
```

**Access:** DEPARTMENT_MANAGER only.

**Request Body — Approval**

```json
{
  "decision": "APPROVED",
  "reason": "The request is approved for official travel."
}
```

**Request Body — Rejection**

```json
{
  "decision": "REJECTED",
  "reason": "The requested vehicle is not justified for this activity."
}
```

**Successful Response — 201 Created**

```json
{
  "id": 12,
  "bookingRequestId": 25,
  "manager": {
    "id": 3,
    "fullName": "Department Manager"
  },
  "decision": "APPROVED",
  "reason": "The request is approved for official travel.",
  "decidedAt": "2026-12-09T09:00:00Z"
}
```

**Business Rules**

- A manager can only approve or reject requests from their own department.
- Only pending requests can receive a decision.
- The manager's identity is obtained from the authenticated JWT.
- A rejection must include a reason.
- Each booking request can have only one final approval decision in version 1.
- The booking status changes to `APPROVED` or `REJECTED` according to the decision.
- The approval record and booking status update must be performed within one database transaction.
- A rejected request cannot be reopened; the employee must submit a new request.

### Booking Status Values

| Status | Description |
|---|---|
| PENDING | Waiting for a manager's decision. |
| APPROVED | Approved and ready for allocation. |
| REJECTED | Rejected by the manager. |
| CANCELLED | Cancelled by the employee while pending. |

---

## 18. Vehicle Allocation API Contracts

The allocation module allows Fleet Officers to assign an approved booking request to an available vehicle and an eligible driver.

**Access:** FLEET_OFFICER only.

### 18.1 Check Allocation Availability

**Endpoint**

```http
GET /api/v1/allocations/availability?bookingRequestId=25
```

Returns the booking information and eligible vehicles and drivers for the requested booking period.

**Example Response — 200 OK**

```json
{
  "booking": {
    "id": 25,
    "destination": "Dodoma",
    "requestedStartAt": "2026-12-15T07:00:00+03:00",
    "expectedReturnAt": "2026-12-15T18:00:00+03:00",
    "status": "APPROVED"
  },
  "availableVehicles": [
    {
      "id": 10,
      "registrationNumber": "T123 ABC",
      "make": "Toyota",
      "model": "Land Cruiser"
    }
  ],
  "availableDrivers": [
    {
      "id": 5,
      "fullName": "Peter Joseph",
      "licenseNumber": "DL123456",
      "licenseExpiryDate": "2027-12-31"
    }
  ]
}
```

**Business Rules**

- The booking must be approved.
- The booking must not already have an allocation.
- Vehicles must be active.
- Drivers must be active.
- Driver licences must be valid at the planned departure time.
- Vehicles and drivers must be available during the requested booking period.
- Incomplete trips must be considered when checking availability.

### 18.2 Allocate Vehicle and Driver

**Endpoint**

```http
POST /api/v1/allocations
```

**Request Body**

```json
{
  "bookingRequestId": 25,
  "vehicleId": 10,
  "driverId": 5
}
```

**Successful Response — 201 Created**

```json
{
  "id": 30,
  "bookingRequestId": 25,
  "vehicle": {
    "id": 10,
    "registrationNumber": "T123 ABC",
    "make": "Toyota",
    "model": "Land Cruiser"
  },
  "driver": {
    "id": 5,
    "fullName": "Peter Joseph"
  },
  "allocatedBy": {
    "id": 8,
    "fullName": "Fleet Officer"
  },
  "allocatedAt": "2026-12-09T10:00:00Z"
}
```

**Business Rules**

- Only approved booking requests can be allocated.
- Each booking request can have only one allocation.
- The allocation must reference an existing vehicle and driver.
- The vehicle and driver must be active.
- The driver must have a valid licence for the planned departure.
- The backend must recheck vehicle and driver availability during allocation.
- Availability checks and allocation creation must use an appropriate database transaction and locking strategy to prevent simultaneous conflicting allocations.
- The allocating Fleet Officer is identified through the JWT.
- An active vehicle or driver must not be assumed to be available without checking the requested time period.

**Allocation Conflict Rule**

Two allocation periods conflict when:

```text
newStart < existingEnd
AND
newEnd > existingStart
```

This rule prevents overlapping bookings for the same vehicle or driver.

### 18.3 Get All Allocations

**Endpoint**

```http
GET /api/v1/allocations?page=0&size=20&vehicleId=10&driverId=5&bookingRequestId=25
```

Returns a paginated list of allocations.

Supported filters:

- `vehicleId`
- `driverId`
- `bookingRequestId`
- `page`
- `size`

### 18.4 Get Allocation by ID

**Endpoint**

```http
GET /api/v1/allocations/{id}
```

Returns allocation details, including its booking, vehicle and driver.

---

## 19. Trip Management API Contracts

The trip module allows Fleet Officers to record actual vehicle journeys after allocation.

It records departure time, return time, starting odometer, ending odometer and calculated distance.

Live GPS tracking is not included in version 1.

**Access:** FLEET_OFFICER only.

### 19.1 Start Trip

**Endpoint**

```http
POST /api/v1/trips
```

**Request Body**

```json
{
  "allocationId": 30,
  "actualDepartureAt": "2026-12-15T07:10:00+03:00",
  "startingOdometer": 125000.0
}
```

**Successful Response — 201 Created**

```json
{
  "id": 40,
  "allocationId": 30,
  "actualDepartureAt": "2026-12-15T07:10:00+03:00",
  "startingOdometer": 125000.0,
  "recordedBy": {
    "id": 8,
    "fullName": "Fleet Officer"
  },
  "status": "IN_PROGRESS"
}
```

**Business Rules**

- The allocation must exist.
- Only one trip can be recorded for each allocation.
- Starting odometer must not be negative.
- The trip status is initially `IN_PROGRESS`.
- The Fleet Officer recording the trip is identified through the JWT.

### 19.2 Get Trips

**Endpoint**

```http
GET /api/v1/trips?page=0&size=20&status=COMPLETED&vehicleId=10&driverId=5&from=2026-12-01T00:00:00Z&to=2026-12-31T23:59:59Z
```

Returns a paginated list of trip records.

Supported filters:

| Parameter | Description |
|---|---|
| page | Page number. |
| size | Number of records per page. |
| status | Filter by trip status. |
| vehicleId | Filter by allocated vehicle. |
| driverId | Filter by allocated driver. |
| from | Earliest actual departure timestamp. |
| to | Latest actual departure timestamp. |

### 19.3 Get Trip by ID

**Endpoint**

```http
GET /api/v1/trips/{id}
```

Returns trip details, including its allocation, vehicle, driver and mileage.

### 19.4 Complete Trip

**Endpoint**

```http
PATCH /api/v1/trips/{id}/complete
```

**Request Body**

```json
{
  "actualReturnAt": "2026-12-15T17:45:00+03:00",
  "endingOdometer": 125180.0
}
```

**Successful Response — 200 OK**

```json
{
  "id": 40,
  "allocationId": 30,
  "actualDepartureAt": "2026-12-15T07:10:00+03:00",
  "actualReturnAt": "2026-12-15T17:45:00+03:00",
  "startingOdometer": 125000.0,
  "endingOdometer": 125180.0,
  "distanceKm": 180.0,
  "status": "COMPLETED"
}
```

**Business Rules**

- Only trips with `IN_PROGRESS` status can be completed.
- Actual return time must be later than actual departure time.
- Ending odometer must not be less than starting odometer.
- Distance is calculated by the backend:

```text
distanceKm = endingOdometer - startingOdometer
```

- Distance is calculated and returned by the API; it is not stored as a separate database field.
- A completed trip cannot be completed again.

### Trip Status Values

| Status | Description |
|---|---|
| IN_PROGRESS | Vehicle has departed and has not yet returned. |
| COMPLETED | Vehicle has returned and trip information has been recorded. |

---

## 20. Dashboard API Contracts

The Dashboard API provides role-specific statistics and recent system activities.

The dashboard displays different information according to the authenticated user's role.

### 20.1 Get Dashboard Summary

**Endpoint**

```http
GET /api/v1/dashboard/summary
```

**Access:** All authenticated users.

The backend identifies the user role from the JWT and returns the corresponding summary.

#### ADMIN Summary

Contains:

- `totalUsers`
- `totalDepartments`
- `totalVehicles`
- `activeVehicles`
- `totalDrivers`

#### EMPLOYEE Summary

Contains:

- `totalBookings`
- `pendingBookings`
- `approvedBookings`
- `rejectedBookings`
- `cancelledBookings`

#### DEPARTMENT_MANAGER Summary

Contains:

- `departmentName`
- `totalRequests`
- `pendingApprovals`
- `approvedRequests`
- `rejectedRequests`

The manager's statistics must only include requests from their own department.

#### FLEET_OFFICER Summary

Contains:

- `totalVehicles`
- `activeVehicles`
- `availableVehiclesNow`
- `totalDrivers`
- `approvedPendingAllocations`
- `ongoingTrips`

**Example Response — EMPLOYEE**

```json
{
  "role": "EMPLOYEE",
  "summary": {
    "totalBookings": 12,
    "pendingBookings": 2,
    "approvedBookings": 7,
    "rejectedBookings": 2,
    "cancelledBookings": 1
  }
}
```

The response summary fields depend on the authenticated user's role.

**Business Rules**

- The backend determines the role from the JWT.
- Users must only receive statistics they are authorized to access.
- Employee statistics relate to the authenticated employee's own bookings.
- Manager statistics relate only to their department.
- `availableVehiclesNow` means vehicles currently eligible for use, considering their active status, allocations and ongoing trips.
- Dashboard statistics must be calculated from the relevant system records.

### 20.2 Get Recent Activities

**Endpoint**

```http
GET /api/v1/dashboard/recent-activities?limit=10
```

**Access:** All authenticated users.

Returns recent system activities relevant to the authenticated user's role.

**Example Response — 200 OK**

```json
{
  "content": [
    {
      "id": 100,
      "activityType": "BOOKING_SUBMITTED",
      "description": "A vehicle booking request was submitted.",
      "resourceType": "BOOKING",
      "resourceId": 25,
      "occurredAt": "2026-12-09T08:30:00Z"
    },
    {
      "id": 101,
      "activityType": "BOOKING_APPROVED",
      "description": "A vehicle booking request was approved.",
      "resourceType": "BOOKING",
      "resourceId": 24,
      "occurredAt": "2026-12-09T09:00:00Z"
    }
  ]
}
```

**Business Rules**

- The default limit is 10 activities.
- The limit must be restricted to a maximum of 50.
- Activities must be filtered according to the authenticated user's access permissions.
- Recent activities are derived from booking, approval, allocation and trip records.
- A separate activities database table is not required in version 1.

---

## 21. Reports API Contracts

The Reports API allows authorized users to view booking, vehicle usage and trip reports.

Reports are generated from existing booking, allocation and trip records.

**Access:** ADMIN, DEPARTMENT_MANAGER and FLEET_OFFICER.

### 21.1 Get Booking Report

**Endpoint**

```http
GET /api/v1/reports/bookings?from=2026-12-01T00:00:00Z&to=2026-12-31T23:59:59Z&status=APPROVED&departmentId=2&page=0&size=20
```

Returns booking information with summary statistics.

Supported filters:

| Parameter | Description |
|---|---|
| from | Earliest requested start timestamp. |
| to | Latest requested start timestamp. |
| status | Booking status filter. |
| departmentId | Filter by department where permitted. |
| page | Page number. |
| size | Number of records per page. |

**Example Response — 200 OK**

```json
{
  "summary": {
    "totalBookings": 45,
    "pendingBookings": 5,
    "approvedBookings": 30,
    "rejectedBookings": 7,
    "cancelledBookings": 3
  },
  "content": [
    {
      "bookingId": 25,
      "requesterName": "John Peter",
      "departmentName": "Information Technology",
      "destination": "Dodoma",
      "purpose": "Official company meeting",
      "requestedStartAt": "2026-12-15T07:00:00+03:00",
      "expectedReturnAt": "2026-12-15T18:00:00+03:00",
      "status": "APPROVED"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 45,
  "totalPages": 3
}
```

**Business Rules**

- ADMIN can view organization-wide reports.
- DEPARTMENT_MANAGER can view only their own department's reports.
- FLEET_OFFICER can view organization-wide booking reports.
- A manager cannot access another department's report by changing `departmentId`.
- The summary statistics must represent the complete filtered result set, not only the current page.

### 21.2 Get Vehicle Usage Report

**Endpoint**

```http
GET /api/v1/reports/vehicle-usage?from=2026-12-01T00:00:00Z&to=2026-12-31T23:59:59Z&vehicleId=10&page=0&size=20
```

Returns vehicle usage information for the selected reporting period.

Supported filters:

| Parameter | Description |
|---|---|
| from | Start of the reporting period. |
| to | End of the reporting period. |
| vehicleId | Optional vehicle filter. |
| page | Page number. |
| size | Number of records per page. |

**Example Response — 200 OK**

```json
{
  "content": [
    {
      "vehicleId": 10,
      "registrationNumber": "T123 ABC",
      "make": "Toyota",
      "model": "Land Cruiser",
      "totalAllocations": 8,
      "completedTrips": 7,
      "totalDistanceKm": 1250.0
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
```

**Business Rules**

- Allocation counts are based on allocation records created within the reporting period.
- Completed trip counts and distance are based on actual trip departure timestamps within the reporting period.
- Only completed trips contribute to `totalDistanceKm`.
- Each vehicle is identified by its vehicle ID and registration number.
- The report must not treat an allocation as a completed trip.

### 21.3 Get Trip Report

**Endpoint**

```http
GET /api/v1/reports/trips?from=2026-12-01T00:00:00Z&to=2026-12-31T23:59:59Z&vehicleId=10&driverId=5&status=COMPLETED&page=0&size=20
```

Returns trip information and aggregated trip statistics.

Supported filters:

| Parameter | Description |
|---|---|
| from | Earliest actual departure timestamp. |
| to | Latest actual departure timestamp. |
| vehicleId | Filter by vehicle. |
| driverId | Filter by driver. |
| status | Filter by trip status. |
| page | Page number. |
| size | Number of records per page. |

**Example Response — 200 OK**

```json
{
  "summary": {
    "totalTrips": 25,
    "completedTrips": 20,
    "ongoingTrips": 5,
    "totalDistanceKm": 3850.0
  },
  "content": [
    {
      "tripId": 40,
      "registrationNumber": "T123 ABC",
      "driverName": "Peter Joseph",
      "destination": "Dodoma",
      "actualDepartureAt": "2026-12-15T07:10:00+03:00",
      "actualReturnAt": "2026-12-15T17:45:00+03:00",
      "startingOdometer": 125000.0,
      "endingOdometer": 125180.0,
      "distanceKm": 180.0,
      "status": "COMPLETED"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 25,
  "totalPages": 2
}
```

**Business Rules**

- Only authorized users can access trip reports.
- Department Managers must be restricted to the trip records associated with their authorized department.
- `totalDistanceKm` includes completed trips only.
- Ongoing trips must not contribute to total completed distance.
- Summary information must represent the complete filtered result set.
- Empty report results must return HTTP 200 with an empty content array and zero totals.

---

## 22. General Business Rules and Data Consistency

The following rules apply across the system.

### 22.1 Booking Workflow

The booking process follows this sequence:

```text
Employee submits booking
        |
        v
Pending approval
        |
        v
Department Manager reviews
        |
        +------ Rejected
        |
        v
Approved
        |
        v
Fleet Officer allocates vehicle and driver
        |
        v
Trip is recorded
        |
        v
Vehicle returns
        |
        v
Trip is completed
```

### 22.2 Data Retention

- Historical booking requests must be retained.
- Approval decisions must be retained.
- Vehicle allocations must be retained.
- Completed trip records must be retained.
- Users, vehicles and drivers must be deactivated instead of permanently deleted.

### 22.3 Date and Time Validation

- Timestamps must use ISO 8601 with timezone information.
- Booking return time must be later than requested departure time.
- Actual trip return time must be later than actual departure time.
- Ending odometer must not be less than starting odometer.

### 22.4 Transaction Management

Database transactions must be used for operations that update related records together.

Examples include:

- Creating an approval and updating the booking status.
- Checking availability and creating an allocation.
- Completing a trip and updating its recorded status.

### 22.5 Scope Exclusions

The following features are not included in version 1:

- Live GPS vehicle tracking.
- Route optimization.
- Fuel consumption accounting.
- Advanced vehicle maintenance management.
- Driver login accounts.

---

## 23. Implementation Status

This document defines the agreed API design baseline for version 1.

The API contracts cover:

| # | API Module | Design Status |
|---:|---|---|
| 1 | Authentication | Approved |
| 2 | User Management | Approved |
| 3 | Department Management | Approved |
| 4 | Vehicle Management | Approved |
| 5 | Driver Management | Approved |
| 6 | Vehicle Booking | Approved |
| 7 | Booking Approval | Approved |
| 8 | Vehicle Allocation | Approved |
| 9 | Trip Management | Approved |
| 10 | Dashboard | Approved |
| 11 | Reports | Approved |

Implementation progress will be tracked through GitHub Issues, feature branches and Pull Requests.

Any changes to an API contract must be reviewed and documented before implementation is changed.

**End of API Documentation**
