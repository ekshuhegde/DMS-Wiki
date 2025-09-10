# Code Flow of DMS Django Backend

## Overview of Request Flow

1️⃣ Client (Browser / API Client) sends HTTP request  
2️⃣ Django URL routing matches the request to a view  
3️⃣ View handles business logic, calls models or serializers  
4️⃣ Models interact with the database via Django ORM  
5️⃣ Serializers (if API) prepare data for JSON responses  
6️⃣ Templates (if web) render HTML  
7️⃣ Response is sent back to client


## Flowchart (Conceptual)

Client → urls.py → views.py → models.py  
                     ↓  
               serializers.py (if API)  
                     ↓  
               templates/ (if HTML)  
                     ↓  
                  Response


## Example: Inventory API Flow

1. Client sends POST request to /api/inventory/items/create/
2. URL routed to views.InventoryItemViewSet.create()
3. View validates request using serializers.InventoryItemSerializer
4. Serializer maps fields to InventoryItem model
5. Model saves to database via ORM
6. Response sent as JSON


## Example: Admin Web Flow

1. Admin user opens web page for Work Order
2. URL routed to views.workorder_list()
3. View queries WorkOrder model
4. Template renders results in HTML table
5. Response sent as HTML


## Code Organization Principles

- Each app is isolated: accounts, inventory, operations, etc.
- Apps contain:
  - models.py (Database structure)
  - views.py (Business logic)
  - serializers.py (API serialization)
  - urls.py (Routing)
- utils/ for common helpers
- reports/ for reporting templates
- templates/ for admin interface


## Common Django Patterns Used
- Class-based views (CBVs)
- Django REST Framework (DRF)
- Model serializers for APIs
- Permissions via mixins
- Admin via Django Admin Site


## Summary
The code follows typical Django MVC pattern:
- **Models:** Database interaction
- **Views:** Business logic, endpoints
- **Controllers:** Handled by Django routing (urls.py)
- **Templates:** For HTML rendering
- **Serializers:** For API JSON output
