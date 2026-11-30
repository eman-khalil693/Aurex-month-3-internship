
# Database Schema Design

## 1. Users Collection

- userId
- name
- email
- password
- role

## 2. Providers Collection

- providerId
- name
- email
- services

## 3. Bookings Collection

- bookingId
- title
- description
- customerId
- providerId
- bookingDate
- status

## Relationships

- One user can create many bookings.
- One provider can handle many bookings.
- Each booking belongs to one customer.
- Each booking can be assigned to one provider.
- 
