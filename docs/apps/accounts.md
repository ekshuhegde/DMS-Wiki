# Accounts App

## Purpose
Handles:
- User authentication
- Role-based permissions
- User profiles
- Department hierarchy

## Key Models
- UserProfile: Stores user details, role, permissions
- Department: Defines user groups within the organization

## Key Features
- Login / Logout APIs
- User management for backend admin
- Role and department management

## API Endpoints
- POST /api/login/
- POST /api/logout/
- GET /api/accounts/user
- POST /api/accounts/user

## Typical Flow
1. User logs in via API or admin panel
2. System validates credentials through Django Auth
3. Role and department determine access rights
4. Profile data retrieved for session or API

## Utilities Used
- Django permissions
- DRF serializers
- Django Admin for user management
