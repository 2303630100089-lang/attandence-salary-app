# Program 2 — Use Case Diagram
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is a Use Case Diagram?
- A **Use Case Diagram** shows **who uses the system** (actors) and **what they can do** (use cases).
- It gives a high-level picture of the system's functionality.
- It does NOT show how things work internally — only what the system does from the user's point of view.

---

## Actors and Their Roles

### 1. Admin
- **Role**: The most powerful user. Controls the entire system.
- **What they do**: Add/edit/delete employees, mark attendance, issue advances, generate salary reports, export PDFs, manage announcements.

### 2. Manager
- **Role**: Mid-level user. Manages a team.
- **What they do**: Mark attendance for their team, view team reports, approve/reject attendance.

### 3. Employee
- **Role**: The person whose data is being tracked.
- **What they do**: View own attendance, view own salary, chat with admin, view advances.

### 4. CEO
- **Role**: Top management. Read-only access.
- **What they do**: View all dashboards, reports, and organization-wide statistics.

### 5. Accountant
- **Role**: Finance department user.
- **What they do**: View and export salary reports, view advances.

### 6. System (Automatic)
- **Role**: The system itself runs some functions automatically.
- **What it does**: Auto-calculate salary, auto-deduct advances, send real-time updates.

---

## Use Case Diagram (PlantUML)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome

actor Admin
actor Manager
actor Employee
actor CEO
actor Accountant
actor "System (Auto)" as System

rectangle "Attendance & Salary Management System" {

  ' --- Authentication ---
  usecase "Login" as UC1
  usecase "Logout" as UC2
  usecase "Register (Admin)" as UC3

  ' --- Employee Management ---
  usecase "Add Employee" as UC4
  usecase "Edit Employee" as UC5
  usecase "Deactivate Employee" as UC6
  usecase "View Employee Profile" as UC7
  usecase "Assign Role to Employee" as UC8

  ' --- Attendance ---
  usecase "Mark Attendance" as UC9
  usecase "View Attendance History" as UC10
  usecase "Approve/Reject Attendance" as UC11
  usecase "View Monthly Calendar" as UC12

  ' --- Advance ---
  usecase "Issue Cash Advance" as UC13
  usecase "View Advance History" as UC14

  ' --- Salary ---
  usecase "Calculate Salary" as UC15
  usecase "View Salary Report" as UC16
  usecase "Export Salary as PDF" as UC17
  usecase "Export Salary as CSV" as UC18

  ' --- Messaging ---
  usecase "Send Message to Admin" as UC19
  usecase "Reply to Employee Message" as UC20

  ' --- Dashboard ---
  usecase "View Dashboard Stats" as UC21

  ' --- Auto System ---
  usecase "Auto Deduct Advance from Salary" as UC22
  usecase "Detect Mock GPS Location" as UC23
}

' Admin connections
Admin --> UC1
Admin --> UC2
Admin --> UC3
Admin --> UC4
Admin --> UC5
Admin --> UC6
Admin --> UC7
Admin --> UC8
Admin --> UC9
Admin --> UC10
Admin --> UC11
Admin --> UC13
Admin --> UC14
Admin --> UC15
Admin --> UC16
Admin --> UC17
Admin --> UC18
Admin --> UC20
Admin --> UC21

' Manager connections
Manager --> UC1
Manager --> UC2
Manager --> UC9
Manager --> UC10
Manager --> UC11
Manager --> UC12
Manager --> UC21

' Employee connections
Employee --> UC1
Employee --> UC2
Employee --> UC10
Employee --> UC12
Employee --> UC14
Employee --> UC16
Employee --> UC19

' CEO connections
CEO --> UC1
CEO --> UC2
CEO --> UC21
CEO --> UC16
CEO --> UC10

' Accountant connections
Accountant --> UC1
Accountant --> UC2
Accountant --> UC16
Accountant --> UC17
Accountant --> UC18
Accountant --> UC14

' System auto-actions
System --> UC22
System --> UC23
System --> UC15

@enduml
```

---

## Use Case Specifications (Detailed)

---

### UC1 — Login

| Field | Details |
|-------|---------|
| **Use Case Name** | Login |
| **Actor(s)** | Admin, Manager, Employee, CEO, Accountant |
| **Precondition** | User must have a registered account. System must be running. |
| **Post Condition** | User is logged in. JWT token is issued. User is redirected to their dashboard. |
| **Main Flow** | 1. User opens the login page. 2. User enters username/email and password. 3. System checks credentials. 4. If correct, system issues a JWT token. 5. User is redirected to dashboard. |
| **Alternate Flow** | If credentials are wrong → system shows error "Invalid credentials". |
| **Function** | Authenticates the user and gives them access to the system based on their role. |

---

### UC4 — Add Employee

| Field | Details |
|-------|---------|
| **Use Case Name** | Add Employee |
| **Actor(s)** | Admin |
| **Precondition** | Admin must be logged in. Employee must not already exist (unique phone and employee ID). |
| **Post Condition** | A new employee is created and saved in the database. Admin sees confirmation. |
| **Main Flow** | 1. Admin clicks "Add Employee". 2. Admin fills the form (name, phone, position, salary rate, rate type, role). 3. Admin clicks "Save". 4. System validates the data. 5. System generates a unique employee ID. 6. System saves the employee to the database. 7. System shows success message. |
| **Alternate Flow** | If phone number already exists → system shows error "Phone number already registered". |
| **Function** | Creates a new employee record so the system can track their attendance and salary. |

---

### UC9 — Mark Attendance

| Field | Details |
|-------|---------|
| **Use Case Name** | Mark Attendance |
| **Actor(s)** | Admin, Manager |
| **Precondition** | Admin/Manager must be logged in. Employee must exist. Attendance for that employee on that date must NOT already be marked. |
| **Post Condition** | Attendance record is saved in the database. Working hours are calculated. |
| **Main Flow** | 1. Admin/Manager opens the Attendance page. 2. Selects the date. 3. Selects employee. 4. Chooses status (Present/Absent/Leave). 5. Enters check-in and check-out time (if Present). 6. System calculates working hours. 7. System saves the record. |
| **Alternate Flow** | If attendance already marked for that date → system shows error "Duplicate attendance not allowed". |
| **Function** | Records whether an employee worked on a given day and for how many hours. This data is used for salary calculation. |

---

### UC13 — Issue Cash Advance

| Field | Details |
|-------|---------|
| **Use Case Name** | Issue Cash Advance |
| **Actor(s)** | Admin |
| **Precondition** | Admin must be logged in. Employee must be active. Advance amount must not exceed employee's expected salary. |
| **Post Condition** | Advance record is saved. The advance will be auto-deducted from next salary. |
| **Main Flow** | 1. Admin opens the Advance page. 2. Selects employee. 3. Enters the advance amount. 4. Enters description (optional). 5. Clicks "Issue Advance". 6. System saves the advance record with `isDeducted = false`. |
| **Alternate Flow** | If advance exceeds salary → system shows warning "Over-draft limit reached". |
| **Function** | Records that cash was given to the employee in advance so it can be deducted from their monthly salary. |

---

### UC15 — Calculate Salary

| Field | Details |
|-------|---------|
| **Use Case Name** | Calculate Salary |
| **Actor(s)** | Admin, System (Auto) |
| **Precondition** | Attendance must be marked for the month. Any advances must be recorded. |
| **Post Condition** | Net salary is calculated. Advance is marked as `isDeducted = true`. Salary slip is ready. |
| **Main Flow** | 1. Admin opens Salary page and selects the month. 2. System fetches attendance records for the month. 3. System calculates gross pay (days worked × daily rate OR hours worked × hourly rate). 4. System adds overtime pay if applicable. 5. System deducts pending advances. 6. System shows net pay to Admin. |
| **Alternate Flow** | If no attendance records found → system shows "No attendance data for this month". |
| **Function** | Automatically computes how much each employee should be paid for the month. |

---

### UC17 — Export Salary as PDF

| Field | Details |
|-------|---------|
| **Use Case Name** | Export Salary as PDF |
| **Actor(s)** | Admin, Accountant |
| **Precondition** | Salary must be calculated for the selected month. User must be logged in. |
| **Post Condition** | A professional PDF salary slip is downloaded to the user's device. |
| **Main Flow** | 1. Admin/Accountant opens Salary page. 2. Selects employee and month. 3. Clicks "Export PDF". 4. System uses PDFKit to generate a formatted salary slip. 5. File is downloaded automatically. |
| **Alternate Flow** | If salary not calculated → system shows "Please calculate salary first". |
| **Function** | Produces a printable, professional salary slip for the employee. |

---

### UC19 — Send Message to Admin

| Field | Details |
|-------|---------|
| **Use Case Name** | Send Message to Admin |
| **Actor(s)** | Employee |
| **Precondition** | Employee must be logged in. |
| **Post Condition** | Message is saved in the database. Admin can see it on their message panel. |
| **Main Flow** | 1. Employee opens the Message page. 2. Types a message. 3. Clicks "Send". 4. System saves the message with sender, receiver, and timestamp. 5. Admin sees the message through real-time polling. |
| **Alternate Flow** | If the message is empty → system shows "Cannot send empty message". |
| **Function** | Allows employees to communicate with management without leaving the app. |

---

### UC22 — Auto Deduct Advance from Salary

| Field | Details |
|-------|---------|
| **Use Case Name** | Auto Deduct Advance from Salary |
| **Actor(s)** | System (Auto) |
| **Precondition** | Salary calculation must be triggered. Employee must have pending advances (`isDeducted = false`). |
| **Post Condition** | All pending advances are summed and deducted from gross salary. All deducted advances are marked `isDeducted = true`. |
| **Main Flow** | 1. System fetches all advances for the employee where `isDeducted = false`. 2. System sums the total advance amount. 3. System subtracts total advance from gross salary to get net pay. 4. System marks all those advances as `isDeducted = true`. |
| **Alternate Flow** | If no advances pending → deduction is zero. |
| **Function** | Ensures employees are not overpaid by automatically deducting any cash they already received. |
