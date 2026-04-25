# Program 7 — State Chart Diagram
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is a State Chart Diagram?
- A **State Chart Diagram** shows the **different states** an object can be in during its lifetime.
- It also shows the **events** (triggers) that cause the object to move from one state to another.
- It answers: **"What are all the conditions an object can be in, and when does it change?"**

### Key Symbols
| Symbol | Meaning |
|--------|---------|
| Filled black circle | Initial state (start) |
| Rounded rectangle | State |
| Arrow with label | Transition (event that causes state change) |
| Circle with border | Final state (end) |
| Square brackets `[condition]` | Guard condition (must be true for transition) |

---

## State Chart 1 — Employee Lifecycle States

### Description
This diagram shows all the states an employee goes through from joining the company to leaving.

```plantuml
@startuml
title State Chart: Employee Lifecycle

[*] --> Onboarding : Admin adds new employee

state Onboarding {
  : Admin fills employee form
  : Documents uploaded
  : Account credentials created
}

Onboarding --> Probation : Employee account activated

state Probation {
  : Employee is on trial period
  : Attendance is tracked
  : Salary is calculated but at probation rate
}

Probation --> Active : [Probation period completed successfully]

state Active {
  : Full-time employee
  : Full salary earned
  : Can receive advances
  : Attendance tracked daily
  : Eligible for overtime pay
  : Can send messages
  : Can view salary slips
}

Active --> Probation : [Performance issue → put back on probation]

Active --> Exited : Admin marks employee as Exited\n[Exit reason entered]

state Exited {
  : Employee account deactivated
  : No new attendance can be marked
  : Final salary is calculated
  : Offboarding checklist completed
}

Exited --> [*] : Employee fully offboarded

@enduml
```

### Explanation of Employee States

| State | Meaning | What happens here |
|-------|---------|-------------------|
| **Onboarding** | Newly added to system | Profile created, documents uploaded, account set up |
| **Probation** | Trial period | Attendance tracked, salary at trial rate |
| **Active** | Full-time employee | Full salary, can get advances, full system access |
| **Exited** | Left the company | Account deactivated, final salary calculated |

---

## State Chart 2 — Attendance Record States

### Description
This diagram shows the different states a single attendance record goes through after it is created.

```plantuml
@startuml
title State Chart: Attendance Record

[*] --> Pending : Attendance marked by Admin/Manager\napprovalStatus = "pending"

state Pending {
  : Record saved in database
  : Working hours calculated
  : Waiting for verification
}

Pending --> Approved : Admin approves the attendance\n[approvalStatus = "approved"]

Pending --> Rejected : Admin rejects the attendance\n[approvalStatus = "rejected"]

state Approved {
  : Attendance is valid
  : Will be counted in salary calculation
  : Visible in employee's history
}

state Rejected {
  : Attendance is invalid
  : Will NOT be counted in salary
  : Admin can add a note/reason
}

Approved --> Pending : Admin reopens for correction\n[Rare case]

Rejected --> Pending : Admin reopens for re-review\n[Rare case]

Approved --> [*] : Salary calculated using this record
Rejected --> [*] : Record archived (not counted)

@enduml
```

---

## State Chart 3 — Cash Advance States

### Description
This diagram shows the different states of a cash advance record from issue to deduction.

```plantuml
@startuml
title State Chart: Cash Advance

[*] --> Issued : Admin issues advance to employee\nisDeducted = false

state Issued {
  : Amount recorded in database
  : Linked to employee
  : Pending deduction from salary
  : Visible in employee's advance history
}

Issued --> PendingDeduction : Month-end salary calculation begins

state PendingDeduction {
  : System picks up all advances\nwhere isDeducted = false
  : Advance is included in deduction list
}

PendingDeduction --> Deducted : Salary is finalized\nisDeducted = true

state Deducted {
  : Advance has been deducted from net salary
  : isDeducted = true in database
  : Shown as "Deducted" in advance history
  : Cannot be deducted again
}

Deducted --> [*] : Record archived

@enduml
```

---

## State Chart 4 — User Authentication Session States

### Description
This diagram shows the different states a user session goes through from login to logout.

```plantuml
@startuml
title State Chart: User Authentication Session

[*] --> LoggedOut : User opens the application

state LoggedOut {
  : No JWT token present
  : User sees Login page
  : Cannot access any protected pages
}

LoggedOut --> Authenticating : User enters credentials\nand clicks Login

state Authenticating {
  : Credentials sent to backend
  : Backend validates email and password
  : bcrypt comparison in progress
}

Authenticating --> LoggedOut : [Invalid credentials]\nError message shown

Authenticating --> LoggedIn : [Valid credentials]\nJWT token issued and stored

state LoggedIn {
  : JWT token stored in cookie
  : User can access their dashboard
  : Role-based pages visible
  : Token has expiry time
}

LoggedIn --> TokenExpired : JWT token expires\n[Expiry time reached]

state TokenExpired {
  : Token is no longer valid
  : Any API call returns 401 Unauthorized
  : User is silently redirected to login
}

TokenExpired --> LoggedOut : User sees login page again

LoggedIn --> LoggedOut : User clicks Logout\nToken removed from cookie

LoggedOut --> [*] : Browser closed

@enduml
```

---

## State Chart 5 — Salary Generation States

### Description
This shows the states of the salary generation process for a given month.

```plantuml
@startuml
title State Chart: Monthly Salary Generation

[*] --> NotCalculated : New month begins

state NotCalculated {
  : No salary data for this month
  : Attendance is being collected daily
  : Advances may be issued
}

NotCalculated --> Calculating : Admin clicks "Calculate Salary"\nfor a specific employee and month

state Calculating {
  : System fetches attendance records
  : System fetches pending advances
  : Gross salary being computed
  : Net salary = Gross - Advances
}

Calculating --> Calculated : Calculation completed successfully

Calculating --> Error : [No attendance data found]\nError message shown

Error --> NotCalculated : Admin adds attendance data\nand tries again

state Calculated {
  : Salary summary is ready
  : Gross pay, deductions, net pay visible
  : PDF export is available
  : CSV export is available
  : Advances marked as deducted
}

Calculated --> Exported : Admin exports PDF or CSV

state Exported {
  : Salary slip file generated
  : Downloaded to admin's device
  : Salary process complete for the month
}

Exported --> [*] : Month closed

@enduml
```

---

## Summary of All State Charts

| Object | States | Key Transitions |
|--------|--------|----------------|
| **Employee** | Onboarding → Probation → Active → Exited | Admin actions, time-based events |
| **Attendance** | Pending → Approved / Rejected | Admin approval action |
| **Advance** | Issued → PendingDeduction → Deducted | Salary calculation trigger |
| **User Session** | LoggedOut → Authenticating → LoggedIn → TokenExpired | Login, logout, token expiry |
| **Salary** | NotCalculated → Calculating → Calculated → Exported | Admin trigger, export action |
