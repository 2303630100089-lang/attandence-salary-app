# Program 1 — Software Requirements Specification (SRS)
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## 1. Introduction

### 1.1 Purpose
- This document describes the complete software requirements for the **Attendance & Salary Management System**.
- It is written following the **IEEE 830 recommended standard** for SRS documents.
- The purpose is to give a clear picture of what the system must do so that developers, testers, and clients all agree.

### 1.2 Scope
- The system is a **full-stack web and mobile application**.
- It allows an organization to manage its employees, track daily attendance, handle cash advances, and automatically calculate monthly salaries.
- It supports multiple roles: **Admin, CEO, Manager, HR, Accountant, and Employee**.
- Salary slips can be exported as **PDF** or **CSV**.

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Meaning |
|------|---------|
| SRS  | Software Requirements Specification |
| Admin | The super user who manages the whole system |
| Employee | A person whose attendance and salary are tracked |
| Advance | Cash given to an employee before salary day |
| JWT | JSON Web Token (used for secure login) |
| RBAC | Role-Based Access Control |
| orgId | Organization ID (for multi-tenant support) |
| API | Application Programming Interface |

### 1.4 References
- IEEE Std 830-1998 — IEEE Recommended Practice for SRS
- Project README.md
- MongoDB Atlas Documentation
- React 18 Documentation

### 1.5 Overview
- Section 2 gives the overall description of the product.
- Section 3 lists all specific functional and non-functional requirements.

---

## 2. Overall Description

### 2.1 Product Perspective
- The system is a **new, standalone product**.
- It has three parts:
  1. **Frontend** — React 18 web app (also available as Android APK via CapacitorJS)
  2. **Backend** — Node.js + Express REST API
  3. **Database** — MongoDB Atlas (cloud NoSQL database)
- Firebase is used for real-time features (live attendance board, messaging).

### 2.2 Product Functions (Summary)
- **Employee Management** — Add, edit, deactivate employees with their profile, role, and salary details.
- **Attendance Tracking** — Mark daily attendance (Present, Absent, Sick Leave, Paid Leave, Unpaid Leave) with check-in/check-out times.
- **Advance Management** — Issue cash advances; automatically deduct them from monthly salary.
- **Salary Calculation** — Auto-calculate net pay considering days worked, overtime, and advance deductions.
- **Report Export** — Download salary slips as PDF or CSV.
- **Messaging** — Internal chat between employees and admin.
- **Multi-Tenant** — Multiple organizations can use the same system with isolated data (orgId).
- **RBAC** — Different dashboards and permissions for Admin, CEO, Manager, HR, Accountant, and Employee.

### 2.3 User Classes and Characteristics

| User | Description |
|------|-------------|
| **Admin** | Full access. Can do everything. |
| **CEO** | Read-only access to all reports and dashboards. |
| **Manager** | Can mark attendance and view team data. |
| **HR** | Can manage employee profiles and leaves. |
| **Accountant** | Can view and generate salary reports. |
| **Employee** | Can view own attendance, salary, advances, and chat with admin. |

### 2.4 Operating Environment
- **Web Browser**: Chrome, Firefox, Edge (latest versions)
- **Mobile**: Android 8.0 and above (APK via CapacitorJS)
- **Server**: Node.js v16+, hosted on Render.com
- **Frontend Hosting**: Vercel
- **Database**: MongoDB Atlas (cloud)
- **Internet**: Required for all features

### 2.5 Design and Implementation Constraints
- All passwords must be hashed using bcryptjs before storing in the database.
- JWT tokens are used for authentication. Tokens expire after a set time.
- The system must prevent duplicate attendance entries for the same employee on the same date.
- The salary calculation must happen automatically — no manual calculation by admin.

### 2.6 Assumptions and Dependencies
- It is assumed that every employee has a unique phone number and employee ID.
- The system depends on MongoDB Atlas being available.
- Firebase must be configured for real-time features to work.
- Admin must first create an account before any employee can be added.

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### FR-01: User Authentication
- **FR-01.1**: Admin must be able to register with username, email, and password.
- **FR-01.2**: Admin and Employee must be able to log in using valid credentials.
- **FR-01.3**: System must issue a JWT token on successful login.
- **FR-01.4**: System must reject invalid credentials and show an error message.
- **FR-01.5**: System must have a logout function that removes the JWT token.

#### FR-02: Employee Management
- **FR-02.1**: Admin must be able to add a new employee with name, phone, position, salary rate, and rate type.
- **FR-02.2**: Admin must be able to edit employee details.
- **FR-02.3**: Admin must be able to deactivate (soft-delete) an employee.
- **FR-02.4**: System must generate a unique Employee ID automatically.
- **FR-02.5**: Admin must be able to upload a profile photo for an employee.
- **FR-02.6**: Admin must be able to assign roles: employee, manager, or CEO.
- **FR-02.7**: System must support contract types: Full-time, Freelance, Contract, Intern.
- **FR-02.8**: System must track employee lifecycle: Onboarding → Probation → Active → Exited.

#### FR-03: Attendance Management
- **FR-03.1**: Admin or Manager must be able to mark attendance for an employee for a specific date.
- **FR-03.2**: Attendance status options: Present, Absent, Sick Leave, Paid Leave, Unpaid Leave.
- **FR-03.3**: System must record check-in and check-out time.
- **FR-03.4**: System must record working hours automatically from check-in and check-out times.
- **FR-03.5**: System must prevent duplicate attendance for the same employee on the same date.
- **FR-03.6**: System must detect mock/fake GPS location and flag it (fraud detection).
- **FR-03.7**: Attendance can be approved or rejected by an admin.

#### FR-04: Advance Management
- **FR-04.1**: Admin must be able to issue a cash advance to any employee.
- **FR-04.2**: The advance amount and date must be recorded.
- **FR-04.3**: System must automatically deduct the advance from the employee's monthly salary.
- **FR-04.4**: System must prevent over-drafting (advance more than salary).
- **FR-04.5**: Advance status (deducted or not) must be visible.

#### FR-05: Salary Calculation
- **FR-05.1**: System must automatically calculate gross salary based on rate type (per day or per hour) and days/hours worked.
- **FR-05.2**: System must deduct all pending advances from gross salary to get net pay.
- **FR-05.3**: System must calculate overtime pay if working hours exceed standard hours.
- **FR-05.4**: Admin must be able to view salary summary for any month.
- **FR-05.5**: Admin must be able to export salary slips as PDF.
- **FR-05.6**: Admin must be able to export salary data as CSV.

#### FR-06: Messaging
- **FR-06.1**: Employee must be able to send a message to admin.
- **FR-06.2**: Admin must be able to reply to employee messages.
- **FR-06.3**: System must use real-time polling so new messages appear without refreshing.

#### FR-07: Dashboard & Reports
- **FR-07.1**: Dashboard must show total employees, active employees, and estimated monthly payroll.
- **FR-07.2**: Admin must be able to view attendance report for any employee for any month.
- **FR-07.3**: Dashboard statistics must update in real time.

#### FR-08: Multi-Tenant Support
- **FR-08.1**: Each organization must have a unique orgId.
- **FR-08.2**: All data (employees, attendance, advances, salary) must be isolated by orgId.
- **FR-08.3**: One organization must not be able to see another organization's data.

---

### 3.2 Non-Functional Requirements

#### NFR-01: Performance
- The system must load the dashboard in less than **3 seconds** on a standard internet connection.
- The API must respond to any request within **500 milliseconds** under normal load.

#### NFR-02: Security
- All passwords must be **hashed** (bcryptjs, salt factor 10) before saving to the database.
- All protected API routes must require a valid **JWT token**.
- Attendance data must be validated for **mock GPS location fraud**.
- The system must use **HTTPS** for all communication.

#### NFR-03: Reliability
- The system must have **99% uptime**.
- The database (MongoDB Atlas) provides automatic backups.
- Duplicate attendance entries must be **prevented at the database level** (unique index).

#### NFR-04: Usability
- The UI must be **mobile-responsive** (works on phones, tablets, desktops).
- The app must support **dark mode**.
- Key actions (mark attendance, export salary) must be completable in **3 clicks or fewer**.

#### NFR-05: Scalability
- The multi-tenant architecture must support **100+ organizations** without performance degradation.
- The database must support **horizontal scaling** via MongoDB Atlas.

#### NFR-06: Maintainability
- Backend code must follow the **MVC pattern** (Model-View-Controller).
- All routes must be **separated by feature** (attendanceRoutes, salaryRoutes, etc.).
- Environment variables must be used for all sensitive configuration.

#### NFR-07: Portability
- The frontend must run in any modern browser without plugins.
- The Android APK must work on Android 8.0 and above.

---

## 4. External Interface Requirements

### 4.1 User Interfaces
- Clean, minimal UI built with **React 18 + Tailwind CSS**.
- Supports **Table view** and **Card view** for attendance.
- **Calendar view** for monthly attendance trajectory.
- Dark mode toggle available on all pages.

### 4.2 Hardware Interfaces
- No special hardware required.
- GPS/location data is used optionally for attendance geo-fencing.

### 4.3 Software Interfaces
- **MongoDB Atlas** — Cloud database for all persistent data.
- **Firebase** — Real-time database for live features.
- **JWT** — Token-based authentication.
- **PDFKit** — For generating PDF salary slips.
- **json2csv** — For generating CSV exports.

### 4.4 Communication Interfaces
- REST API over **HTTPS**.
- Real-time updates via **Firebase Realtime Database**.

---

## 5. Appendix

### 5.1 To-Be-Implemented Features (Future Scope)
- Biometric attendance integration
- AI-powered attendance anomaly detection
- Leave application by employees (self-service)
- Payroll tax calculation

### 5.2 Document Approval
| Role | Name | Date |
|------|------|------|
| Author | Software Engineer | 2026 |
| Reviewer | Project Lead | 2026 |
| Approver | Client/Organization | 2026 |
