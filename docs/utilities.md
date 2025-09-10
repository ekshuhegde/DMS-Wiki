# 🛠 Utilities & Helpers

The DMS Django backend uses various utility functions and shared helper modules to keep code DRY (Don’t Repeat Yourself) and organized.

---

## 📂 **Common Utilities**

| File / Directory | Purpose                          |
|------------------|----------------------------------|
| `utils/`         | Common helpers (date, string, etc.) |
| `filters/`       | Custom Django ORM filters         |
| `forms/`         | Django forms for admin views       |

---

## 🛠 **Examples of Utilities**

### 🔹 Date & Time Utilities
- Formatting dates for reports and APIs
- Converting between formats (string ↔ datetime)

---

### 🔹 Email Utilities
- Sending system-generated emails (alerts, notifications)
- Templates for consistent formatting

---

### 🔹 PDF & Report Utilities
- Generate reports (trip sheets, work orders)
- Uses templates under `reports/`

---

### 🔹 Permissions & Auth Helpers
- Role-based access logic
- Custom mixins for view access control

---

## 💡 **Example Usage**

```python
from utils.dates import format_date

formatted_date = format_date(datetime.now())
