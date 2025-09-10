# Operations App

## Purpose
Manages:
- Transport routes
- Stops and pickup/drop locations
- Vehicles and operational data
- Operators (drivers, staff)

## Key Models
- Route: Defines service routes (start, end, stops)
- Stop: Represents stops within a route
- Vehicle: Stores vehicle master data (number, type)
- Operator: Tracks drivers and operational staff

## Key Features
- Route and stop management
- Vehicle master data management
- Operator assignments

## API Endpoints
- GET /api/operations/routes/
- GET /api/operations/stops/
- GET /api/operations/vehicles/

## Typical Flow
1. Admin creates and updates routes, stops, vehicles
2. Operators assigned to vehicles and routes
3. Reports generated for operational efficiency

## Utilities Used
- ORM queries for route mapping
- Admin filters for vehicle categories
- Reports for daily operations summary
