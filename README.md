# CLI Lab Booking System

A Ruby program that models a lab booking system for managing resource reservations.

## Project Structure

```
lab_booking/
├── app.rb                  # Main demonstration script
├── lib/
│   ├── errors.rb          # Custom error classes
│   ├── constants.rb       # Roles and booking status constants
│   ├── user.rb            # User class
│   ├── resource.rb        # Resource class
│   ├── booking.rb         # Booking class
│   └── booking_manager.rb # BookingManager class
└── test/
    └── test_booking.rb    # Minitest test suite
```

## Features

### Core Requirements (Completed)
- **User class** with id, name, and role attributes
- **Resource class** with id, name, and category attributes
- **Booking class** with user, resource, status, and created_at attributes

### Business Rules Implemented
1. Users can create bookings for available resources
2. Already-booked resources cannot be booked again
3. Bookings have status (active/cancelled)
4. Cancelling a booking makes the resource available again
5. Invalid actions raise clear errors

### Extension Features (Completed)
- Role-based booking permissions (only students and assistants can book)
- BookingManager class for managing all bookings
- Method to list all active bookings
- Method to list all available resources
- Constants module for user roles and booking statuses

## How to Run

### Run the Demo
```bash
ruby app.rb
```

### Run Tests
```bash
ruby test/test_booking.rb
```

## Test Coverage

The test suite covers:
1. Booking an available resource creates an active booking
2. Booking an unavailable resource raises an error
3. Cancelling a booking changes its status
4. Cancelling a booking makes the resource available again

## Custom Error Classes

- `ResourceUnavailableError` - Raised when trying to book an unavailable resource
- `AlreadyCancelledError` - Raised when trying to cancel an already cancelled booking
- `InvalidRoleError` - Raised when creating a user with an invalid role
- `UnauthorizedRoleError` - Raised when admin users try to create bookings

## Roles

- `student` - Can create bookings
- `assistant` - Can create bookings
- `admin` - Cannot create bookings (management only)

## Booking Statuses

- `active` - Booking is currently active
- `cancelled` - Booking has been cancelled
