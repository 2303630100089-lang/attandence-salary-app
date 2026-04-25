# Program 5 — Sequence Diagrams (Two Scenarios)
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is a Sequence Diagram?
- A **Sequence Diagram** shows **how objects interact with each other over time** in a specific scenario.
- It shows the **order of messages** passed between objects/components.
- Time flows **from top to bottom**.
- Each object is shown as a **vertical lifeline**.
- Messages between objects are shown as **horizontal arrows**.

---

## Scenario 1 — Admin Login

### Description
This scenario shows the complete message flow when an Admin tries to log in to the system.

### Objects Involved
1. **Admin (Browser)** — The user typing at the browser
2. **Frontend (React App)** — The web application
3. **Backend (Express API)** — The server
4. **Database (MongoDB)** — Where user data is stored
5. **JWT Service** — Generates the login token

```plantuml
@startuml
title Sequence Diagram: Admin Login

actor Admin as A
participant "Frontend\n(React App)" as FE
participant "Backend\n(Express API)" as BE
participant "Database\n(MongoDB)" as DB
participant "JWT Service" as JWT

A -> FE : Opens Login Page
FE --> A : Shows Login Form

A -> FE : Enters email and password\nand clicks "Login"

FE -> BE : POST /api/auth/login\n{ email, password }

BE -> DB : Find admin by email\ndb.findOne({ email })

alt Admin not found in database
  DB --> BE : null (no record found)
  BE --> FE : 401 Unauthorized\n{ message: "User not found" }
  FE --> A : Shows error "User not found"

else Admin found
  DB --> BE : Returns Admin object\n{ email, hashedPassword, role, orgId }

  BE -> BE : Compare entered password\nwith hashed password\n(bcrypt.compare)

  alt Password does not match
    BE --> FE : 401 Unauthorized\n{ message: "Invalid password" }
    FE --> A : Shows error "Invalid password"

  else Password matches
    BE -> JWT : Generate JWT Token\n{ adminId, role, orgId }
    JWT --> BE : Returns signed JWT Token

    BE --> FE : 200 OK\n{ token, role, orgId, username }

    FE -> FE : Stores JWT Token in cookie\n(js-cookie library)

    FE --> A : Redirects to Admin Dashboard
    A -> FE : Sees Dashboard with stats
  end
end

@enduml
```

### Key Points of Scenario 1
- **Step 1**: Admin fills the login form in the browser.
- **Step 2**: Frontend sends a POST request to the backend with email and password.
- **Step 3**: Backend queries MongoDB to find the admin by email.
- **Step 4**: If found, bcrypt compares the entered password with the stored hash.
- **Step 5**: If password matches, JWT Service creates a token.
- **Step 6**: Token is returned to the frontend and stored in a cookie.
- **Step 7**: Admin is redirected to the dashboard.

---

## Scenario 2 — Mark Employee Attendance

### Description
This scenario shows the complete message flow when an Admin marks an employee's attendance for a specific date.

### Objects Involved
1. **Admin (Browser)** — The admin user
2. **Frontend (React App)** — The web application
3. **Backend (Express API)** — The server
4. **Attendance Controller** — Handles attendance logic
5. **Database (MongoDB)** — Stores attendance records
6. **Firebase** — Real-time update for live attendance board

```plantuml
@startuml
title Sequence Diagram: Mark Employee Attendance

actor Admin as A
participant "Frontend\n(React App)" as FE
participant "Backend\n(Express API)" as BE
participant "Attendance\nController" as AC
participant "Database\n(MongoDB)" as DB
participant "Firebase\n(Realtime)" as FB

A -> FE : Opens Attendance Page
FE -> BE : GET /api/attendance?date=today&orgId=xxx\nAuthorization: Bearer <JWT>
BE -> DB : Fetch all employees for orgId
DB --> BE : Returns list of employees
BE --> FE : 200 OK { employees[] }
FE --> A : Shows attendance board with employee list

A -> FE : Selects employee "Ravi Kumar"\nStatus: Present\nCheck-In: 09:00 AM\nCheck-Out: 06:00 PM

FE -> BE : POST /api/attendance/mark\n{ employeeId, date, status: "Present",\n  checkInTime, checkOutTime }\nAuthorization: Bearer <JWT>

BE -> AC : Calls markAttendance(data)

AC -> AC : Calculates working hours\n(checkOut − checkIn = 9 hours)

AC -> AC : Checks for mock GPS location\n(if location provided)

alt Duplicate attendance detected
  AC -> DB : Check if record exists\n(employeeId + date)
  DB --> AC : Returns existing record
  AC --> BE : Error: Duplicate attendance
  BE --> FE : 409 Conflict\n{ message: "Attendance already marked" }
  FE --> A : Shows error toast

else No duplicate
  AC -> DB : Check if record exists\n(employeeId + date)
  DB --> AC : null (no existing record)

  AC -> DB : Insert new Attendance record\n{ employee, date, status, workingHours,\n  checkIn, checkOut, approvalStatus: "pending" }
  DB --> AC : Saved (returns new record)

  AC -> FB : Update Firebase real-time node\n/attendance/orgId/date/employeeId\n{ status: "Present", hours: 9 }
  FB --> AC : Realtime update pushed

  AC --> BE : Returns saved attendance record
  BE --> FE : 201 Created\n{ attendance record }

  FE -> FE : Updates attendance board in UI\n(marks Ravi Kumar as Present)
  FE --> A : Shows success toast "Attendance marked"
  A -> FE : Sees live updated attendance board
end

@enduml
```

### Key Points of Scenario 2
- **Step 1**: Admin opens the attendance page. Frontend fetches today's employee list from the backend.
- **Step 2**: Admin selects an employee, sets status as "Present", and enters check-in/check-out times.
- **Step 3**: Frontend sends the data to the backend via a POST API request (with JWT in header).
- **Step 4**: Attendance Controller calculates working hours automatically.
- **Step 5**: Controller checks for duplicate attendance on the same date.
- **Step 6**: If no duplicate, it saves the attendance record to MongoDB.
- **Step 7**: Firebase real-time database is updated so other users (managers) see the update live.
- **Step 8**: Frontend updates the UI and shows a success message.

---

## Comparison of Both Scenarios

| Feature | Scenario 1 (Login) | Scenario 2 (Mark Attendance) |
|---------|-------------------|------------------------------|
| HTTP Method | POST | GET + POST |
| Objects involved | 5 | 6 (includes Firebase) |
| Error cases | Wrong user, wrong password | Duplicate attendance |
| Database operation | Read (find user) | Read (check duplicate) + Write (save record) |
| Real-time update | No | Yes (via Firebase) |
| JWT required | No (login generates it) | Yes (must be authenticated) |
