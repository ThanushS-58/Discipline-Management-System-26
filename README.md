# 🎓 Discipline Management System

> A centralized, role-based platform designed to digitize discipline workflows, automate escalation processes, and provide real-time monitoring across academic departments.

![Laravel](https://img.shields.io/badge/Laravel-Framework-red)
![PHP](https://img.shields.io/badge/PHP-Backend-blue)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange)
![Bootstrap](https://img.shields.io/badge/Bootstrap-Frontend-purple)
![RBAC](https://img.shields.io/badge/Security-RBAC-green)

---

# 🚀 Overview

The **Discipline Management System (DMS)** is an institutional workflow platform that streamlines the complete lifecycle of student discipline management—from issue reporting and occurrence tracking to departmental escalation, validation, suspension monitoring, and administrative reporting.

The system supports multiple academic stakeholders including **Students, Mentors, Advisors, HODs, Discipline Coordinators, and Higher Authorities**, ensuring secure access through a robust Role-Based Access Control (RBAC) architecture.

---

# ✨ Key Features

### 🔐 Role-Based Access Control (RBAC)

* Multi-level authorization using middleware.
* Department-wise data isolation.
* Secure access for all academic roles.

### 📊 Real-Time Analytics

* Total, Pending, and Closed case tracking.
* Department-wise statistics.
* Year-wise and Issue-wise analytics.
* Semester-based monitoring.

### ⚡ Discipline Workflow Automation

* Discipline record creation and management.
* Automated occurrence tracking.
* Escalation handling across academic roles.
* High-alert incident management.

### 📑 Reporting & Documentation

* Advanced filtering and search.
* Interactive charts and insights.
* Excel and PDF exports.
* Administrative compliance reporting.

### ✅ Validation & Corrections

* Incorrect entry validation.
* Occurrence rollback mechanism.
* Validation audit history.

---

# 🏗️ Workflow Architecture

```text
                    ┌─────────────┐
                    │   Student   │
                    └──────┬──────┘
                           │
                           ▼
                 ┌──────────────────┐
                 │ Faculty / Mentor │
                 │ Creates Record   │
                 └────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │      Advisor      │
                │ Reviews Cases     │
                └────────┬──────────┘
                         │
                         ▼
                ┌───────────────────┐
                │        HOD        │
                │ Department Review │
                └────────┬──────────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ Discipline Coordinator (DC)  │
          │ Validation & Monitoring      │
          └──────────────┬───────────────┘
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
  High Alert      Reports & Analytics  Record Validation
  Management      PDF / Excel Export   Occurrence Correction
                         │
                         ▼
              ┌────────────────────┐
              │ Higher Authority   │
              │ Institution Review │
              └─────────┬──────────┘
                        │
                        ▼
                Suspension Actions
                Strategic Monitoring
                Policy Decisions
```

---

# 🎯 Major Modules

## 📊 Dashboard

* Real-time discipline statistics.
* Department-wise case analysis.
* Issue-wise distribution.
* Date-range filtering.

## 📝 Discipline Management

* Issue Management
* Staff Management
* Timing Management
* High Alert Management

## 🔍 Search Records

* Student-wise discipline history.
* Semester-specific record retrieval.

## ✅ Validation Module

* Correction of invalid entries.
* Automatic occurrence adjustment.
* Validation history maintenance.

## 📄 Reports Module

* Advanced filters.
* Graphical analytics.
* PDF generation.
* Excel exports.

## 🏛️ Higher Authority Module

* Institution-wide monitoring.
* Suspension tracking.
* Student record review.
* Trend analysis and oversight.

---

# 💻 Tech Stack

| Layer          | Technology                  |
| -------------- | --------------------------- |
| Backend        | PHP, Laravel                |
| Frontend       | JavaScript, AJAX, Bootstrap |
| Database       | MySQL                       |
| Authentication | RBAC Middleware             |
| Reporting      | Excel & PDF Export          |
| Analytics      | Interactive Charts          |

---

# 🌟 Highlights

✔ Designed and implemented a secure RBAC architecture across multiple academic roles.

✔ Automated discipline record workflows and escalation handling.

✔ Built dynamic dashboards with real-time analytics.

✔ Developed validation workflows to maintain record accuracy.

✔ Enabled PDF and Excel exports for administrative reporting.

✔ Supported institution-wide monitoring through Higher Authority dashboards.

---

# 📈 Impact

The Discipline Management System modernizes institutional discipline management by reducing manual effort, improving transparency, enabling data-driven decision-making, and providing a scalable framework for monitoring disciplinary activities across departments.

### 🚀 Secure • Scalable • Data-Driven • Institution Ready
