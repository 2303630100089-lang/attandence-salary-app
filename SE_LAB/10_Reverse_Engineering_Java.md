# Program 10 — Reverse Engineering in Java (Code to Model Conversion)
### Subject: Software Engineering Lab (BCS651)
### Project: Attendance & Salary Management System

---

## What is Reverse Engineering?
- **Reverse Engineering** means taking **existing source code** and converting it back into a **UML/design model**.
- Direction: **Source Code → Design Model (Class Diagram, Sequence Diagram, etc.)**
- You do this when you have code but NO diagrams (inherited project, undocumented code, etc.).
- It helps you **understand**, **document**, and **maintain** existing systems.

---

## Comparison: Forward vs Reverse Engineering

| Feature | Forward Engineering | Reverse Engineering |
|---------|--------------------|--------------------|
| Direction | Design → Code | Code → Design |
| Start With | UML Diagrams | Source code files |
| End With | Source code | UML Diagrams |
| When used | New projects | Legacy or undocumented projects |
| Goal | Build the system | Understand the system |

---

## Java Code to Reverse Engineer

We start with this existing Java code and extract the class diagram from it.

---

### Existing Code — SalaryCalculator.java

```java
import java.util.List;
import java.util.ArrayList;
import java.util.Date;

/**
 * SalaryCalculator — Utility class for salary computation.
 * This is existing production code. We will reverse engineer it into a UML diagram.
 */
public class SalaryCalculator {

    private static final double STANDARD_HOURS = 8.0;
    private static final double OVERTIME_MULTIPLIER = 1.5;

    /**
     * Calculates gross salary based on rate type.
     * @param employee   The employee whose salary to calculate
     * @param attendances List of attendance records for the month
     * @return Gross salary before deductions
     */
    public double calculateGross(Employee employee, List<Attendance> attendances) {
        double totalHours = 0;
        int daysWorked = 0;

        for (Attendance att : attendances) {
            if (att.isPaidDay()) {
                daysWorked++;
                totalHours += att.getWorkingHours();
            }
        }

        double gross = 0;
        if (employee.getRateType() == RateType.PER_DAY) {
            gross = daysWorked * employee.getSalaryRate();
        } else {
            gross = totalHours * employee.getSalaryRate();
        }

        return gross + calculateOvertime(employee, attendances);
    }

    /**
     * Calculates overtime pay.
     * @param employee    The employee
     * @param attendances List of attendance records
     * @return Total overtime pay for the month
     */
    public double calculateOvertime(Employee employee, List<Attendance> attendances) {
        double overtimePay = 0;
        double hourlyRate;

        if (employee.getRateType() == RateType.PER_DAY) {
            hourlyRate = employee.getSalaryRate() / STANDARD_HOURS;
        } else {
            hourlyRate = employee.getSalaryRate();
        }

        for (Attendance att : attendances) {
            if (att.getWorkingHours() > STANDARD_HOURS) {
                double overtimeHours = att.getWorkingHours() - STANDARD_HOURS;
                overtimePay += overtimeHours * hourlyRate * OVERTIME_MULTIPLIER;
            }
        }

        return overtimePay;
    }

    /**
     * Calculates total advance deductions.
     * @param advances List of advance records
     * @return Total amount to deduct
     */
    public double calculateAdvanceDeduction(List<Advance> advances) {
        double total = 0;
        for (Advance adv : advances) {
            if (!adv.isDeducted()) {
                total += adv.getAmount();
            }
        }
        return total;
    }

    /**
     * Calculates net salary.
     * @param gross            Gross salary amount
     * @param advanceDeduction Total advance deduction
     * @return Net salary (minimum 0)
     */
    public double calculateNet(double gross, double advanceDeduction) {
        double net = gross - advanceDeduction;
        return net > 0 ? net : 0;
    }

    /**
     * Generates a full salary report for an employee.
     * @param employee    The employee
     * @param attendances Attendance records for the month
     * @param advances    Pending advance records
     * @param month       The month (1-12)
     * @param year        The year
     * @return A populated SalaryReport object
     */
    public SalaryReport generateReport(Employee employee, List<Attendance> attendances,
                                        List<Advance> advances, int month, int year) {
        double gross = calculateGross(employee, attendances);
        double overtime = calculateOvertime(employee, attendances);
        double deductions = calculateAdvanceDeduction(advances);
        double net = calculateNet(gross, deductions);

        return new SalaryReport(employee.getEmployeeId(), month, year,
                                gross, overtime, deductions, net);
    }
}
```

---

### Existing Code — SalaryReport.java

```java
/**
 * SalaryReport — Holds the computed salary data for one employee for one month.
 */
public class SalaryReport {

    private String employeeId;
    private int month;
    private int year;
    private double grossSalary;
    private double overtimePay;
    private double totalDeductions;
    private double netSalary;
    private Date generatedAt;

    public SalaryReport(String employeeId, int month, int year,
                         double grossSalary, double overtimePay,
                         double totalDeductions, double netSalary) {
        this.employeeId = employeeId;
        this.month = month;
        this.year = year;
        this.grossSalary = grossSalary;
        this.overtimePay = overtimePay;
        this.totalDeductions = totalDeductions;
        this.netSalary = netSalary;
        this.generatedAt = new Date();
    }

    public void print() {
        System.out.println("--- Salary Report ---");
        System.out.printf("Employee: %s | Month: %02d/%d%n", employeeId, month, year);
        System.out.printf("Gross: %.2f | OT: %.2f | Deductions: %.2f | Net: %.2f%n",
                grossSalary, overtimePay, totalDeductions, netSalary);
    }

    public String getEmployeeId() { return employeeId; }
    public int getMonth() { return month; }
    public int getYear() { return year; }
    public double getGrossSalary() { return grossSalary; }
    public double getOvertimePay() { return overtimePay; }
    public double getTotalDeductions() { return totalDeductions; }
    public double getNetSalary() { return netSalary; }
    public Date getGeneratedAt() { return generatedAt; }
}
```

---

### Existing Code — AttendanceService.java

```java
import java.util.*;

/**
 * AttendanceService — Service layer for attendance business logic.
 */
public class AttendanceService {

    private List<Attendance> attendanceStore;

    public AttendanceService() {
        this.attendanceStore = new ArrayList<>();
    }

    /**
     * Marks attendance for an employee on a date.
     * Validates: no duplicate attendance for same employee+date.
     *
     * @param employeeId Employee ID
     * @param date       Date of attendance
     * @param status     Attendance status
     * @param checkIn    Check-in time (null if not present)
     * @param checkOut   Check-out time (null if not present)
     * @return Saved Attendance object
     * @throws IllegalArgumentException if duplicate attendance found
     */
    public Attendance markAttendance(String employeeId, Date date, AttendanceStatus status,
                                     Date checkIn, Date checkOut) {
        if (hasDuplicate(employeeId, date)) {
            throw new IllegalArgumentException(
                "Attendance already marked for employee " + employeeId + " on " + date);
        }

        Attendance att = new Attendance(employeeId, date, status);
        if (checkIn != null) att.setCheckInTime(checkIn);
        if (checkOut != null) att.setCheckOutTime(checkOut);

        attendanceStore.add(att);
        return att;
    }

    /**
     * Checks if attendance already exists for given employee and date.
     *
     * @param employeeId Employee ID
     * @param date       Date to check
     * @return true if duplicate exists
     */
    private boolean hasDuplicate(String employeeId, Date date) {
        for (Attendance att : attendanceStore) {
            if (att.getEmployeeId().equals(employeeId) &&
                att.getDate().equals(date)) {
                return true;
            }
        }
        return false;
    }

    /**
     * Gets all attendance records for an employee.
     *
     * @param employeeId Employee ID
     * @return List of attendance records
     */
    public List<Attendance> getByEmployee(String employeeId) {
        List<Attendance> result = new ArrayList<>();
        for (Attendance att : attendanceStore) {
            if (att.getEmployeeId().equals(employeeId)) {
                result.add(att);
            }
        }
        return result;
    }

    /**
     * Approves an attendance record.
     *
     * @param attendanceId ID of the attendance record
     * @param adminId      ID of the approving admin
     * @return Updated attendance record, or null if not found
     */
    public Attendance approveAttendance(String attendanceId, String adminId) {
        for (Attendance att : attendanceStore) {
            if (att.getId() != null && att.getId().equals(attendanceId)) {
                att.approve(adminId);
                return att;
            }
        }
        return null;
    }
}
```

---

## Reverse Engineered Class Diagram

By reading the above code, we extract the following UML class diagram:

```plantuml
@startuml
title Reverse Engineered Class Diagram from Java Code
skinparam classAttributeIconSize 0

class SalaryCalculator {
  - STANDARD_HOURS : double = 8.0 {static}
  - OVERTIME_MULTIPLIER : double = 1.5 {static}
  --
  + calculateGross(employee : Employee, attendances : List<Attendance>) : double
  + calculateOvertime(employee : Employee, attendances : List<Attendance>) : double
  + calculateAdvanceDeduction(advances : List<Advance>) : double
  + calculateNet(gross : double, advanceDeduction : double) : double
  + generateReport(employee : Employee, attendances : List<Attendance>,\n  advances : List<Advance>, month : int, year : int) : SalaryReport
}

class SalaryReport {
  - employeeId : String
  - month : int
  - year : int
  - grossSalary : double
  - overtimePay : double
  - totalDeductions : double
  - netSalary : double
  - generatedAt : Date
  --
  + SalaryReport(employeeId, month, year, gross, overtime, deductions, net)
  + print() : void
  + getEmployeeId() : String
  + getMonth() : int
  + getYear() : int
  + getGrossSalary() : double
  + getOvertimePay() : double
  + getTotalDeductions() : double
  + getNetSalary() : double
  + getGeneratedAt() : Date
}

class AttendanceService {
  - attendanceStore : List<Attendance>
  --
  + AttendanceService()
  + markAttendance(employeeId : String, date : Date,\n  status : AttendanceStatus,\n  checkIn : Date, checkOut : Date) : Attendance
  - hasDuplicate(employeeId : String, date : Date) : boolean
  + getByEmployee(employeeId : String) : List<Attendance>
  + approveAttendance(attendanceId : String, adminId : String) : Attendance
}

' Already known from forward engineering (referenced classes)
class Employee {
  + getEmployeeId() : String
  + getSalaryRate() : double
  + getRateType() : RateType
}

class Attendance {
  + getId() : String
  + getEmployeeId() : String
  + getDate() : Date
  + getWorkingHours() : double
  + isPaidDay() : boolean
  + setCheckInTime(Date) : void
  + setCheckOutTime(Date) : void
  + approve(adminId : String) : void
}

class Advance {
  + getAmount() : double
  + isDeducted() : boolean
}

enum RateType {
  PER_DAY
  PER_HOUR
}

enum AttendanceStatus {
  PRESENT
  ABSENT
  SICK_LEAVE
  PAID_LEAVE
  UNPAID_LEAVE
}

' Relationships found by reading the code
SalaryCalculator ..> Employee : uses
SalaryCalculator ..> Attendance : uses
SalaryCalculator ..> Advance : uses
SalaryCalculator ..> RateType : uses
SalaryCalculator --> SalaryReport : creates

AttendanceService o-- Attendance : stores (aggregation)
AttendanceService ..> AttendanceStatus : uses

Employee ..> RateType : has

@enduml
```

---

## What We Found by Reverse Engineering

### 1. Classes Discovered
| Class | Type | Found From |
|-------|------|------------|
| `SalaryCalculator` | Service/Utility class | `SalaryCalculator.java` |
| `SalaryReport` | Value/Result object | `SalaryReport.java` |
| `AttendanceService` | Service class | `AttendanceService.java` |
| `Employee` | Referenced strong class | Method parameters |
| `Attendance` | Referenced weak class | Method parameters + store |
| `Advance` | Referenced weak class | Method parameters |

### 2. Relationships Discovered
| Relationship | Type | Evidence in Code |
|-------------|------|-----------------|
| `SalaryCalculator` → `SalaryReport` | Creates (dependency) | `return new SalaryReport(...)` |
| `SalaryCalculator` → `Employee` | Uses | Method parameter `Employee employee` |
| `SalaryCalculator` → `Attendance` | Uses | `List<Attendance> attendances` |
| `SalaryCalculator` → `Advance` | Uses | `List<Advance> advances` |
| `AttendanceService` → `Attendance` | Aggregates | `List<Attendance> attendanceStore` |
| `Employee` → `RateType` | Uses | `employee.getRateType()` |

### 3. Business Rules Discovered from Code
| Rule | Found In | Code Evidence |
|------|---------|---------------|
| Standard working day = 8 hours | SalaryCalculator | `STANDARD_HOURS = 8.0` |
| Overtime rate is 1.5× | SalaryCalculator | `OVERTIME_MULTIPLIER = 1.5` |
| Net salary cannot be negative | calculateNet() | `return net > 0 ? net : 0` |
| Only non-deducted advances are counted | calculateAdvanceDeduction() | `if (!adv.isDeducted())` |
| No duplicate attendance allowed | markAttendance() | `hasDuplicate()` check + exception |
| Paid leaves count as working days | isPaidDay() | `PRESENT || PAID_LEAVE` |

---

## Reverse Engineering Process Steps

1. **Collect all .java files** — List every class and interface in the project.
2. **Identify class types** — Is it a regular class, abstract class, interface, or enum?
3. **Extract attributes** — Look at all `private` and `protected` fields.
4. **Extract methods** — Look at all `public` and `protected` methods with their parameters and return types.
5. **Find relationships**:
   - If class A has a field of type class B → **Association**
   - If class A creates an object of class B → **Dependency**
   - If class A extends class B → **Inheritance**
   - If class A implements interface B → **Realization**
   - If class B cannot exist without class A → **Composition**
6. **Identify enums** — Any `enum` keyword becomes an enumeration in the UML.
7. **Draw the diagram** — Put all classes, attributes, methods, and relationships together.

---

## Tools That Can Do Reverse Engineering Automatically

| Tool | What It Does |
|------|-------------|
| **IntelliJ IDEA** | Right-click → Diagrams → Show Diagram → UML class diagram from code |
| **Eclipse + ObjectAid plugin** | Drag Java files to create class diagram automatically |
| **StarUML** | Import Java files → Auto-generates class diagram |
| **Visual Paradigm** | Java roundtrip engineering — code ↔ UML |
| **PlantUML** | Manual but fast text-based UML from code reading |
