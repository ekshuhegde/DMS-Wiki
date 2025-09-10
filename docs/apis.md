# 🔌 API Endpoints Overview

The DMS Django Backend exposes APIs using Django REST Framework (DRF).  
These APIs serve frontend clients, mobile apps, and integrations.

---

## 📂 **Authentication APIs**
| Endpoint      | Method | Purpose              |
|---------------|--------|----------------------|
| /api/login/   | POST   | Authenticate user     |
| /api/logout/  | POST   | Logout user session   |

---

## 📂 **Accounts APIs**
| Endpoint           | Method | Purpose            |
|--------------------|--------|--------------------|
| /api/accounts/user | GET    | List user profiles  |
| /api/accounts/user | POST   | Create user profile |

---

## 📂 **Inventory APIs**
| Endpoint                   | Method | Purpose                |
|------------------------------|--------|--------------------------|
| /api/inventory/items/        | GET    | List inventory items      |
| /api/inventory/items/create/ | POST   | Create new inventory item |

---

## 📂 **Operations APIs**
| Endpoint                | Method | Purpose             |
|---------------------------|--------|---------------------|
| /api/operations/routes/   | GET    | List all routes      |
| /api/operations/stops/    | GET    | List all stops       |
| /api/operations/vehicles/ | GET    | List all vehicles    |

---

## 📂 **Workshop APIs**
| Endpoint                        | Method | Purpose                       |
|----------------------------------|--------|--------------------------------|
| /api/workshop/workorders/        | GET    | List work orders               |
| /api/workshop/workorder/create/  | POST   | Create a new work order         |

---

## 📂 **Workflow APIs**
| Endpoint                  | Method | Purpose               |
|-----------------------------|--------|-------------------------|
| /api/workflow/status/       | GET    | List statuses            |
| /api/workflow/workflow/     | GET    | List workflows            |

---

## 🛠 **API Response Example**
```json
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "Inventory Item A",
            "quantity": 10
        }
    ]
}
