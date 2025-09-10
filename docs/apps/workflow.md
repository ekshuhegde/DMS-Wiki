# Workflow App

## Purpose
Manages:
- Status tracking across modules
- Approval processes
- Workflow automation for common tasks (maintenance, inventory, operations)

## Key Models
- Status: Represents a stage (Pending, Approved, Completed)
- Workflow: Defines transitions and approval chains between statuses

## Key Features
- Approval mechanisms (for work orders, inventory updates, etc.)
- Status history tracking
- Status-driven visibility in other apps (Operations, Workshop)

## API Endpoints
- GET /api/workflow/status/
- GET /api/workflow/workflow/

## Typical Flow
1. A work order, inventory request, or operational task starts at a `Pending` status.
2. Admin or approver updates status through defined workflow.
3. Status history logs maintained for audits.
4. Other modules reflect changes (Operations, Workshop, Inventory).

## Utilities Used
- DRF serializers for status and workflow APIs
- ORM queries for status tracking
- Integration with reporting for audit logs
