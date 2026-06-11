<div align="center">

  <h1>LireO</h1>
  <p><strong>University Library Management System — Full Stack</strong></p>

  <p>
    <img src="https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat-square&logo=php&logoColor=white" />
    <img src="https://img.shields.io/badge/MySQL-5.7+-4479A1?style=flat-square&logo=mysql&logoColor=white" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
    <img src="https://img.shields.io/badge/Apache-2.4+-CA2136?style=flat-square&logo=apache&logoColor=white" />
    <img src="https://img.shields.io/badge/Version-1.0.0-28a745?style=flat-square" />
    <img src="https://img.shields.io/badge/License-Open_Source-blue?style=flat-square" />
    <img src="https://img.shields.io/badge/Status-Complete-success?style=flat-square" />
  </p>

  <p>
    <em>A complete web application for intelligent university library management — loans, reservations, catalogue, and administration in one place.</em>
  </p>

  <p>
    <b>PHP Files:</b> 22 &nbsp;•&nbsp;
    <b>DB Tables:</b> 10 &nbsp;•&nbsp;
    <b>API Endpoints:</b> 8+ &nbsp;•&nbsp;
    <b>Lines of Code:</b> ~3,500+
  </p>

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Architecture](#architecture)
4. [Database](#database)
5. [Security](#security)
6. [Getting Started](#getting-started)
7. [Usage](#usage)
8. [Stack](#stack)
9. [Troubleshooting](#troubleshooting)
10. [Roadmap](#roadmap)

---

## Overview

University libraries often suffer from tedious manual management — static Excel files, paper-based loan tracking, and no real-time visibility over the catalogue.

**LireO** is a production-ready web application that fully digitalises university library management. It exposes a dedicated interface for administrators (full CRUD, statistical dashboard, extension management) and an intuitive student space (search, borrowing, reservation, history) — all secured by a robust authentication system built on BCRYPT and PDO.

---

## Features

### Authentication & Access Control
- Secure login with **BCRYPT** password hashing
- Secure PHP session management
- **RBAC** — Role-Based Access Control (Admin / Student)
- Student account activation workflow managed by admin

### Admin Space

| Feature | Detail |
|---|---|
| Dashboard | Real-time statistics (books, loans, students) |
| Student management | Create, edit, delete, and activate accounts |
| Book management | Full CRUD + category management |
| Loan management | Record returns and track active loans |
| Extensions | Approve or reject student extension requests |

### Student Space

| Feature | Detail |
|---|---|
| Search | By title, author, or category |
| Borrow | Immediate if the book is available (14-day period) |
| Reserve | Automatic queue if the book is unavailable |
| History | All past loans accessible at any time |
| Profile | Edit personal information |

---

## Architecture

```
bib_full_project/
├── public/
│   ├── index.php               # Main redirect
│   ├── login.php               # Login
│   ├── register.php            # Registration / Activation
│   ├── logout.php              # Logout
│   ├── assets/css/style.css    # Global styles
│   ├── admin/
│   │   ├── dashboard.php       # Admin dashboard
│   │   ├── students_management.php
│   │   ├── books_management.php
│   │   └── loans_management.php
│   └── students/
│       ├── dashboard.php       # Student dashboard
│       ├── books.php           # Catalogue & borrowing
│       ├── profile.php
│       └── history.php
├── includes/
│   ├── db.php                  # Database configuration
│   └── auth.php                # Authentication system
├── api/
│   ├── admin/
│   │   ├── student_management.php
│   │   ├── book_crud.php
│   │   └── loan_management.php
│   ├── books/
│   │   ├── search.php
│   │   └── get_one.php
│   └── emprunt/
│       ├── request_borrow.php
│       └── request_reserve.php
├── library.sql                 # Full database schema
├── .env.example
├── README.md
└── INSTALLATION.md
```

---

## Database

The schema includes **10 tables** covering the full business domain:

```
┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│    admin    │     │   etudiant  │     │   categorie  │
└─────────────┘     └──────┬──────┘     └──────┬───────┘
                           │                   │
              ┌────────────┼──────────┐         │
              ▼            ▼          ▼         ▼
         ┌─────────┐  ┌────────┐  ┌──────────────┐
         │ emprunt │  │reserver│  │    livre     │
         └────┬────┘  └────────┘  └──────┬───────┘
              │                          │
    ┌─────────┴──────────┐     ┌─────────┴────────┐
    ▼                    ▼     ▼                  ▼
┌──────────────┐   ┌─────────┐ ┌─────────┐ ┌──────────┐
│ prolongation │   │ sanction│ │posseder │ │ message  │
└──────────────┘   └─────────┘ └─────────┘ └──────────┘
```

| Table | Role |
|---|---|
| `admin` | Administrator accounts |
| `etudiant` | Student accounts and data |
| `livre` | Book catalogue |
| `categorie` | Book categories |
| `posseder` | Book ↔ Category relationship |
| `emprunt` | Loan history |
| `reserver` | Reservation queue |
| `prolongation` | Extension requests |
| `sanction` | Sanctions (optional module) |
| `message` | Internal messaging (optional module) |

### Core Flows

**Authentication flow**
```
Admin creates student account
        ↓
Student receives credentials
        ↓
Account activated via register.php
        ↓
Login → Student dashboard
```

**Borrowing flow**
```
Student searches for a book
        ↓
   Book available?
   ┌────┴────┐
  YES       NO
   │         │
   ▼         ▼
 Borrow   Reserve
 14 days  (queue)
   │
   ▼
Admin records the return
```

---

## Security

| Mechanism | Implementation |
|---|---|
| Password hashing | `PASSWORD_BCRYPT` via `password_hash()` |
| SQL injection prevention | 100% PDO prepared statements |
| Session management | Secure PHP sessions |
| Access control | RBAC — Admin / Student guards |
| Email validation | `FILTER_VALIDATE_EMAIL` |
| Input sanitisation | `htmlspecialchars()` on all user input |
| CSRF protection | To be added depending on deployment exposure |

---

## Getting Started

**Prerequisites:** PHP 7.4+ · MySQL 5.7+ · Apache 2.4+ with `mod_rewrite` enabled

```bash
# 1. Clone or extract the project
unzip bib_full_project-complete.zip
cd bib_full_project

# 2. Import the database
mysql -u root -p < library.sql

# 3. Configure database credentials
#    Edit includes/db.php with your parameters

# 4. Access the application
http://localhost/bib_full_project/public/login.php
```

**Default admin credentials**
```
Email    : admin@test.com
Password : admin123
```

> Change these credentials immediately on first login in any production environment.

### Production Deployment Checklist

- [ ] Update database credentials in `includes/db.php`
- [ ] Change the default admin email and password
- [ ] Disable PHP debug mode
- [ ] Enable HTTPS (SSL certificate)
- [ ] Configure automatic MySQL backups
- [ ] Set correct file permissions (`chmod 755` for directories)
- [ ] Test all forms and API endpoints
- [ ] Add CSRF protection if publicly exposed

---

## Usage

**Creating a student account**
1. Log in as **admin**
2. Go to **Student Management**
3. Click **Add Student** and enter the academic email
4. The student receives credentials and activates the account via `register.php`

**Recording a loan**
1. The student searches for a book from their space
2. They click **Borrow** (if available) or **Reserve**
3. The admin confirms the return from **Loan Management**

**Approving an extension**
1. The student submits a request from their loan history
2. The admin approves or rejects it from the dashboard

---

## Stack

| Layer | Technologies |
|---|---|
| Backend | PHP 7.4+, PDO |
| Database | MySQL 5.7+ |
| Frontend | HTML5, CSS3, Tailwind CSS |
| JavaScript | Vanilla JS, Fetch API |
| Server | Apache 2.4+, `.htaccess` |

---

## Troubleshooting

| Problem | Solution |
|---|---|
| 404 on pages | Check folder structure and confirm `mod_rewrite` is active |
| Database connection error | Verify credentials in `includes/db.php` |
| Images not displayed | Create the `public/assets/images/books/` directory |
| Session not persisted | Restart Apache and check `session.save_path` |
| Blank page | Enable `display_errors` in dev: `ini_set('display_errors', 1)` |

---

## Roadmap

- [x] Full MVC architecture with role-based middleware guards
- [x] Dual Admin / Student interface on a single application
- [x] AJAX-powered borrowing and reservation workflow
- [x] Loan lifecycle with extension request management
- [x] Admin panel with statistics, CRUD, and user management
- [ ] Automatic email notifications for overdue returns
- [ ] Fine management system (table + admin interface)
- [ ] PDF / Excel export for dashboard statistics
- [ ] Documented REST API (Swagger / OpenAPI)
- [ ] Advanced search with multi-filter and pagination
- [ ] Improved mobile-first layout (PWA)
- [ ] Audit logs — full traceability of admin actions
- [ ] LDAP integration for university directory authentication

---

## For Developers

**Adding a new feature**

```
1. Create the DB table if needed     →  library.sql
2. Create the API endpoint           →  api/<module>/action.php
3. Create the corresponding UI page  →  public/<role>/page.php
4. Add the link in the dashboard     →  public/<role>/dashboard.php
```

**Example — Adding fine management:**
```
1. Add table `amende` in library.sql
2. Create api/admin/penalty_management.php
3. Create public/admin/penalties.php
4. Add the link in public/admin/dashboard.php
```

**Learning points covered by this project**
- Simple MVC architecture with native PHP
- REST API without a framework
- Secure authentication (BCRYPT + Sessions)
- CRUD with PDO and prepared statements
- JavaScript Fetch API for asynchronous calls
- Tailwind CSS for rapid UI styling

---

## License

Open source — free to use, modify, and distribute.

---

<div align="center">
  <sub>Built for intelligent university library management.</sub>
</div>
