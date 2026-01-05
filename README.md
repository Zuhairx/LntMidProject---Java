# 🏢 PT Musang Employee Management System

PT Musang Employee Management System is a Java-based console application designed to manage employee data efficiently. This application supports CRUD operations, role-based salary calculation, and automatic bonus distribution using Object-Oriented Programming principles.

---

## 🚀 Features
- Insert employee data with validated employee code format
- Display employee data in a structured table
- Update employee information
- Delete employee records
- Role-based job positions (Manager, Supervisor, Admin)
- Automatic salary calculation
- Automatic bonus calculation based on employee count
- Data sorting by employee name
- Input validation and error handling

---

## 🛠️ Tech Stack
- Java (Core Java)
- Object-Oriented Programming (OOP)
- Vector Collection
- Regular Expression (Regex)
- Console-Based Interface
- CRUD Operations

---

## 📋 Main Menu
1. Insert Data Karyawan
2. View Data Karyawan
3. Update Data Karyawan
4. Delete Data Karyawan
5. Exit

---

## 🧾 Employee Data Structure
- Employee Code (Format: MM-XXXX)
- Employee Name
- Gender
- Position
- Salary

---

## 💼 Salary & Bonus Rules

### Base Salary
| Position | Salary (IDR) |
|--------|--------------|
| Manager | 8,000,000 |
| Supervisor | 6,000,000 |
| Admin | 4,000,000 |

### Bonus Policy
- Manager: +10% salary for every 3 employees
- Supervisor: +7.5% salary for every 3 employees
- Admin: +5% salary for every 3 employees

---

## ▶️ How to Run
```bash
javac PTmusang.java data_PTMusang.java
java PTmusang
