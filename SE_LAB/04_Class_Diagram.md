# Program 4 — Class Diagram (Weak and Strong Classes)
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is a Class Diagram?
- A **Class Diagram** shows the **structure** of the system by showing all the **classes**, their **attributes** (data), their **methods** (functions), and the **relationships** between them.
- It is the backbone of Object-Oriented Design.

---

## Strong Classes vs Weak Classes

### Strong Class (Independent Entity)
- A strong class **can exist on its own**.
- It does not depend on any other class to exist.
- Example: **Employee** — an employee exists independently. You don't need an attendance record for an employee to exist.

### Weak Class (Dependent Entity)
- A weak class **cannot exist without** its parent (strong) class.
- It depends on another class to give it meaning.
- Example: **Attendance** — an attendance record cannot exist without an Employee. If the employee is deleted, the attendance has no meaning.

---

## Identified Classes

### Strong Classes (Independent)
| Class | Reason |
|-------|--------|
| **Admin** | Exists independently. Is the root user of the system. |
| **Employee** | Exists independently. Has its own profile, role, salary. |
| **Organization** | Exists independently. Identified by `orgId`. |

### Weak Classes (Dependent)
| Class | Depends On | Reason |
|-------|-----------|--------|
| **Attendance** | Employee | Cannot exist without an employee reference. |
| **Advance** | Employee | An advance only makes sense for a specific employee. |
| **Salary** | Employee, Attendance, Advance | Calculated from employee's attendance and advances. |
| **Message** | Employee, Admin | A message must have a sender and receiver. |
| **Task** | Employee | A task is assigned to an employee. |
| **Leave** | Employee | A leave request belongs to an employee. |
| **Training** | Employee | Training is assigned to an employee. |
| **Announcement** | Admin | Announcements are created by admin for the org. |
| **Gamification** | Employee | Points and badges belong to an employee. |
| **Document** | Employee | Documents are attached to an employee's profile. |

---

## Class Diagram (PlantUML)

```plantuml
@startuml
title Class Diagram: Attendance & Salary Management System
skinparam classAttributeIconSize 0

' ============== STRONG CLASSES ==============

class Admin {
  - _id : ObjectId
  - username : String
  - email : String
  - password : String (hashed)
  - role : String <<admin|ceo|manager|accountant>>
  - orgId : String
  - profilePhoto : String
  - profileBackground : String
  - theme : String
  - createdAt : Date
  - updatedAt : Date
  --
  + register() : Admin
  + login(email, password) : JWT_Token
  + logout() : void
  + updateProfile() : Admin
  + matchPassword(password) : Boolean
}

class Employee {
  - _id : ObjectId
  - employeeId : String <<unique>>
  - name : String
  - phone : String <<unique>>
  - email : String
  - password : String (hashed)
  - address : String
  - position : String
  - salaryRate : Number
  - rateType : String <<per_day|per_hour>>
  - role : String <<employee|manager|ceo>>
  - orgId : String
  - active : Boolean
  - contractType : String
  - contractEndDate : Date
  - status : String <<Onboarding|Probation|Active|Exited>>
  - kycVerified : Boolean
  - joiningDate : Date
  - exitDate : Date
  - exitReason : String
  - theme : String
  - profilePhoto : String
  --
  + addEmployee(data) : Employee
  + editEmployee(id, data) : Employee
  + deactivateEmployee(id) : void
  + matchPassword(password) : Boolean
  + getProfile() : Employee
}

' ============== WEAK CLASSES ==============

class Attendance {
  - _id : ObjectId
  - employee : ObjectId <<FK→Employee>>
  - date : Date
  - status : String <<Present|Absent|Sick Leave|Paid Leave|Unpaid Leave>>
  - workingHours : Number
  - checkInTime : Date
  - checkOutTime : Date
  - location : Location
  - ipAddress : String
  - deviceInfo : String
  - isMockLocation : Boolean
  - approvalStatus : String <<pending|approved|rejected>>
  - approvedBy : ObjectId <<FK→Admin>>
  - orgId : String
  --
  + markAttendance(employeeId, data) : Attendance
  + getMonthlyAttendance(employeeId, month) : List<Attendance>
  + approveAttendance(id) : Attendance
  + rejectAttendance(id) : Attendance
  + calculateWorkingHours() : Number
}

class Location {
  - latitude : Number
  - longitude : Number
  - address : String
}

class Advance {
  - _id : ObjectId
  - employee : ObjectId <<FK→Employee>>
  - amount : Number
  - date : Date
  - description : String
  - isDeducted : Boolean
  --
  + issueAdvance(employeeId, amount) : Advance
  + getPendingAdvances(employeeId) : List<Advance>
  + markDeducted(id) : Advance
}

class Salary {
  - employeeId : ObjectId <<FK→Employee>>
  - month : Number
  - year : Number
  - totalDaysWorked : Number
  - totalHoursWorked : Number
  - grossSalary : Number
  - overtimePay : Number
  - totalAdvanceDeducted : Number
  - netSalary : Number
  --
  + calculateSalary(employeeId, month, year) : Salary
  + exportPDF() : File
  + exportCSV() : File
}

class Message {
  - _id : ObjectId
  - sender : ObjectId <<FK→Employee|Admin>>
  - receiver : ObjectId <<FK→Employee|Admin>>
  - content : String
  - timestamp : Date
  - isRead : Boolean
  --
  + sendMessage(senderId, receiverId, content) : Message
  + getMessages(userId) : List<Message>
  + markRead(id) : Message
}

class Leave {
  - _id : ObjectId
  - employee : ObjectId <<FK→Employee>>
  - leaveType : String
  - startDate : Date
  - endDate : Date
  - reason : String
  - status : String <<pending|approved|rejected>>
  --
  + applyLeave(employeeId, data) : Leave
  + approveLeave(id) : Leave
}

class Task {
  - _id : ObjectId
  - assignedTo : ObjectId <<FK→Employee>>
  - title : String
  - description : String
  - dueDate : Date
  - status : String <<pending|in-progress|completed>>
  --
  + createTask(data) : Task
  + updateStatus(id, status) : Task
}

class Announcement {
  - _id : ObjectId
  - createdBy : ObjectId <<FK→Admin>>
  - orgId : String
  - title : String
  - content : String
  - createdAt : Date
  --
  + createAnnouncement(data) : Announcement
  + getAnnouncements(orgId) : List<Announcement>
}

class Gamification {
  - points : Number
  - attendanceStreak : Number
  - badges : List<Badge>
}

class Badge {
  - name : String
  - icon : String
  - unlockedAt : Date
}

class Skill {
  - name : String
  - level : String <<Beginner|Intermediate|Expert>>
}

class Document {
  - title : String
  - url : String
  - category : String
  - uploadedAt : Date
}

' ============== RELATIONSHIPS ==============

' Admin manages Employees (one Admin → many Employees)
Admin "1" --> "0..*" Employee : manages

' Attendance belongs to Employee (weak dependency)
Employee "1" --> "0..*" Attendance : has
Attendance --> Location : includes
Admin "1" --> "0..*" Attendance : approves

' Advance belongs to Employee
Employee "1" --> "0..*" Advance : receives

' Salary is calculated from Employee + Attendance + Advance
Salary --> Employee : calculated for
Salary --> Attendance : based on
Salary --> Advance : deducts

' Message between Employee and Admin
Employee "1" --> "0..*" Message : sends
Admin "1" --> "0..*" Message : sends

' Leave belongs to Employee
Employee "1" --> "0..*" Leave : applies for

' Task assigned to Employee
Employee "1" --> "0..*" Task : assigned

' Announcement created by Admin
Admin "1" --> "0..*" Announcement : creates

' Employee has gamification, skills, documents (composition)
Employee "1" *-- "1" Gamification : has
Gamification "1" *-- "0..*" Badge : contains
Employee "1" *-- "0..*" Skill : has
Employee "1" *-- "0..*" Document : has

@enduml
```

---

## Summary of Classes

### Strong Classes Table

| Class | Key Attributes | Key Methods |
|-------|---------------|-------------|
| **Admin** | username, email, role, orgId | login(), register(), updateProfile() |
| **Employee** | employeeId, name, salaryRate, rateType, status | addEmployee(), editEmployee(), getProfile() |

### Weak Classes Table

| Class | Depends On | Key Attributes | Key Methods |
|-------|-----------|---------------|-------------|
| **Attendance** | Employee | date, status, workingHours, isMockLocation | markAttendance(), approveAttendance() |
| **Advance** | Employee | amount, isDeducted | issueAdvance(), markDeducted() |
| **Salary** | Employee, Attendance, Advance | grossSalary, netSalary, overtimePay | calculateSalary(), exportPDF() |
| **Message** | Employee, Admin | content, timestamp, isRead | sendMessage(), getMessages() |
| **Leave** | Employee | leaveType, startDate, status | applyLeave(), approveLeave() |
| **Task** | Employee | title, status, dueDate | createTask(), updateStatus() |
| **Announcement** | Admin | title, content, orgId | createAnnouncement() |
| **Gamification** | Employee | points, attendanceStreak, badges | (embedded in Employee) |
| **Document** | Employee | title, url, category | (embedded in Employee) |
| **Skill** | Employee | name, level | (embedded in Employee) |

---

## Relationships Explained

| Relationship | Type | Meaning |
|-------------|------|---------|
| Admin → Employee | Association (1 to many) | One admin manages many employees |
| Employee → Attendance | Association (1 to many) | One employee has many attendance records |
| Employee → Advance | Association (1 to many) | One employee can receive many advances |
| Salary → Attendance | Dependency | Salary is calculated using attendance data |
| Salary → Advance | Dependency | Advances are deducted from salary |
| Employee → Gamification | Composition | Gamification data is part of the employee |
| Gamification → Badge | Composition | Badges are part of gamification data |
| Employee → Skill | Composition | Skills are embedded in the employee object |
| Employee → Document | Composition | Documents are embedded in the employee object |
