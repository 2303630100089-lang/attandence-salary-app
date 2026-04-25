# SOFTWARE ENGINEERING LAB (BCS651)
## Project: Attendance & Salary Management System

---

## About the Project
This is a full-stack **Employee Attendance and Salary Management System** built with:
- **Frontend**: React 18 + Vite + Tailwind CSS
- **Backend**: Node.js + Express.js + JWT Authentication
- **Database**: MongoDB Atlas (NoSQL cloud database)
- **Real-time**: Firebase Realtime Database
- **Deployment**: Vercel (frontend) + Render.com (backend)

The system manages employee profiles, daily attendance, cash advances, and monthly salary calculations with role-based access control (Admin, CEO, Manager, HR, Accountant, Employee).

---

## Lab Programs Index

| # | Program | File | Topic |
|---|---------|------|-------|
| 1 | SRS Document | [01_SRS_Document.md](./01_SRS_Document.md) | IEEE Software Requirements Specification |
| 2 | Use Case Diagram | [02_Use_Case_Diagram.md](./02_Use_Case_Diagram.md) | Actors, roles, preconditions, postconditions |
| 3 | Activity Diagram | [03_Activity_Diagram.md](./03_Activity_Diagram.md) | Login, Attendance, Salary, Advance flows |
| 4 | Class Diagram | [04_Class_Diagram.md](./04_Class_Diagram.md) | Weak/Strong classes, relationships |
| 5 | Sequence Diagram | [05_Sequence_Diagram.md](./05_Sequence_Diagram.md) | Login scenario + Mark Attendance scenario |
| 6 | Collaboration Diagram | [06_Collaboration_Diagram.md](./06_Collaboration_Diagram.md) | Object interactions with numbered messages |
| 7 | State Chart Diagram | [07_State_Chart_Diagram.md](./07_State_Chart_Diagram.md) | Employee, Attendance, Advance, Session states |
| 8 | Component Diagram | [08_Component_Diagram.md](./08_Component_Diagram.md) | Frontend, Backend, and External components |
| 9 | Forward Engineering | [09_Forward_Engineering_Java.md](./09_Forward_Engineering_Java.md) | UML Class Diagram → Java Code |
| 10 | Reverse Engineering | [10_Reverse_Engineering_Java.md](./10_Reverse_Engineering_Java.md) | Java Code → UML Class Diagram |
| 11 | Deployment Diagram | [11_Deployment_Diagram.md](./11_Deployment_Diagram.md) | Vercel + Render + MongoDB Atlas + Firebase |

---

## How to View the Diagrams
All diagrams in this lab are written in **PlantUML** syntax.

You can render them using:
1. **PlantUML Online Editor**: https://www.plantuml.com/plantuml/uml/
2. **VS Code Extension**: Install "PlantUML" extension, then press `Alt+D` to preview
3. **IntelliJ IDEA**: Built-in PlantUML support with plugin
4. **Any Markdown viewer with PlantUML support** (e.g., GitLab, some GitHub extensions)

To render a diagram:
1. Copy the code inside the ` ```plantuml ` block
2. Paste it in the PlantUML editor
3. The diagram will be generated automatically

---

## Key System Concepts Covered

| Concept | Where Covered |
|---------|--------------|
| IEEE SRS Format | Program 1 |
| Use Case Identification | Program 2 |
| Process Flow | Program 3 |
| Object-Oriented Design | Program 4 |
| Message Passing | Programs 5, 6 |
| State Machines | Program 7 |
| Software Architecture | Program 8 |
| Code Generation | Program 9 |
| Code Understanding | Program 10 |
| Physical Architecture | Program 11 |

---

## Quick Reference: All Classes

| Class | Type | Model File |
|-------|------|-----------|
| Admin | Strong | `backend/models/Admin.js` |
| Employee | Strong | `backend/models/Employee.js` |
| Attendance | Weak | `backend/models/Attendance.js` |
| Advance | Weak | `backend/models/Advance.js` |
| Message | Weak | `backend/models/Message.js` |
| Leave | Weak | `backend/models/Leave.js` |
| Task | Weak | `backend/models/Task.js` |
| Announcement | Weak | `backend/models/Announcement.js` |
| Training | Weak | `backend/models/Training.js` |
| Group | Weak | `backend/models/Group.js` |

---

*Prepared for Software Engineering Lab (BCS651)*
