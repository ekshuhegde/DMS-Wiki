# 🛢 Database Models Overview

The DMS Django Backend uses Django ORM for managing its relational database models.  
Each app (`accounts`, `inventory`, `operations`, `workshop`, `workflow`) contains its own `models.py` defining the database schema.

---

## 📂 **Key Models by App**

### 🔸 **Accounts App**
| Model       | Purpose                 |
|-------------|--------------------------|
| UserProfile | Extended user data, role  |
| Department  | Organizational grouping   |

---

### 🔸 **Inventory App**
| Model         | Purpose                   |
|---------------|----------------------------|
| InventoryItem | Tracks stock, assets        |
| Component     | Parts / sub-items           |
| Vendor        | Supplier information        |

---

### 🔸 **Operations App**
| Model    | Purpose                   |
|----------|-----------------------------|
| Route    | Bus routes                  |
| Stop     | Pickup / drop points         |
| Vehicle  | Vehicle master data          |
| Operator | Drivers / staff assignment    |

---

### 🔸 **Workshop App**
| Model      | Purpose                           |
|------------|------------------------------------|
| WorkOrder  | Maintenance, repair tracking       |
| Component  | Vehicle components for maintenance |
| Schedule   | Preventive maintenance schedules   |

---

### 🔸 **Workflow App**
| Model      | Purpose             |
|------------|----------------------|
| Status     | Status definitions    |
| Workflow   | Approval processes    |

---

## 📌 **Relationships**
- `UserProfile` connects with `Department`
- `InventoryItem` connects with `Vendor`
- `Vehicle` connects with `WorkOrder` in Workshop
- `Workflow` connects with all status-driven models

---

## 🚀 **ORM Usage Example**
```python
# Fetch all active vehicles
vehicles = Vehicle.objects.filter(is_active=True)
