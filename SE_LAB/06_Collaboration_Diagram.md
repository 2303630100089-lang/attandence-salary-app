# Program 6 — Collaboration Diagram
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is a Collaboration Diagram?
- A **Collaboration Diagram** (also called a **Communication Diagram** in UML 2.x) shows **how objects are connected and interact** with each other.
- Unlike a Sequence Diagram which focuses on **time order**, a Collaboration Diagram focuses on **structural relationships** between objects.
- Messages are **numbered** to show the order of interactions.
- It answers the question: **"Which objects talk to which objects, and in what order?"**

---

## Key Difference: Collaboration vs Sequence Diagram

| Feature | Sequence Diagram | Collaboration Diagram |
|---------|-----------------|----------------------|
| Focus | Time / Order | Structure / Links |
| Layout | Top to bottom (time axis) | Free-form with numbered messages |
| Best for | Showing flow over time | Showing object relationships |
| Numbering | Not needed (order is visual) | Needed (1, 2, 3...) |

---

## Collaboration Diagram 1 — Login Process

### Objects
- `:LoginPage` — The login UI component
- `:AuthController` — Backend controller that handles authentication
- `:AdminRepository` — Talks to MongoDB for admin data
- `:JWTService` — Generates JWT tokens
- `:CookieStore` — Stores the token in the browser

```plantuml
@startuml
title Collaboration Diagram: Login Process

object ":LoginPage" as LP
object ":AuthController" as AC
object ":AdminRepository" as AR
object ":JWTService" as JWT
object ":CookieStore" as CS

LP --> AC : 1: POST /login { email, password }
AC --> AR : 2: findAdminByEmail(email)
AR --> AC : 3: return Admin object
AC --> AC : 4: bcrypt.compare(password, hash)
AC --> JWT : 5: generateToken(adminId, role)
JWT --> AC : 6: return signed token
AC --> LP : 7: return { token, role, orgId }
LP --> CS : 8: setCookie("token", token)
LP --> LP : 9: redirectToDashboard()

@enduml
```

### Message Flow Explanation
| Step | Message | Description |
|------|---------|-------------|
| 1 | POST /login | Frontend sends login request to backend controller |
| 2 | findAdminByEmail | Controller asks the repository (DB layer) for the admin record |
| 3 | return Admin object | Repository returns admin data from MongoDB |
| 4 | bcrypt.compare | Controller internally compares password hashes |
| 5 | generateToken | Controller asks JWT Service to create a token |
| 6 | return token | JWT Service returns the signed token |
| 7 | return {token, role} | Controller sends response back to frontend |
| 8 | setCookie | Frontend stores token in browser cookie |
| 9 | redirectToDashboard | Frontend redirects user to dashboard |

---

## Collaboration Diagram 2 — Mark Attendance Process

### Objects
- `:AttendancePage` — The attendance UI in the browser
- `:AttendanceController` — Backend controller for attendance
- `:AttendanceRepository` — Talks to MongoDB for attendance data
- `:EmployeeRepository` — Fetches employee data
- `:FirebaseService` — Pushes real-time updates
- `:MongoDB` — The database

```plantuml
@startuml
title Collaboration Diagram: Mark Attendance

object ":AttendancePage" as AP
object ":AttendanceController" as AC
object ":EmployeeRepository" as ER
object ":AttendanceRepository" as AR
object ":FirebaseService" as FB
object ":MongoDB" as DB

AP --> AC : 1: GET /employees (fetch employee list)
AC --> ER : 2: findAllEmployees(orgId)
ER --> DB : 3: query employees collection
DB --> ER : 4: return employees[]
ER --> AC : 5: return employees[]
AC --> AP : 6: return employees[]

AP --> AC : 7: POST /attendance/mark\n{ employeeId, date, status, checkIn, checkOut }

AC --> AC : 8: calculateWorkingHours(checkIn, checkOut)
AC --> AR : 9: checkDuplicate(employeeId, date)
AR --> DB : 10: query attendance\n{ employee, date }
DB --> AR : 11: return null (no duplicate)
AR --> AC : 12: no duplicate found

AC --> AR : 13: save(attendanceRecord)
AR --> DB : 14: insert attendance record
DB --> AR : 15: saved successfully
AR --> AC : 16: return saved record

AC --> FB : 17: updateRealtimeDB(orgId, date, employeeId, status)
FB --> AC : 18: update pushed

AC --> AP : 19: return 201 Created { attendance }
AP --> AP : 20: updateUIBoard()

@enduml
```

### Message Flow Explanation
| Step | Message | Description |
|------|---------|-------------|
| 1-6 | GET employees | Page loads employee list from backend |
| 7 | POST /mark | Admin submits attendance form |
| 8 | calculateWorkingHours | Controller calculates hours internally |
| 9-12 | checkDuplicate | Check if attendance already exists for that day |
| 13-16 | save record | Attendance is saved to MongoDB |
| 17-18 | Firebase update | Real-time board is updated via Firebase |
| 19-20 | UI update | Frontend refreshes the attendance board |

---

## Collaboration Diagram 3 — Calculate Salary Process

### Objects
- `:SalaryPage` — The salary UI
- `:SalaryController` — Backend controller for salary
- `:AttendanceRepository` — Fetches attendance records
- `:AdvanceRepository` — Fetches pending advances
- `:SalaryCalculator` — Internal calculation logic
- `:PDFService` — Generates PDF salary slip

```plantuml
@startuml
title Collaboration Diagram: Calculate Salary

object ":SalaryPage" as SP
object ":SalaryController" as SC
object ":AttendanceRepository" as AR
object ":AdvanceRepository" as ADV
object ":SalaryCalculator" as CALC
object ":PDFService" as PDF
object ":MongoDB" as DB

SP --> SC : 1: POST /salary/calculate\n{ employeeId, month, year }

SC --> AR : 2: getMonthlyAttendance(employeeId, month, year)
AR --> DB : 3: query attendance collection
DB --> AR : 4: return attendance records[]
AR --> SC : 5: return attendance records[]

SC --> ADV : 6: getPendingAdvances(employeeId)
ADV --> DB : 7: query advance collection\n{ employee, isDeducted: false }
DB --> ADV : 8: return advances[]
ADV --> SC : 9: return advances[]

SC --> CALC : 10: calculate(attendance[], advances[], salaryRate, rateType)
CALC --> CALC : 11: compute grossSalary
CALC --> CALC : 12: compute overtimePay
CALC --> CALC : 13: sum totalAdvance
CALC --> CALC : 14: netSalary = gross + overtime - advance
CALC --> SC : 15: return SalaryResult { gross, overtime, advance, net }

SC --> ADV : 16: markAdvancesDeducted(advances[])
ADV --> DB : 17: update isDeducted = true for all
DB --> ADV : 18: updated

SC --> SP : 19: return salary summary

SP --> SC : 20: POST /salary/export-pdf\n{ employeeId, month }
SC --> PDF : 21: generateSlip(employee, salaryResult)
PDF --> SC : 22: return PDF buffer
SC --> SP : 23: send PDF file
SP --> SP : 24: trigger browser download

@enduml
```

---

## Summary of All Collaboration Diagrams

| Diagram | Key Objects | Total Messages | Purpose |
|---------|------------|----------------|---------|
| Login | LoginPage, AuthController, AdminRepo, JWT, Cookie | 9 | Authenticate user and issue token |
| Mark Attendance | AttendancePage, AttendanceController, AttendanceRepo, Firebase | 20 | Record employee daily attendance |
| Calculate Salary | SalaryPage, SalaryController, AttendanceRepo, AdvanceRepo, Calculator, PDF | 24 | Auto-compute and export salary |

---

## How to Read a Collaboration Diagram

1. **Objects** are shown as boxes with `objectName : ClassName` format.
2. **Links** (lines) between objects show which objects communicate.
3. **Messages** are shown on the links with numbers (1, 2, 3...).
4. **The numbers show the sequence** of messages — message 1 happens before message 2.
5. **Return messages** go back from the called object to the caller.
