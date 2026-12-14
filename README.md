# TRAILSYNC
**Run every expedition from one control room.**

A full-stack trekking and expedition management platform that centralizes route operations, empowers field staff with live rosters, and gives trekkers real-time slot booking.

---

### THE PROBLEM

Managing trekking operations usually means jumping between disconnected tools.

One spreadsheet for trek schedules.

Another for participant registrations.

Another for assigning field guides.

Another for tracking remaining slot capacity.

And somewhere in the middle, organizers are trying to figure out:

*"Are we overbooked on Saturday's ridge trek, and who is leading it?"*

TrailSync brings those pieces into one workflow.

---

### THE IDEA

**Admin Setup → Guide Assignment → Trekker Discovery → Real-Time Booking → Expedition Execution**

TrailSync connects administrators, field guides, and trekkers in a single role-aware system.

It doesn't just list static itineraries.

It manages the live relationship between available slot capacity, assigned staff, and active participant rosters.

From there, it lets every role focus on what matters:
* Administrators control routes, staff permissions, and system-wide analytics.
* Field staff track live headcounts and update expedition statuses on the ground.
* Trekkers filter routes, validate slot availability in real time, and book in one click.

---

### WHAT TRAILSYNC CAN DO

#### 01 — ADMINISTRATIVE CONTROL ROOM
Manage the entire expedition lifecycle from a centralized dashboard.

It can:
* Track system-wide bookings and metrics via interactive Chart.js visualizations
* Create, modify, and delete trekking expeditions
* Assign specific staff members to guide scheduled routes
* Audit, activate, or blacklist user and staff accounts

#### 02 — FIELD GUIDE OPERATIONS
Give trek leaders a dedicated workspace for their assigned expeditions.

Staff members get real-time visibility into the groups they lead.

They can:
* View assigned upcoming and active treks
* Monitor live slot utilization and participant headcounts
* Update expedition states (`Open`, `Completed`)
* Access verified participant rosters for on-ground coordination

#### 03 — REAL-TIME TREKKER BOOKING
Eliminate double-bookings and manual capacity checks.

Trekkers browse open expeditions and reserve spots against live database availability.

The workflow:

```text
   TREKKER DISCOVERY
           │
           ▼
┌─────────────────────┐
│  FILTER EXPEDITIONS │  (Location & Difficulty)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   SLOT VALIDATION   │  (Real-Time Capacity Check)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  INSTANT BOOKING    │  (Confirmed Reservation)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   TRIP LEDGER       │  (Manage Active / History)
└─────────────────────┘
```

---

### SYSTEM ARCHITECTURE

#### Database Schema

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

#### Project Structure

```text
TrailSync/
├── app.py                  # Application entry point
├── models.py               # SQLAlchemy models & relationships
├── config.py               # Environment & app configuration
├── helpers.py              # Utility & validation functions
├── seed.py                 # Synthetic demo data generator
├── routes/                 # Modular Flask Blueprints
│   ├── auth.py             # Authentication & session lifecycle
│   ├── admin.py            # Admin operations & analytics
│   ├── staff.py            # Guide dashboard & roster management
│   ├── user.py             # Trek discovery & booking engine
│   └── api.py              # RESTful JSON endpoints
├── templates/              # Jinja2 HTML views organized by role
└── static/                 # Custom stylesheets & frontend assets
```

---

### TECHNOLOGY STACK

* **Backend:** Python, Flask (Blueprints), Flask-SQLAlchemy, Werkzeug
* **Frontend:** HTML5, CSS3, Vanilla JavaScript, Jinja2, Bootstrap 5
* **Visualization:** Chart.js
* **Database:** SQLite

---

### ROUTE & API REFERENCE

#### Web Routes

| Module | Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `GET, POST` | `/login` | Public | Authenticate user and start session |
| **Auth** | `GET, POST` | `/register` | Public | Register a new trekker account |
| **Auth** | `GET` | `/logout` | Authenticated | Terminate active session |
| **Admin** | `GET` | `/admin/` | Admin | System statistics and Chart.js visualizations |
| **Admin** | `GET, POST` | `/admin/treks/add` | Admin | Create a new trekking expedition |
| **Admin** | `GET, POST` | `/admin/treks/<id>/edit` | Admin | Edit trek details or assigned guide |
| **Admin** | `POST` | `/admin/treks/<id>/delete` | Admin | Remove a trek record |
| **Admin** | `GET, POST` | `/admin/staff/add` | Admin | Provision a new staff account |
| **Admin** | `POST` | `/admin/users/<id>/toggle` | Admin | Activate or blacklist a user account |
| **Admin** | `GET` | `/admin/bookings` | Admin | View all reservations across treks |
| **Staff** | `GET` | `/staff/` | Staff | View assigned expeditions |
| **Staff** | `GET, POST` | `/staff/trek/<id>` | Staff | Manage participant roster and trek status |
| **User** | `GET` | `/user/dashboard` | User | Active bookings and account overview |
| **User** | `GET` | `/user/treks` | User | Search and filter available treks |
| **User** | `GET` | `/user/treks/<id>` | User | View trek details and slot availability |
| **User** | `POST` | `/user/treks/<id>/book` | User | Book a slot with real-time validation |
| **User** | `GET` | `/user/history` | User | View completed expeditions |

#### REST API Endpoints

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/treks` | Public | Retrieve all currently open treks |
| `GET` | `/api/treks/<id>` | Public | Retrieve metadata for a specific trek |
| `GET` | `/api/users/<id>` | Public | Retrieve public user details |
| `GET` | `/api/bookings/<id>` | Public | Retrieve booking status and details |

---

### QUICK START

```bash
# 1. Clone the repository
git clone https://github.com
cd TrailSync

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Seed demo data (Optional)
python seed.py

# 5. Start the application
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

---

### DEMO CREDENTIALS

If you populated the database using `seed.py`, use these credentials to explore each role:

| Role | Username | Password |
| :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` |
| **Staff** | `staff_alex_1` *(varies)* | `password123` |
| **Trekker** | `trekker_alex_1` *(varies)* | `password123` |

> *Note: `seed.py` generates randomized first names for staff and trekker accounts. Check the Admin panel if the generated usernames differ in your local database.*

---

Built by [Ankush Gupta](https://github.com/ankvsh)
