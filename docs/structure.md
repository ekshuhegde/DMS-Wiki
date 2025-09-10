# 📂 Project Structure

This is an overview of the **DMS Django Backend** project folder structure. It helps you quickly understand where key components live.

---

## 🔧 **Core Structure**

dms-django-preprod/
├── accounts/
├── inventory/
├── operations/
├── workshop/
├── workflow/
├── templates/
├── reports/
├── manage.py
├── requirements.txt


---

## 🏗 **Applications Overview**

| App       | Responsibility                     |
|-----------|-------------------------------------|
| `accounts`  | User Management, Authentication    |
| `inventory` | Inventory, Assets, Stock           |
| `operations`| Routes, Stops, Vehicle Management   |
| `workshop`  | Maintenance, Work Orders, Repairs   |
| `workflow`  | Approvals, Status Management        |

---

## 📑 **Templates & Reports**
- `templates/`: HTML files for views (Django templates)
- `reports/`: PDF / Excel generation templates (Operations, Workshop)

---

## 🛠 **Utilities**
- Common utils for email, permissions, reporting, etc.
- `utils/`
- `filters/`
- `forms/`

---

## 🚀 **Django Core Files**
| File         | Purpose              |
|--------------|----------------------|
| `manage.py`  | Django CLI entrypoint |
| `requirements.txt` | Python packages |

---

## 🔗 **Navigation**
Each app has:
- `models.py` (Database)
- `views.py` (Logic)
- `urls.py` (Routing)
- `serializers.py` (APIs)

---

