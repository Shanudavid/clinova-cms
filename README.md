<img width="1908" height="1023" alt="Screenshot 2026-12-13 182234" src="https://github.com/user-attachments/assets/c7c4f839-c1d6-4414-8e16-f54325806b8d" /><img width="1900" height="1042" alt="Screenshot 2026-12-13 181643" src="https://github.com/user-attachments/assets/7855c260-6163-4b77-b625-bdee9501f68e" /># Clinova – Clinic Management System

A collaborative full-stack web application for running a small clinic: patient registration, appointment scheduling with token queues, billing and payments, plus doctor, pharmacy, laboratory and admin workflows.

> **Project type:** Collaborative group project (forked from the team repository).
> **My focus:** the **Receptionist module** – see [My Contributions](#my-contributions).

<!-- Add a hero screenshot here once you have one: ![Clinova dashboard](docs/screenshots/reception-dashboard.png) -->

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Features](#features)
3. [Technologies Used](#technologies-used)
4. [Application Screenshots](#application-screenshots)
5. [Project Structure](#project-structure)
6. [Installation and Setup](#installation-and-setup)


---

## Project Overview
Clinova is a role-based clinic management system. Each staff member logs in and sees only the screens for their role:

| Role | Responsibility |
|------|----------------|
| Receptionist | Register patients, book appointments, issue tokens, collect fees, manage bills |
| Doctor | View schedule and patients, consultations, prescriptions, lab orders |
| Pharmacist | Prescription queue, inventory, purchases, suppliers, stock alerts |
| Lab technician | Test queue, results, catalogue, lab billing |
| Admin | Staff, users, departments, settings, reports, audit log |

The backend exposes a REST API (Django REST Framework, JWT authentication) and the React frontend consumes it.

## Features

### Receptionist module
- **Patient registration** with server-side pre-check, duplicate detection (same name + date of birth / phone), automatic MRN (`CLN-YYYY-XXXX`), guardian details required for patients under 18, and registration fee billed and paid in one step.
- **Appointment booking wizard** – patient → doctor → mode & slot → payment → token.
  - **Walk-in**: next free slot and token are allocated automatically.
  - **Prior booking**: pick a date and a free slot from the live slot board.
- **Slot release after cancellation** – a cancelled (or no-show) appointment frees its doctor/date/time slot immediately; the slot is bookable again if the doctor is available and the time is still in the future. The cancelled appointment and its payment history are kept.
- **Backend availability re-check** on every save path, with a per-doctor row lock, to prevent double booking.
- **Check-in** (same day, fee must be paid), **no-show** (after a 15-minute grace period), **cancel with optional refund**.
- **Billing**: invoices, partial/full payments (cash / card / UPI), bill cancellation with refund, audit log entries.

### Other modules
Doctor, pharmacy, lab and admin features – see [Project Status](#project-status-and-future-enhancements) for what is currently implemented in the React frontend.

## Technologies Used

| Component | Technology |
|-----------|------------|
| Frontend | React 19, Vite, React Router, TanStack Query (React Query), Axios |
| Backend | Python, Django 6.1, Django REST Framework |
| Authentication | JWT (`djangorestframework-simplejwt`) |
| Database | MySQL (`mysqlclient`) |
| Configuration | `python-decouple` (`.env` file) |
| API style | REST / JSON |
| Version control | Git and GitHub |

## Application Screenshots
Screenshots live in [`docs/screenshots/`](docs/screenshots/). Use demo data only – no real patient information or credentials.

| Login | Reception dashboard |
|-------|---------------------|
| ![Login]("C:\Users\djs22\OneDrive\Pictures\Screenshots\Screenshot 2026-12-13 181643.png") | ![Dashboard]("C:\Users\djs22\OneDrive\Pictures\Screenshots\Screenshot 2026-12-13 181713.png") |

| Patient registration | Appointment booking |
|----------------------|---------------------|
| ![Registration]("C:\Users\djs22\OneDrive\Pictures\Screenshots\Screenshot 2026-12-13 182108.png")("C:\Users\djs22\OneDrive\Pictures\Screenshots\Screenshot 2026-12-13 182118.png") | ![Booking]("C:\Users\djs22\OneDrive\Pictures\Screenshots\Screenshot 2026-12-13 182159.png")("C:\Users\djs22\OneDrive\Pictures\Screenshots\Screenshot 2026-12-13 182222.png") (<img width="1908" height="1023" alt="Screenshot 2026-12-13 182234" src="https://github.com/user-attachments/assets/9e2a9f22-2848-4a25-aa4f-e44ead4c96a5" />
)("C:\Users\djs22\OneDrive\Pictures\Screenshots\Screenshot 2026-12-13 182305.png")|

## Project Structure
```
clinova-cms/
├── back-end/
│   ├── requirements.txt
│   ├── .env.example
│   └── cms_proj/
│       ├── manage.py
│       ├── cms_proj/          # Django settings and root URLs
│       ├── cms_backendapp/    # Auth, staff, departments, settings, audit, dashboards, seed_demo command
│       ├── cms_recepapp/      # Receptionist: patients, appointments, bills, payments
│       ├── cms_doctorapp/     # Doctor: consultations, prescriptions, lab orders
│       ├── cms_pharmapp/      # Pharmacy
│       ├── cms_labapp/        # Laboratory
│       └── cms_adminapp/      # Admin
├── frontend-react/            # React + Vite frontend (connected to the API)
│   └── src/ (api, auth, components, pages, styles, utils)
├── front-end/                 # Original HTML/JS prototype (mock data, not connected to the API)
└── docs/                      # Progress tracker, API contract, known issues
```

## Installation and Setup

### Prerequisites
- Python 3.12 or newer (the project pins Django 6.1)
- Node.js and npm
- MySQL server (running locally)
- Git

### 1. Clone
```bash
git clone https://github.com/Shanudavid/clinova-cms.git
cd clinova-cms
```

### 2. Backend
```bash
cd back-end

# create and activate a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux

pip install -r requirements.txt
```

> `requirements.txt` is saved as UTF-16. If `pip` cannot read it, re-save it as UTF-8 first.

**Database:** create an empty MySQL database (default name `cms_db`), then configure credentials:
```bash
copy .env.example .env         # Windows   (cp .env.example .env on macOS / Linux)
```
Edit `.env` and set `SECRET_KEY`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (and `DB_HOST` / `DB_PORT` if different). Optionally set `TIME_ZONE` (default `Asia/Kolkata`).

**Never commit `.env`** – it is already git-ignored.

```bash
cd cms_proj
python manage.py migrate
python manage.py seed_demo     # loads demo staff, patients and appointments
python manage.py runserver
```
The API runs at `http://127.0.0.1:8000/`.

### 3. Frontend
```bash
cd frontend-react
copy .env.example .env         # Windows   (cp .env.example .env on macOS / Linux)
npm install
npm run dev
```
Open the URL printed by Vite (normally `http://localhost:5173`). Check `.env` so the API base URL points at your running backend.

### 4. Run the backend tests
```bash
cd back-end/cms_proj
python manage.py test cms_recepapp
```
