Student Management System – SQL Project
📌 Project Overview

This project is a Student Management System developed using MySQL. It manages student records, departments, courses, instructors, and student enrollments.

The project demonstrates fundamental and advanced SQL concepts, including database creation, table creation, data insertion, updating, deletion, joins, aggregate functions, subqueries, and window functions.

🛠️ Technologies Used
Database: MySQL
Language: SQL
Concepts: DDL, DML, DQL, Joins, Subqueries, Aggregate Functions, Window Functions
🗄️ Database Structure

Database Name: final

The database contains five tables:

1. Students

Stores student information.

StudentID (Primary Key)
FirstName
LastName
Email (Unique)
BirthDate
EnrollmentDate
2. Departments

Stores department information.

DepartmentID (Primary Key)
DepartmentName
3. Courses

Stores available courses.

CourseID (Primary Key)
CourseName
DepartmentID (Foreign Key)
Credits
4. Instructors

Stores instructor information.

InstructorID (Primary Key)
FirstName
LastName
Email (Unique)
DepartmentID (Foreign Key)
Salary
5. Enrollments

Stores student course enrollment information.

EnrollmentID (Primary Key)
StudentID (Foreign Key)
CourseID (Foreign Key)
EnrollmentDate
🔗 Database Relationships
One department can have multiple courses.
One department can have multiple instructors.
One student can enroll in multiple courses.
One course can have multiple students.
Students and courses have a many-to-many relationship through the Enrollments table.
📊 Project Data
Table	Records
Students	20
Departments	5
Courses	20
Instructors	20
Enrollments	27
🚀 SQL Operations Performed
1. Basic Database Operations
Display all records from all five tables.
Update student information.
Update department details.
Update course information.
Update instructor salary.
Update enrollment dates.
Delete records from tables.
2. Filtering Data
Retrieve students enrolled after 2022.
Filter records using WHERE conditions.
3. Joins
INNER JOIN
LEFT JOIN
Multiple table JOIN operations.
4. Aggregate Functions
AVG() – Calculate average course credits.
MAX() – Find maximum instructor salary.
COUNT() – Count enrolled students.
SUM() – Calculate running enrollment totals.
5. Grouping and Conditions
GROUP BY
HAVING
DISTINCT
LIMIT
6. Subqueries
Find students enrolled in courses having more than 10 students.
7. Date Functions
YEAR()
CURDATE()
DATE_SUB()
8. String Functions
CONCAT() – Combine instructor first and last names.
9. Window Functions
SUM() OVER() – Calculate running total of daily enrollments.
10. Conditional Statements
CASE WHEN – Classify students as Senior or Junior based on enrollment date.
📁 Project Files
text
Student-Management-System/
│
├── README.md
│
└── Student_Management_System.sql

⚙️ How to Run the Project
Install MySQL Server or MySQL Workbench.
Open MySQL Workbench.
Create a new SQL query tab.
Copy and paste the SQL project code.
Execute the complete SQL script.
The database named final will be created automatically.
Run the SELECT queries to view the results.
🎯 Learning Objectives

Through this project, I practiced:

Creating and managing relational databases.
Designing tables with primary and foreign keys.
Inserting, updating, and deleting records.
Retrieving data using SQL queries.
Working with different types of JOINs.
Using aggregate and string functions.
Writing nested queries and subqueries.
Applying window functions.
Working with date and conditional functions.
👨‍💻 Author
***INDRAJIT SINH ***