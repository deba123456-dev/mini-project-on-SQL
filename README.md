# mini-project-on-SQL

# Student Course Enrollment Database System

A simple SQL-based Student Course Enrollment Management System project demonstrating table creation, relationships, joins, aggregate functions, subqueries, and conditional queries.

---

# Features

- Student Management
- Course Management
- Enrollment System
- SQL Joins
- Aggregate Functions
- Subqueries
- CASE Statements
- Grouping & Filtering

---

# Database Tables

## 1. Students2

Stores student information.

| Column | Data Type | Description |
|---|---|---|
| StudentID | INT | Primary Key |
| Name | VARCHAR(50) | Student Name |
| Age | INT | Student Age |
| Gender | VARCHAR(10) | Male/Female |

---

## 2. Courses2

Stores course details.

| Column | Data Type | Description |
|---|---|---|
| CourseID | INT | Primary Key |
| CourseName | VARCHAR(50) | Course Name |
| Instructor | VARCHAR(50) | Instructor Name |

---

## 3. Enrollments2

Stores enrollment records.

| Column | Data Type | Description |
|---|---|---|
| EnrollmentID | INT | Primary Key |
| StudentID | INT | Foreign Key |
| CourseID | INT | Foreign Key |
| Grade | INT | Student Marks |

---

# SQL Code

## Create Students Table

```sql
CREATE TABLE Students2 (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT,
    Gender VARCHAR(10)
);
