# Program 9 — Forward Engineering in Java (Model to Code Conversion)
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is Forward Engineering?
- **Forward Engineering** means converting a **UML/design model** (like a class diagram) into **actual code**.
- You start with the design (diagrams) and **generate the code** from it.
- Direction: **Design Model → Source Code**
- It ensures the code follows the design that was agreed upon.

---

## Class Diagram → Java Code

We will convert the **Class Diagram** from Program 4 into Java code.

The main classes we will implement:
1. `Employee` — Strong class
2. `Admin` — Strong class
3. `Attendance` — Weak class (depends on Employee)
4. `Advance` — Weak class (depends on Employee)
5. `Salary` — Weak class (depends on Employee, Attendance, Advance)
6. `Message` — Weak class (depends on Employee/Admin)
7. `AttendanceStatus` — Enum
8. `RateType` — Enum
9. `EmployeeStatus` — Enum
10. `SalaryCalculator` — Service/Utility class

---

## File 1: AttendanceStatus.java

```java
/**
 * Enum representing the possible attendance statuses.
 * Converted from the Mongoose enum in Attendance model.
 */
public enum AttendanceStatus {
    PRESENT,
    ABSENT,
    SICK_LEAVE,
    PAID_LEAVE,
    UNPAID_LEAVE
}
```

---

## File 2: RateType.java

```java
/**
 * Enum representing how an employee's salary is calculated.
 * Converted from Employee model's rateType field.
 */
public enum RateType {
    PER_DAY,   // Salary = Days Worked × Daily Rate
    PER_HOUR   // Salary = Hours Worked × Hourly Rate
}
```

---

## File 3: EmployeeStatus.java

```java
/**
 * Enum representing the lifecycle status of an employee.
 * Converted from Employee model's status field.
 */
public enum EmployeeStatus {
    ONBOARDING,
    PROBATION,
    ACTIVE,
    EXITED
}
```

---

## File 4: Employee.java

```java
import java.util.Date;
import java.util.List;
import java.util.ArrayList;

/**
 * Strong Class — Employee
 * Represents a worker in the organization.
 * Converted from the Mongoose Employee schema (backend/models/Employee.js)
 */
public class Employee {

    // ==================== ATTRIBUTES ====================
    private String id;           // MongoDB ObjectId (as String)
    private String employeeId;   // Unique employee code e.g. "EMP001"
    private String name;
    private String phone;        // Unique, required
    private String email;
    private String password;     // Stored as bcrypt hash
    private String address;
    private String position;     // Job title e.g. "Developer", "Driver"
    private double salaryRate;   // Amount per day or per hour
    private RateType rateType;   // PER_DAY or PER_HOUR
    private String role;         // "employee", "manager", "ceo"
    private String orgId;        // Organization identifier (multi-tenant)
    private boolean active;      // Is the employee currently active?
    private String contractType; // "Full-time", "Freelance", "Contract", "Intern"
    private EmployeeStatus status;
    private Date joiningDate;
    private Date exitDate;
    private String exitReason;
    private String profilePhoto;
    private boolean kycVerified;
    private int gamificationPoints;
    private int attendanceStreak;
    private List<String> badges;
    private Date createdAt;
    private Date updatedAt;

    // ==================== CONSTRUCTORS ====================

    /**
     * Default constructor — creates an empty Employee object.
     */
    public Employee() {
        this.active = true;
        this.orgId = "default";
        this.role = "employee";
        this.rateType = RateType.PER_DAY;
        this.status = EmployeeStatus.PROBATION;
        this.kycVerified = false;
        this.gamificationPoints = 0;
        this.attendanceStreak = 0;
        this.badges = new ArrayList<>();
        this.joiningDate = new Date();
        this.createdAt = new Date();
        this.updatedAt = new Date();
    }

    /**
     * Parameterized constructor — creates an Employee with essential details.
     *
     * @param employeeId Unique employee code
     * @param name       Full name of the employee
     * @param phone      Phone number (unique)
     * @param position   Job title
     * @param salaryRate Salary rate amount
     * @param rateType   Whether rate is per day or per hour
     */
    public Employee(String employeeId, String name, String phone,
                    String position, double salaryRate, RateType rateType) {
        this();
        this.employeeId = employeeId;
        this.name = name;
        this.phone = phone;
        this.position = position;
        this.salaryRate = salaryRate;
        this.rateType = rateType;
    }

    // ==================== METHODS ====================

    /**
     * Activates the employee (sets active = true).
     * Used when an employee is brought back after deactivation.
     */
    public void activate() {
        this.active = true;
        this.updatedAt = new Date();
    }

    /**
     * Deactivates the employee (soft delete — active = false).
     * Employee data is preserved but the employee is hidden from active lists.
     */
    public void deactivate() {
        this.active = false;
        this.updatedAt = new Date();
    }

    /**
     * Marks the employee as exited (left the company).
     *
     * @param reason The reason for exit (resignation, termination, etc.)
     */
    public void markAsExited(String reason) {
        this.status = EmployeeStatus.EXITED;
        this.exitDate = new Date();
        this.exitReason = reason;
        this.active = false;
        this.updatedAt = new Date();
    }

    /**
     * Promotes the employee from Probation to Active status.
     * Called when the probation period is successfully completed.
     */
    public void completePromotion() {
        if (this.status == EmployeeStatus.PROBATION) {
            this.status = EmployeeStatus.ACTIVE;
            this.updatedAt = new Date();
        }
    }

    /**
     * Returns a display string with employee summary.
     *
     * @return Formatted employee summary
     */
    public String getSummary() {
        return String.format("Employee[%s] %s | Position: %s | Rate: %.2f %s | Status: %s",
                employeeId, name, position, salaryRate, rateType, status);
    }

    // ==================== GETTERS AND SETTERS ====================

    public String getId() { return id; }
    public void setId(String id) { this.id = id; }

    public String getEmployeeId() { return employeeId; }
    public void setEmployeeId(String employeeId) { this.employeeId = employeeId; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; this.updatedAt = new Date(); }

    public String getPhone() { return phone; }
    public void setPhone(String phone) { this.phone = phone; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getPassword() { return password; }
    public void setPassword(String hashedPassword) { this.password = hashedPassword; }

    public String getPosition() { return position; }
    public void setPosition(String position) { this.position = position; }

    public double getSalaryRate() { return salaryRate; }
    public void setSalaryRate(double salaryRate) { this.salaryRate = salaryRate; }

    public RateType getRateType() { return rateType; }
    public void setRateType(RateType rateType) { this.rateType = rateType; }

    public String getRole() { return role; }
    public void setRole(String role) { this.role = role; }

    public String getOrgId() { return orgId; }
    public void setOrgId(String orgId) { this.orgId = orgId; }

    public boolean isActive() { return active; }

    public EmployeeStatus getStatus() { return status; }
    public void setStatus(EmployeeStatus status) { this.status = status; }

    public int getGamificationPoints() { return gamificationPoints; }
    public void addGamificationPoints(int points) {
        this.gamificationPoints += points;
    }

    public int getAttendanceStreak() { return attendanceStreak; }
    public void incrementStreak() { this.attendanceStreak++; }
    public void resetStreak() { this.attendanceStreak = 0; }

    @Override
    public String toString() {
        return getSummary();
    }
}
```

---

## File 5: Attendance.java

```java
import java.util.Date;

/**
 * Weak Class — Attendance
 * Represents one day's attendance record for one employee.
 * Depends on Employee — cannot exist without an Employee.
 * Converted from backend/models/Attendance.js
 */
public class Attendance {

    // ==================== ATTRIBUTES ====================
    private String id;
    private String employeeId;           // FK → Employee (required)
    private Date date;
    private AttendanceStatus status;     // PRESENT, ABSENT, SICK_LEAVE, etc.
    private double workingHours;         // Calculated: checkOut - checkIn
    private Date checkInTime;
    private Date checkOutTime;
    private double latitude;
    private double longitude;
    private String address;
    private String ipAddress;
    private String deviceInfo;
    private boolean isMockLocation;      // Fraud detection flag
    private String approvalStatus;       // "pending", "approved", "rejected"
    private String approvedBy;           // Admin ID who approved
    private Date approvalDate;
    private String orgId;
    private Date createdAt;

    // ==================== CONSTRUCTORS ====================

    /**
     * Default constructor.
     */
    public Attendance() {
        this.workingHours = 0.0;
        this.isMockLocation = false;
        this.approvalStatus = "pending";
        this.createdAt = new Date();
    }

    /**
     * Parameterized constructor for marking attendance.
     *
     * @param employeeId  The ID of the employee
     * @param date        The date of attendance
     * @param status      The attendance status
     */
    public Attendance(String employeeId, Date date, AttendanceStatus status) {
        this();
        this.employeeId = employeeId;
        this.date = date;
        this.status = status;
    }

    // ==================== METHODS ====================

    /**
     * Calculates working hours from check-in and check-out times.
     * Formula: (checkOut - checkIn) in hours
     *
     * @return Number of hours worked (0 if not present)
     */
    public double calculateWorkingHours() {
        if (this.status != AttendanceStatus.PRESENT) {
            this.workingHours = 0.0;
            return 0.0;
        }
        if (checkInTime == null || checkOutTime == null) {
            this.workingHours = 0.0;
            return 0.0;
        }
        long differenceMillis = checkOutTime.getTime() - checkInTime.getTime();
        this.workingHours = differenceMillis / (1000.0 * 60 * 60); // Convert to hours
        return this.workingHours;
    }

    /**
     * Approves this attendance record.
     *
     * @param adminId The ID of the admin approving the attendance
     */
    public void approve(String adminId) {
        this.approvalStatus = "approved";
        this.approvedBy = adminId;
        this.approvalDate = new Date();
    }

    /**
     * Rejects this attendance record.
     *
     * @param adminId The ID of the admin rejecting the attendance
     */
    public void reject(String adminId) {
        this.approvalStatus = "rejected";
        this.approvedBy = adminId;
        this.approvalDate = new Date();
    }

    /**
     * Returns true if this attendance record counts as a working day.
     * Only PRESENT and PAID_LEAVE count as paid days.
     *
     * @return true if this day should be paid
     */
    public boolean isPaidDay() {
        return this.status == AttendanceStatus.PRESENT ||
               this.status == AttendanceStatus.PAID_LEAVE;
    }

    // ==================== GETTERS AND SETTERS ====================

    public String getId() { return id; }
    public void setId(String id) { this.id = id; }

    public String getEmployeeId() { return employeeId; }
    public void setEmployeeId(String employeeId) { this.employeeId = employeeId; }

    public Date getDate() { return date; }
    public void setDate(Date date) { this.date = date; }

    public AttendanceStatus getStatus() { return status; }
    public void setStatus(AttendanceStatus status) { this.status = status; }

    public double getWorkingHours() { return workingHours; }

    public Date getCheckInTime() { return checkInTime; }
    public void setCheckInTime(Date checkInTime) {
        this.checkInTime = checkInTime;
        calculateWorkingHours();
    }

    public Date getCheckOutTime() { return checkOutTime; }
    public void setCheckOutTime(Date checkOutTime) {
        this.checkOutTime = checkOutTime;
        calculateWorkingHours();
    }

    public boolean isMockLocation() { return isMockLocation; }
    public void setMockLocation(boolean isMockLocation) {
        this.isMockLocation = isMockLocation;
    }

    public String getApprovalStatus() { return approvalStatus; }
    public String getOrgId() { return orgId; }
    public void setOrgId(String orgId) { this.orgId = orgId; }

    @Override
    public String toString() {
        return String.format("Attendance[employee=%s, date=%s, status=%s, hours=%.1f, approval=%s]",
                employeeId, date, status, workingHours, approvalStatus);
    }
}
```

---

## File 6: Advance.java

```java
import java.util.Date;

/**
 * Weak Class — Advance
 * Represents a cash advance given to an employee.
 * Depends on Employee — cannot exist without an Employee.
 * Converted from backend/models/Advance.js
 */
public class Advance {

    // ==================== ATTRIBUTES ====================
    private String id;
    private String employeeId;     // FK → Employee (required)
    private double amount;
    private Date date;
    private String description;
    private boolean isDeducted;    // true after salary deduction
    private Date createdAt;

    // ==================== CONSTRUCTORS ====================

    public Advance() {
        this.date = new Date();
        this.description = "Advance Payment";
        this.isDeducted = false;
        this.createdAt = new Date();
    }

    public Advance(String employeeId, double amount, String description) {
        this();
        this.employeeId = employeeId;
        this.amount = amount;
        this.description = description;
    }

    // ==================== METHODS ====================

    /**
     * Marks this advance as deducted from salary.
     * Called during monthly salary calculation.
     */
    public void markAsDeducted() {
        this.isDeducted = true;
    }

    // ==================== GETTERS AND SETTERS ====================

    public String getId() { return id; }
    public void setId(String id) { this.id = id; }

    public String getEmployeeId() { return employeeId; }
    public void setEmployeeId(String employeeId) { this.employeeId = employeeId; }

    public double getAmount() { return amount; }
    public void setAmount(double amount) { this.amount = amount; }

    public Date getDate() { return date; }

    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }

    public boolean isDeducted() { return isDeducted; }

    @Override
    public String toString() {
        return String.format("Advance[employee=%s, amount=%.2f, deducted=%s]",
                employeeId, amount, isDeducted);
    }
}
```

---

## File 7: Salary.java

```java
import java.util.List;

/**
 * Weak Class — Salary
 * Represents the calculated salary for an employee for a specific month.
 * Depends on Employee, Attendance records, and Advance records.
 */
public class Salary {

    // ==================== ATTRIBUTES ====================
    private String employeeId;
    private int month;               // 1-12
    private int year;
    private int totalDaysWorked;
    private double totalHoursWorked;
    private double grossSalary;
    private double overtimePay;
    private double totalAdvanceDeducted;
    private double netSalary;

    private static final double STANDARD_HOURS_PER_DAY = 8.0;
    private static final double OVERTIME_RATE_MULTIPLIER = 1.5; // 1.5x for overtime

    // ==================== CONSTRUCTOR ====================

    public Salary(String employeeId, int month, int year) {
        this.employeeId = employeeId;
        this.month = month;
        this.year = year;
    }

    // ==================== METHODS ====================

    /**
     * Calculates salary based on attendance records and advance deductions.
     *
     * @param employee    The employee object (has salaryRate and rateType)
     * @param attendances List of attendance records for the month
     * @param advances    List of pending (not yet deducted) advances
     */
    public void calculate(Employee employee, List<Attendance> attendances, List<Advance> advances) {

        this.totalDaysWorked = 0;
        this.totalHoursWorked = 0.0;
        this.overtimePay = 0.0;

        // Step 1: Count days worked and total hours
        for (Attendance att : attendances) {
            if (att.isPaidDay()) {
                totalDaysWorked++;
            }
            totalHoursWorked += att.getWorkingHours();

            // Step 2: Calculate overtime for this day
            if (att.getWorkingHours() > STANDARD_HOURS_PER_DAY) {
                double overtimeHours = att.getWorkingHours() - STANDARD_HOURS_PER_DAY;
                double hourlyRate = employee.getSalaryRate();
                if (employee.getRateType() == RateType.PER_DAY) {
                    hourlyRate = employee.getSalaryRate() / STANDARD_HOURS_PER_DAY;
                }
                this.overtimePay += overtimeHours * hourlyRate * OVERTIME_RATE_MULTIPLIER;
            }
        }

        // Step 3: Calculate gross salary
        if (employee.getRateType() == RateType.PER_DAY) {
            this.grossSalary = totalDaysWorked * employee.getSalaryRate();
        } else { // PER_HOUR
            this.grossSalary = totalHoursWorked * employee.getSalaryRate();
        }

        // Step 4: Add overtime
        this.grossSalary += this.overtimePay;

        // Step 5: Sum up pending advances
        this.totalAdvanceDeducted = 0.0;
        for (Advance advance : advances) {
            if (!advance.isDeducted()) {
                this.totalAdvanceDeducted += advance.getAmount();
            }
        }

        // Step 6: Calculate net salary
        this.netSalary = this.grossSalary - this.totalAdvanceDeducted;
        if (this.netSalary < 0) this.netSalary = 0; // Cannot be negative

        // Step 7: Mark all advances as deducted
        for (Advance advance : advances) {
            if (!advance.isDeducted()) {
                advance.markAsDeducted();
            }
        }
    }

    /**
     * Prints a formatted salary summary.
     */
    public void printSlip() {
        System.out.println("====================================");
        System.out.println("         SALARY SLIP");
        System.out.println("====================================");
        System.out.printf("Employee ID  : %s%n", employeeId);
        System.out.printf("Month / Year : %02d / %d%n", month, year);
        System.out.println("------------------------------------");
        System.out.printf("Days Worked  : %d days%n", totalDaysWorked);
        System.out.printf("Hours Worked : %.1f hours%n", totalHoursWorked);
        System.out.printf("Gross Salary : Rs. %.2f%n", grossSalary - overtimePay);
        System.out.printf("Overtime Pay : Rs. %.2f%n", overtimePay);
        System.out.printf("Advance Ded. : Rs. %.2f%n", totalAdvanceDeducted);
        System.out.println("------------------------------------");
        System.out.printf("NET SALARY   : Rs. %.2f%n", netSalary);
        System.out.println("====================================");
    }

    // ==================== GETTERS ====================

    public double getGrossSalary() { return grossSalary; }
    public double getNetSalary() { return netSalary; }
    public double getOvertimePay() { return overtimePay; }
    public double getTotalAdvanceDeducted() { return totalAdvanceDeducted; }
    public int getTotalDaysWorked() { return totalDaysWorked; }
    public double getTotalHoursWorked() { return totalHoursWorked; }
    public String getEmployeeId() { return employeeId; }
    public int getMonth() { return month; }
    public int getYear() { return year; }
}
```

---

## File 8: Main.java (Demo / Test)

```java
import java.util.*;

/**
 * Main class to demonstrate Forward Engineering.
 * This shows how the Java classes work together — same as the system flow.
 */
public class Main {

    public static void main(String[] args) {

        System.out.println("=== Attendance & Salary Management System - Java Demo ===\n");

        // Step 1: Create an Employee
        Employee emp = new Employee("EMP001", "Ravi Kumar", "9876543210",
                                    "Software Developer", 800.0, RateType.PER_DAY);
        emp.setOrgId("org_001");
        emp.setEmail("ravi@example.com");
        System.out.println("Employee Created: " + emp.getSummary());

        // Step 2: Complete probation
        emp.completePromotion();
        System.out.println("Employee Status After Promotion: " + emp.getStatus());

        // Step 3: Mark Attendance for 3 days
        List<Attendance> attendances = new ArrayList<>();

        // Day 1 - Present, 9 hours (1 hour overtime)
        Attendance att1 = new Attendance("EMP001", new Date(), AttendanceStatus.PRESENT);
        att1.setCheckInTime(new Date(System.currentTimeMillis() - 9 * 3600 * 1000)); // 9 hours ago
        att1.setCheckOutTime(new Date());
        attendances.add(att1);

        // Day 2 - Present, 8 hours (exact, no overtime)
        Attendance att2 = new Attendance("EMP001", new Date(), AttendanceStatus.PRESENT);
        att2.setCheckInTime(new Date(System.currentTimeMillis() - 8 * 3600 * 1000));
        att2.setCheckOutTime(new Date());
        attendances.add(att2);

        // Day 3 - Absent
        Attendance att3 = new Attendance("EMP001", new Date(), AttendanceStatus.ABSENT);
        attendances.add(att3);

        System.out.println("\nAttendance Records:");
        for (Attendance att : attendances) {
            System.out.println("  " + att);
        }

        // Step 4: Issue a cash advance
        List<Advance> advances = new ArrayList<>();
        Advance advance = new Advance("EMP001", 500.0, "Emergency advance");
        advances.add(advance);
        System.out.println("\nAdvance Issued: " + advance);

        // Step 5: Calculate salary
        Salary salary = new Salary("EMP001", 4, 2026);
        salary.calculate(emp, attendances, advances);

        System.out.println();
        salary.printSlip();

        // Step 6: Verify advance is now marked as deducted
        System.out.println("\nAdvance Status After Deduction: isDeducted = " + advance.isDeducted());

        // Step 7: Employee points for attendance streak
        emp.addGamificationPoints(10);
        emp.incrementStreak();
        System.out.println("\nGamification Points: " + emp.getGamificationPoints());
        System.out.println("Attendance Streak: " + emp.getAttendanceStreak() + " days");
    }
}
```

---

## Expected Output of Main.java

```
=== Attendance & Salary Management System - Java Demo ===

Employee Created: Employee[EMP001] Ravi Kumar | Position: Software Developer | Rate: 800.00 PER_DAY | Status: PROBATION
Employee Status After Promotion: ACTIVE

Attendance Records:
  Attendance[employee=EMP001, date=..., status=PRESENT, hours=9.0, approval=pending]
  Attendance[employee=EMP001, date=..., status=PRESENT, hours=8.0, approval=pending]
  Attendance[employee=EMP001, date=..., status=ABSENT, hours=0.0, approval=pending]

Advance Issued: Advance[employee=EMP001, amount=500.00, deducted=false]

====================================
         SALARY SLIP
====================================
Employee ID  : EMP001
Month / Year : 04 / 2026
------------------------------------
Days Worked  : 2 days
Hours Worked : 17.0 hours
Gross Salary : Rs. 1600.00
Overtime Pay : Rs. 150.00
Advance Ded. : Rs. 500.00
------------------------------------
NET SALARY   : Rs. 1250.00
====================================

Advance Status After Deduction: isDeducted = true
Gamification Points: 10
Attendance Streak: 1 days
```

---

## Summary

| Class | Type | Key Feature |
|-------|------|-------------|
| `Employee` | Strong | Standalone entity. Has lifecycle, gamification, methods. |
| `Attendance` | Weak | Depends on Employee. Auto-calculates working hours. |
| `Advance` | Weak | Depends on Employee. Tracks isDeducted state. |
| `Salary` | Weak | Depends on Employee + Attendance + Advance. Full calculation logic. |
| `AttendanceStatus` | Enum | Type-safe status values. |
| `RateType` | Enum | Type-safe rate type values. |
| `EmployeeStatus` | Enum | Type-safe lifecycle status. |
| `Main` | Driver | Demonstrates the complete flow. |
