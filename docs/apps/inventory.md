# Inventory App

## Purpose
Manages:
- Inventory items and assets
- Stock availability
- Vendor information
- Components and spare parts

## Key Models
- InventoryItem: Represents physical or consumable assets
- Component: Tracks smaller parts within inventory items
- Vendor: Stores supplier details and contact info

## Key Features
- Asset tracking and categorization
- Stock management and quantity control
- Vendor and procurement management

## API Endpoints
- GET /api/inventory/items/
- POST /api/inventory/items/create/

## Typical Flow
1. Admin adds inventory items via API or admin panel
2. System tracks quantity and components
3. Inventory reports generated for stock analysis
4. Vendors linked for procurement traceability

## Utilities Used
- Custom filters for stock reports
- DRF serializers for item management
- Report templates for stock summaries
