# Clinova – Clinic Management System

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
7. [My Contributions](#my-contributions)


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
- **Billing**: invoices,full payments (cash / card / UPI), audit log entries.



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

**Login**

<img width="1900" height="1042" alt="Screenshot 2026-12-13 181643" src="https://github.com/user-attachments/assets/3720f0da-b2d0-4997-aa2f-6b2021416d5d" />

**Reception dashboard**

<img width="1908" height="1015" alt="Screenshot 2026-12-13 181713" src="https://github.com/user-attachments/assets/3d8d729e-3d99-4e8f-9efc-2ff132243eef" />

**Patient registration**

<img width="1908" height="1041" alt="Screenshot 2026-12-13 182108" src="https://github.com/user-attachments/assets/0301ed26-d1d2-4b6c-84a9-515b12f9e6d9" />

**Registration complete**

<img width="1908" height="1020" alt="Screenshot 2026-12-13 182118" src="https://github.com/user-attachments/assets/7345eada-5bfb-4f89-be2d-498558315287" /><img width="1908" height="1041" alt="Screenshot 2026-12-13 182130" src="https://github.com/user-attachments/assets/e794dd17-e2e2-4fd2-9e1e-0bd2c4853b55" />

**Slot selection**

<img width="1908" height="1023" alt="Screenshot 2026-12-13 182159" src="https://github.com/user-attachments/assets/46f31273-0b27-4ad6-945f-067678d15457" />
<img width="1908" height="1022" alt="Screenshot 2026-12-13 182222" src="https://github.com/user-attachments/assets/1cf2f304-47c8-4b1f-be65-e6a5b0811ebc" />

**Booking confirmed**
<img width="1908" height="1023" alt="Screenshot 2026-12-13 182234" src="https://github.com/user-attachments/assets/5744c506-7c5c-4a67-acb5-efd54405dc52" /><img width="1908" height="1030" alt="Screenshot 2026-12-13 182305" src="https://github.com/user-attachments/assets/64151dc8-925a-49f6-8901-8eab1526613c" />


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

## My Contributions

**Role:** Full-stack developer – Receptionist module

**Stack used:** React, TanStack Query, Django REST Framework, MySQL

### Backend (`cms_recepapp`)
- Designed and implemented REST APIs for patients, appointments, bills and payments.
- Implemented patient registration with server-side validation, duplicate detection, automatic MRN generation and guardian details for minors.
- Built appointment scheduling logic: slot generation, slot board, walk-in slot allocation and prior booking.
- Implemented appointment lifecycle actions: check-in, no-show and cancellation.
- Built billing and payment management: bill creation, payment collection (cash / card / UPI) and refunds.
- Applied role-based access so only receptionist users can use these endpoints.

### Frontend (`frontend-react`, reception pages)
- Developed the patient directory and registration workflow with confirmation and MRN display.
- Developed the multi-step appointment booking wizard (patient → doctor → mode & slot → review & confirm).
- Developed the appointments and billing screens, connected to the API using TanStack Query.

Paste panna:

GitHub-la README.md-ai open panni Edit (pencil) click pannunga.
Ctrl + A pannitu, ellathayum delete pannunga.
Mela irukkura block-kulla irukkara content-ai mattum paste pannunga. Mela, kizha irukkura 4 backticks lines-ai vittudunga.
Commit pannunga.

Idhula "My Contributions" heading ippo ## My Contributions nu irukku, atharku munnadi ethuvum fence illa. Atha anchor link work aagum.

Commit pannitu "Preview" illa, repo main page-la link click pannunga. Preview tab-la anchor links work aagaadhu.
