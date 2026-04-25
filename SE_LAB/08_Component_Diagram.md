# Program 8 — Component Diagram
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is a Component Diagram?
- A **Component Diagram** shows the **physical or logical parts (components)** of a system and how they are connected.
- A **component** is a self-contained, replaceable piece of software — like a module, library, service, or file.
- It shows **what components exist** and **which interfaces** they expose or require.
- It answers: **"What are the building blocks of the system and how do they plug together?"**

### Key Symbols
| Symbol | Meaning |
|--------|---------|
| Rectangle with two tabs on left | Component |
| Circle (lollipop) | Provided interface (what it offers) |
| Half-circle (socket) | Required interface (what it needs) |
| Arrow | Dependency between components |
| Large rectangle | Subsystem or package |

---

## System Overview

The system has **three major subsystems**:
1. **Frontend** — React web app (user interface)
2. **Backend** — Node.js/Express REST API server
3. **External Services** — MongoDB, Firebase, Vercel, Render

---

## Component Diagram (Full System)

```plantuml
@startuml
title Component Diagram: Attendance & Salary Management System
skinparam componentStyle rectangle

' ===================== FRONTEND SUBSYSTEM =====================
package "Frontend (React App — Vercel)" {

  component "Login Page\n(React Component)" as LoginPage
  component "Dashboard\n(React Component)" as Dashboard
  component "Attendance Board\n(React Component)" as AttendanceBoard
  component "Salary Page\n(React Component)" as SalaryPage
  component "Employee Management\n(React Component)" as EmpMgmt
  component "Advance Page\n(React Component)" as AdvancePage
  component "Messaging Hub\n(React Component)" as MessagingHub
  component "Auth Context\n(React Context)" as AuthContext
  component "API Service\n(axios client)" as APIService
  component "Firebase Client\n(firebase.js)" as FirebaseClient
  component "PDF Export\n(PDFKit wrapper)" as PDFExport
  component "CSV Export\n(json2csv wrapper)" as CSVExport

  LoginPage --> AuthContext : uses
  Dashboard --> APIService : calls
  AttendanceBoard --> APIService : calls
  AttendanceBoard --> FirebaseClient : listens to realtime
  SalaryPage --> APIService : calls
  SalaryPage --> PDFExport : triggers
  SalaryPage --> CSVExport : triggers
  EmpMgmt --> APIService : calls
  AdvancePage --> APIService : calls
  MessagingHub --> APIService : calls
  MessagingHub --> FirebaseClient : listens to realtime
  AuthContext --> APIService : injects token
}

' ===================== BACKEND SUBSYSTEM =====================
package "Backend (Node.js/Express — Render.com)" {

  component "Express App\n(index.js)" as ExpressApp
  component "Auth Routes\n(/api/auth)" as AuthRoutes
  component "Employee Routes\n(/api/employees)" as EmpRoutes
  component "Attendance Routes\n(/api/attendance)" as AttRoutes
  component "Advance Routes\n(/api/advances)" as AdvRoutes
  component "Salary Routes\n(/api/salary)" as SalRoutes
  component "Dashboard Routes\n(/api/dashboard)" as DashRoutes
  component "Message Routes\n(/api/messages)" as MsgRoutes
  component "Leave Routes\n(/api/leaves)" as LeaveRoutes
  component "Task Routes\n(/api/tasks)" as TaskRoutes

  component "Auth Controller" as AuthCtrl
  component "Employee Controller" as EmpCtrl
  component "Attendance Controller" as AttCtrl
  component "Advance Controller" as AdvCtrl
  component "Salary Controller" as SalCtrl
  component "Dashboard Controller" as DashCtrl
  component "Message Controller" as MsgCtrl

  component "JWT Middleware\n(checkAuth)" as JWTMiddleware
  component "Admin Middleware\n(checkAdmin)" as AdminMiddleware

  component "Employee Model\n(Mongoose Schema)" as EmpModel
  component "Attendance Model\n(Mongoose Schema)" as AttModel
  component "Advance Model\n(Mongoose Schema)" as AdvModel
  component "Admin Model\n(Mongoose Schema)" as AdminModel
  component "Message Model\n(Mongoose Schema)" as MsgModel
  component "Leave Model\n(Mongoose Schema)" as LeaveModel

  component "MongoDB Connection\n(config/db.js)" as DBConn
  component "Firebase Admin SDK\n(syncToFirebase.js)" as FirebaseAdmin
  component "PDF Generator\n(PDFKit)" as PDFGen
  component "CSV Generator\n(json2csv)" as CSVGen
  component "bcryptjs\n(password hashing)" as Bcrypt

  ' Route → Controller connections
  ExpressApp --> AuthRoutes
  ExpressApp --> EmpRoutes
  ExpressApp --> AttRoutes
  ExpressApp --> AdvRoutes
  ExpressApp --> SalRoutes
  ExpressApp --> DashRoutes
  ExpressApp --> MsgRoutes
  ExpressApp --> LeaveRoutes
  ExpressApp --> TaskRoutes

  AuthRoutes --> AuthCtrl
  EmpRoutes --> JWTMiddleware
  EmpRoutes --> EmpCtrl
  AttRoutes --> JWTMiddleware
  AttRoutes --> AttCtrl
  AdvRoutes --> JWTMiddleware
  AdvRoutes --> AdvCtrl
  SalRoutes --> JWTMiddleware
  SalRoutes --> SalCtrl
  DashRoutes --> JWTMiddleware
  DashRoutes --> DashCtrl
  MsgRoutes --> JWTMiddleware
  MsgRoutes --> MsgCtrl

  JWTMiddleware --> AdminMiddleware

  ' Controller → Model connections
  AuthCtrl --> AdminModel
  AuthCtrl --> EmpModel
  AuthCtrl --> Bcrypt
  EmpCtrl --> EmpModel
  AttCtrl --> AttModel
  AttCtrl --> FirebaseAdmin
  AdvCtrl --> AdvModel
  SalCtrl --> AttModel
  SalCtrl --> AdvModel
  SalCtrl --> EmpModel
  SalCtrl --> PDFGen
  SalCtrl --> CSVGen
  MsgCtrl --> MsgModel

  ' Model → Database
  EmpModel --> DBConn
  AttModel --> DBConn
  AdvModel --> DBConn
  AdminModel --> DBConn
  MsgModel --> DBConn
  LeaveModel --> DBConn
}

' ===================== EXTERNAL SERVICES =====================
package "External Services" {
  database "MongoDB Atlas\n(Cloud Database)" as MongoDB
  component "Firebase Realtime DB\n(google)" as Firebase
  component "Vercel\n(Frontend Hosting)" as Vercel
  component "Render.com\n(Backend Hosting)" as Render
}

' Connections to external services
DBConn --> MongoDB : connects
FirebaseAdmin --> Firebase : writes realtime data
FirebaseClient --> Firebase : reads realtime data

' Frontend ↔ Backend
APIService --> ExpressApp : REST API calls (HTTPS)

@enduml
```

---

## Component Descriptions

### Frontend Components

| Component | Purpose |
|-----------|---------|
| **Login Page** | Shows login form. Handles admin and employee login. |
| **Dashboard** | Shows live stats: total employees, payroll estimate, active count. |
| **Attendance Board** | Table/Card view to mark and view attendance. Listens to Firebase for live updates. |
| **Salary Page** | Shows salary summary. Triggers PDF/CSV export. |
| **Employee Management** | Add, edit, deactivate employees. Upload profile photos. |
| **Advance Page** | Issue advances and view advance history. |
| **Messaging Hub** | Chat interface. Uses real-time polling via Firebase. |
| **Auth Context** | Stores logged-in user info (token, role, orgId) across all pages. |
| **API Service** | Axios HTTP client. Automatically adds JWT token to all requests. |
| **Firebase Client** | Connects to Firebase Realtime Database for live features. |
| **PDF Export** | Calls backend to generate and download PDF salary slip. |
| **CSV Export** | Calls backend to generate and download CSV data file. |

### Backend Components

| Component | Purpose |
|-----------|---------|
| **Express App** | Main entry point. Sets up all routes and middleware. |
| **Auth Routes/Controller** | Handles login and registration. Issues JWT tokens. |
| **Employee Routes/Controller** | CRUD operations for employee profiles. |
| **Attendance Routes/Controller** | Mark attendance, approve/reject, get history. |
| **Advance Routes/Controller** | Issue advances, get pending advances. |
| **Salary Routes/Controller** | Calculate salary, export PDF/CSV. |
| **JWT Middleware** | Verifies JWT token on every protected API request. |
| **Admin Middleware** | Checks if the user has admin-level role. |
| **Mongoose Models** | Define the structure of data stored in MongoDB. |
| **MongoDB Connection** | Connects the app to MongoDB Atlas cloud database. |
| **Firebase Admin SDK** | Server-side Firebase connection for writing real-time data. |
| **PDF Generator (PDFKit)** | Creates professional PDF salary slips. |
| **CSV Generator (json2csv)** | Creates CSV export files for data analysis. |
| **bcryptjs** | Hashes passwords before saving. Compares passwords on login. |

---

## Interface Descriptions

| Interface | Provided By | Used By |
|-----------|-------------|---------|
| **REST API (HTTPS)** | Backend Express App | Frontend API Service |
| **Firebase Realtime DB** | Firebase (Google) | Backend Admin SDK (write) + Frontend Client (read) |
| **MongoDB Atlas URI** | MongoDB Atlas | Backend DB Connection |
| **JWT Token** | Auth Controller | All protected routes via JWT Middleware |
| **PDF Buffer** | PDFKit | Salary Controller → Frontend download |
