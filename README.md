
-- 1. CREATE TABLES

CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    age INT,
    city VARCHAR(50)
);

CREATE TABLE Courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(50),
    duration INT
);

CREATE TABLE Marks (
    marks_id INT PRIMARY KEY,
    student_id INT,
    subject VARCHAR(50),
    marks INT,
    FOREIGN KEY (student_id) REFERENCES Students(student_id)
);

CREATE TABLE Enrollment (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    FOREIGN KEY (student_id) REFERENCES Students(student_id),
    FOREIGN KEY (course_id) REFERENCES Courses(course_id)
);


-- 2. INSERT RECORDS

INSERT INTO Students VALUES
(1, 'Shaima', 19, 'Nashik'),
(2, 'Farah', 20, 'Pune'),
(3, 'Anam', 19, 'Mumbai'),
(4, 'Rutuja', 20, 'Nashik'),
(5, 'Anushka', 19, 'Pune');

INSERT INTO Courses VALUES
(101, 'Artificial Intelligence', 4),
(102, 'Data Science', 3),
(103, 'Web Development', 2),
(104, 'Python Programming', 3);

INSERT INTO Marks VALUES
(1, 1, 'SQL', 85),
(2, 2, 'SQL', 90),
(3, 3, 'SQL', 75),
(4, 4, 'SQL', 65),
(5, 5, 'SQL', 95);

INSERT INTO Enrollment VALUES
(1, 1, 101),
(2, 2, 102),
(3, 3, 103),
(4, 4, 104),
(5, 5, 101);


-- 3. ALTER TABLE

ALTER TABLE Students
ADD email VARCHAR(100);



-- Add email column (already added, no need to run again)

-- Rename city column to location
EXEC sp_rename 'Students.city', 'location', 'COLUMN';


EXEC sp_rename 'Students.city', 'location', 'COLUMN';


-- 4. SELECT QUERIES

SELECT * FROM Students;

SELECT student_name, age
FROM Students;

SELECT * FROM Courses;

SELECT * FROM Marks;

SELECT * FROM Enrollment;


-- 5. ORDER BY

SELECT * FROM Students
ORDER BY student_name ASC;

SELECT * FROM Marks
ORDER BY marks DESC;


-- 6. WHERE CLAUSE

SELECT * FROM Students
WHERE age > 19;

SELECT * FROM Students
WHERE age < 20;

SELECT * FROM Students
WHERE student_id = 1;

SELECT * FROM Marks
WHERE marks > 80;

SELECT * FROM Marks
WHERE marks < 80;

SELECT * FROM Marks
WHERE marks = 90;

SELECT * FROM Students
WHERE student_name LIKE 'A%';


-- 7. AGGREGATE FUNCTIONS

SELECT COUNT(*) AS Total_Students
FROM Marks;

SELECT SUM(marks) AS Total_Marks
FROM Marks;

SELECT AVG(marks) AS Average_Marks
FROM Marks;

SELECT MAX(marks) AS Highest_Marks
FROM Marks;

SELECT MIN(marks) AS Lowest_Marks
FROM Marks;


-- 8. INNER JOIN

SELECT Students.student_name, Marks.subject, Marks.marks
FROM Students
INNER JOIN Marks
ON Students.student_id = Marks.student_id;


-- 9. LEFT JOIN

SELECT Students.student_name, Marks.marks
FROM Students
LEFT JOIN Marks
ON Students.student_id = Marks.student_id;


-- 10. RIGHT JOIN

SELECT Students.student_name, Marks.marks
FROM Students
RIGHT JOIN Marks
ON Students.student_id = Marks.student_id;


-- 11. INNER JOIN (STUDENTS AND COURSES)

SELECT Students.student_name, Courses.course_name
FROM Students
INNER JOIN Enrollment
ON Students.student_id = Enrollment.student_id
INNER JOIN Courses
ON Enrollment.course_id = Courses.course_id;
