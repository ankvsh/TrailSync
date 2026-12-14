<div align="center">

# 🏔️ TrailSync
### Adventure Expedition & Trekking Operations Platform

[![Python](https://shields.io)](https://python.org)
[![Flask](https://shields.io)](https://palletsprojects.com)
[![SQLite](https://shields.io)](https://sqlite.org)
[![Bootstrap](https://shields.io)](https://getbootstrap.com)

*A full-stack expedition management platform engineered to streamline administrative operations, empower field guides, and simplify adventure bookings with real-time capacity tracking.*

[Explore Features](#-core-capabilities) • [Architecture](#-system-architecture) • [API Reference](#-api--route-reference) • [Quick Start](#-quick-start)

</div>

---

## 📖 Overview

**TrailSync** bridges the operational gap between adventure tourism organizers, on-ground trek leaders, and outdoor enthusiasts. Built on a modular Flask blueprint architecture, the platform replaces fragmented manual tracking with a centralized system featuring Role-Based Access Control (RBAC), real-time slot validation, and interactive analytical dashboards.

---

## ✨ Core Capabilities

### 🛡️ Role-Based Access Control (RBAC)
Tailored workspaces with strict route-level permission enforcement across three distinct user tiers:

| Portal | Key Responsibilities & Features |
| :--- | :--- |
| **👑 Admin Portal** | • **Analytics Dashboard:** Real-time system metrics and interactive visualizations via Chart.js.<br>• **Expedition Lifecycle:** Create, modify, assign guides, and archive trekking routes.<br>• **User Governance:** Search, audit, activate, or blacklist trekkers and staff accounts.<br>• **Global Oversight:** Centralized booking ledger with contextual filtering across all modules. |
| **🧭 Staff Portal** | • **Assigned Roster:** Dedicated view of upcoming and active expeditions assigned to the guide.<br>• **Capacity & Status Control:** Monitor live participant headcounts and update trek states (`Open`, `Completed`).<br>• **Participant Management:** Access verified trekker rosters for on-ground coordination. |
| **🎒 Trekker Portal** | • **Expedition Discovery:** Filter available treks by geographic location and difficulty tier.<br>• **Instant Booking Engine:** One-click reservation flow backed by real-time slot availability checks.<br>• **Trip Ledger:** Manage active reservations, process cancellations, and maintain an expedition history. |

---

## 🛠️ Technology Stack

* **Backend Core:** Python, Flask (Modular Blueprints), Flask-SQLAlchemy ORM
* **Security & Auth:** Werkzeug Password Hashing, Session-based RBAC Decorators
* **Frontend & UI:** HTML5, CSS3, Vanilla JavaScript, Jinja2 Templating, Bootstrap 5
* **Data Visualization:** Chart.js
* **Database:** SQLite

---

## 🏗️ System Architecture

### Entity Relationship Diagram

```text
┌─────────────────────────┐
│          USER           │
├─────────────────────────┤
│ PK  id                  │
│     username            │
│ UQ  email               │
│     password (hashed)   │
│     full_name           │
│     role                │◄───┐ (Admin / Staff / User)
│     status              │    │
└───────────┬─────────────┘    │
            │                  │
            │ 1:N (Books)      │ 1:N (Guides)
            ▼                  │
┌─────────────────────────┐    │    ┌─────────────────────────┐
│         BOOKING         │    │    │          TREK           │
├─────────────────────────┤    │    ├─────────────────────────┤
│ PK  id                  │    └────┤ FK  assigned_staff      │
│ FK  user_id             │         │ PK  id                  │
│ FK  trek_id             ├────────►│     name                │
│     status              │   N:1   │     location            │
│     booking_date        │         │     total_slots         │
└─────────────────────────┘         │     status              │
                                    └─────────────────────────┘
```

### Directory Structure

```text
TrailSync/
├── app.py                  # Application factory & entry point
├── models.py               # SQLAlchemy database schemas & relationships
├── requirements.txt        # Python dependencies
├── seed.py                 # Synthetic dataset generator for testing
├── routes/                 # Modular Flask Blueprints
│   ├── __init__.py
│   ├── auth.py             # Authentication & session lifecycle
│   ├── admin.py            # Administrative controls & analytics
│   ├── staff.py            # Guide roster & trek execution
│   ├── user.py             # Trekker discovery & booking engine
│   └── api.py              # RESTful JSON endpoints
├── templates/              # Jinja2 views organized by role
│   ├── base.html
│   ├── landing.html
│   ├── auth/
│   ├── admin/
│   ├── staff/
│   └── user/
└── static/                 # Custom CSS stylesheets & assets
```

---

## 📡 API & Route Reference

<details>
<summary><b>Click to expand complete Web & REST API endpoints</b></summary>

### Web Application Routes

| Module | Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `GET, POST` | `/login` | Public | Authenticate user and initialize session |
| **Auth** | `GET, POST` | `/register` | Public | Register a new trekker account |
| **Auth** | `GET` | `/logout` | Authenticated | Clear session and redirect |
| **Admin** | `GET` | `/admin/` | Admin | System metrics and Chart.js visualizations |
| **Admin** | `GET, POST` | `/admin/treks/add` | Admin | Publish a new trekking expedition |
| **Admin** | `GET, POST` | `/admin/treks/<id>/edit` | Admin | Update existing trek parameters or staff |
| **Admin** | `POST` | `/admin/treks/<id>/delete` | Admin | Remove a trek record |
| **Admin** | `GET, POST` | `/admin/staff/add` | Admin | Provision a new staff/guide account |
| **Admin** | `POST` | `/admin/users/<id>/toggle` | Admin | Toggle account status (`Active` / `Blacklisted`) |
| **Admin** | `GET` | `/admin/bookings` | Admin | Audit all system-wide reservations |
| **Staff** | `GET` | `/staff/` | Staff | View assigned expeditions |
| **Staff** | `GET, POST` | `/staff/trek/<id>` | Staff | Manage participant roster & update trek status |
| **User** | `GET` | `/user/dashboard` | User | Active reservations and account summary |
| **User** | `GET` | `/user/treks` | User | Search and filter open expeditions |
| **User** | `GET` | `/user/treks/<id>` | User | View itinerary, guide, and slot availability |
| **User** | `POST` | `/user/treks/<id>/book` | User | Execute real-time slot reservation |
| **User** | `GET` | `/user/history` | User | Archive of completed expeditions |

### RESTful JSON Endpoints

| Method | Endpoint | Access | Payload Returned |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/treks` | Public | List of all currently open expeditions |
| `GET` | `/api/treks/<id>` | Public | Detailed metadata for a specific trek |
| `GET` | `/api/users/<id>` | Public | Public profile details for a user |
| `GET` | `/api/bookings/<id>` | Public | Reservation status and metadata |

</details>

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com
cd TrailSync
```

### 2. Set Up Virtual Environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Seed Demo Data *(Optional)*
Populate the SQLite database with sample treks, staff guides, and booking records:
```bash
python seed.py
```
> **Note:** `seed.py` is intended strictly for local development and evaluation environments.

### 5. Launch the Server
```bash
python app.py
```
Navigate to **`http://127.0.0.1:5000`** in your browser.

---

## 🔑 Sandbox Credentials

If you ran `seed.py`, use the following credentials to test each role perspective:

| Role | Username | Password |
| :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` |
| **Staff** | `staff_alex_1` *(varies)* | `password123` |
| **Trekker** | `trekker_alex_1` *(varies)* | `password123` |

> *Tip: Because `seed.py` generates randomized first names, check the Admin User Management panel if `staff_alex_1` or `trekker_alex_1` differs in your local instance.*

---

<div align="center">

Engineered by **[Ankush Gupta](https://github.com/ankvsh)**

</div>
