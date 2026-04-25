# Program 3 — Activity Diagram
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is an Activity Diagram?
- An **Activity Diagram** shows the **step-by-step flow** of a process.
- It is like a flowchart but is more powerful — it can show **parallel activities**, **decision points**, and **start/end states**.
- It helps understand **how a task flows** from beginning to end.

---

## Activity Diagram 1 — Employee Login Process

### Description
This diagram shows what happens when a user (admin or employee) tries to log in.

```plantuml
@startuml
title Activity Diagram: Login Process

start

:User opens the Login Page;
:User enters Username and Password;
:User clicks "Login" button;

:System receives login request;

if (Are the fields empty?) then (Yes)
  :Show error "Please fill all fields";
  stop
else (No)
  :System checks if user exists in database;

  if (User found in database?) then (No)
    :Show error "User not found";
    stop
  else (Yes)
    :System compares entered password\nwith hashed password in database;

    if (Password matches?) then (No)
      :Show error "Incorrect password";
      stop
    else (Yes)
      :System generates JWT Token;
      :System stores token in browser cookie;
      :Identify user role\n(Admin / Manager / Employee / CEO / Accountant);
      :Redirect user to their role-specific Dashboard;
      stop
    endif
  endif
endif

@enduml
```

---

## Activity Diagram 2 — Mark Attendance Process

### Description
This diagram shows the complete flow when an Admin or Manager marks attendance for an employee.

```plantuml
@startuml
title Activity Diagram: Mark Attendance

start

:Admin/Manager opens Attendance Page;
:Admin selects the date;
:Admin selects an employee from the list;
:Admin chooses status\n(Present / Absent / Sick Leave / Paid Leave / Unpaid Leave);

if (Status is "Present"?) then (Yes)
  :Admin enters Check-In Time;
  :Admin enters Check-Out Time;
  :System calculates Working Hours\n(Check-Out Time − Check-In Time);
  :System checks if location is mock/fake;
  if (Mock location detected?) then (Yes)
    :Flag attendance as "Suspicious";
    :Save record with fraud flag;
  else (No)
    :Save attendance record normally;
  endif
else (No — Absent or Leave)
  :Working hours set to 0;
  :Save attendance record;
endif

:System checks for duplicate attendance\n(Same employee, same date);

if (Duplicate found?) then (Yes)
  :Show error "Attendance already marked for this date";
  stop
else (No)
  :Attendance record saved to database;
  :Show success message to Admin;
  stop
endif

@enduml
```

---

## Activity Diagram 3 — Salary Calculation Process

### Description
This is the most important process. It shows how the system automatically calculates an employee's net salary at the end of the month.

```plantuml
@startuml
title Activity Diagram: Calculate Monthly Salary

start

:Admin opens Salary Page;
:Admin selects Employee and Month;
:Admin clicks "Calculate Salary";

:System fetches all Attendance records\nfor the selected employee and month;

if (Attendance records found?) then (No)
  :Show message "No attendance data found";
  stop
else (Yes)
  :Count number of Present days;
  :Sum total working hours;
  :Get employee's Salary Rate and Rate Type\n(per_day or per_hour);

  if (Rate Type is "per_day"?) then (Yes)
    :Gross Salary = Present Days × Daily Rate;
  else (per_hour)
    :Gross Salary = Total Hours × Hourly Rate;
  endif

  :Check for Overtime\n(Hours > Standard 8 hours per day);

  if (Overtime hours exist?) then (Yes)
    :Overtime Pay = Overtime Hours × Overtime Rate;
    :Add Overtime Pay to Gross Salary;
  else (No)
    :No overtime addition;
  endif

  :Fetch all pending Advances\n(isDeducted = false) for the employee;

  if (Pending advances exist?) then (Yes)
    :Total Advance = Sum of all pending advance amounts;
    :Net Salary = Gross Salary − Total Advance;
    :Mark all fetched advances as isDeducted = true;
  else (No)
    :Net Salary = Gross Salary;
  endif

  :Display Salary Summary to Admin\n(Gross Pay, Advance Deduction, Net Pay);

  if (Admin wants to export?) then (Yes — PDF)
    :System generates PDF salary slip using PDFKit;
    :PDF is downloaded to Admin's device;
    stop
  else if (Admin wants to export?) then (Yes — CSV)
    :System generates CSV file using json2csv;
    :CSV file is downloaded;
    stop
  else (No export needed)
    :Process complete;
    stop
  endif
endif

@enduml
```

---

## Activity Diagram 4 — Issue Cash Advance Process

### Description
This diagram shows how an admin issues a cash advance to an employee.

```plantuml
@startuml
title Activity Diagram: Issue Cash Advance

start

:Admin opens Advance Page;
:Admin selects an Employee;
:Admin enters Advance Amount;
:Admin enters Description (optional);
:Admin clicks "Issue Advance";

:System calculates Employee's Expected Salary\n(Based on current month's attendance);

if (Advance Amount > Expected Salary?) then (Yes)
  :Show warning "Advance exceeds expected salary";
  :Ask Admin to confirm override;
  if (Admin confirms?) then (No)
    :Cancel operation;
    stop
  else (Yes)
    :Proceed with advance;
  endif
else (No — Safe amount)
  :Proceed with advance;
endif

:System creates Advance record\n(employee, amount, date, isDeducted = false);
:Save advance to database;
:Show success message "Advance issued successfully";

stop

@enduml
```

---

## Activity Diagram 5 — Employee Self-Service Process

### Description
This shows what an Employee can do after logging into their personal terminal.

```plantuml
@startuml
title Activity Diagram: Employee Self-Service

start

:Employee logs in to their account;
:System validates JWT token;

if (Token valid?) then (No)
  :Redirect to Login page;
  stop
else (Yes)
  :Employee lands on Personal Dashboard;

  fork
    :View My Attendance History;
    :View Monthly Calendar;
  fork again
    :View My Advance Records;
    :Check Advance Status (deducted or pending);
  fork again
    :View My Salary Summary;
    :View Net Pay for the month;
  fork again
    :Open Messaging Hub;
    :Send message to Admin;
    :Wait for Admin reply (real-time polling);
  end fork

  :Employee logs out;
  stop
endif

@enduml
```

---

## Key Symbols Used in Activity Diagrams

| Symbol | Meaning |
|--------|---------|
| Filled black circle | Start point |
| Circle with border | End point |
| Rounded rectangle | Action/Activity |
| Diamond | Decision point (if/else) |
| Horizontal bar (thick) | Fork (start parallel) or Join (end parallel) |
| Arrow | Flow of control |
