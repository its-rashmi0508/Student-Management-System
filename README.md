# 🎓 Student Management System

## 📌 Project Overview

The **Student Management System** is a Java-based application developed to manage student information efficiently.

The system allows users to store, view, update, and delete student records. It helps in maintaining student details digitally and reduces manual record management.

The project implements **CRUD (Create, Read, Update, Delete)** operations for managing student data.

---

# 🛠️ Technologies Used

| Technology | Description |
|------------|-------------|
| Java | Core programming language used for development |
| JDBC | Used for database connectivity |
| MySQL | Database used for storing student records |
| SQL | Used for database queries |
| Eclipse / IntelliJ IDEA | Development environment |

---

# ✨ Features

| Feature | Description |
|---------|-------------|
| Add Student | Add new student details into the system |
| View Students | Display all registered student records |
| Search Student | Search student details using ID |
| Update Student | Modify existing student information |
| Delete Student | Remove student records from database |

---

# 🗄️ Database Design

## Student Table

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| student_id | INT | Unique student ID |
| student_name | VARCHAR | Student name |
| age | INT | Student age |
| gender | VARCHAR | Student gender |
| email | VARCHAR | Student email |
| phone | VARCHAR | Contact number |
| course | VARCHAR | Course enrolled |

---

# 📂 Project Structure

```
Student-Management-System

│
├── src
│   ├── model
│   │   └── Student.java
│   │
│   ├── dao
│   │   └── StudentDAO.java
│   │
│   ├── database
│   │   └── DBConnection.java
│   │
│   └── main
│       └── Main.java
│
├── README.md
└── .gitignore
```

---

# ⚙️ How to Run the Project

## Prerequisites

| Software | Version |
|----------|---------|
| Java JDK | 8 or above |
| MySQL | 8.0+ |
| IDE | IntelliJ IDEA / Eclipse |

---

## Steps

### 1. Clone Repository

```bash
git clone https://github.com/your-username/Student-Management-System.git
```

---

### 2. Configure Database

Create database:

```sql
CREATE DATABASE student_management;
```

Update database credentials in:

```
DBConnection.java
```

---

### 3. Run Application

Execute:

```
Main.java
```

---

# 👩‍💻 Developer

|     Name      |      Role      |
|---------------|----------------|
| Rashmi Kumari | Java Developer |

---

# 📄 License

This project is developed for educational purposes.
