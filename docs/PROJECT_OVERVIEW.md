# Project Overview

## Project title

**Design and Implementation of a Web-Based Company Vehicle Booking and Trip Management System**

## Purpose

The system will give an organization one place to request, approve, allocate and record the use of company vehicles. It is intended to reduce booking clashes, improve visibility of vehicle availability and maintain reliable trip records.

## Main users

| User role | Main responsibility |
|---|---|
| Employee | Submit vehicle booking requests and view their request status. |
| Department Manager | Review and approve or reject requests from their department. |
| Fleet Officer | Maintain vehicle records, allocate vehicles and drivers, and record trip details. |
| System Administrator | Manage user access and system-wide settings. |

A driver may be an employee assigned to a trip. The first release does not require a separate driver portal unless the team approves that requirement later.

## Main workflow

1. An employee submits a booking request with the destination, purpose and requested travel period.
2. The department manager approves or rejects the request.
3. The fleet officer selects an available vehicle and assigns a driver.
4. At departure, the fleet officer records the actual departure time and starting odometer reading.
5. On return, the fleet officer records the return time and ending odometer reading.
6. The system calculates distance travelled and makes the completed trip available in reports.

## Initial functional areas

- Authentication and user management
- Dashboard
- Vehicle management
- Vehicle booking
- Booking approval
- Vehicle and driver allocation
- Trip recording and mileage management
- Reports

## Scope exclusions for the first release

- Live GPS tracking
- Route optimisation
- Fuel accounting
- Online payments
- Full vehicle maintenance/workshop management

## Project objective

To design and develop a web-based system that improves the booking, allocation and monitoring of company vehicles.
