# Student Attendance Portal (JSP + Servlet)
## Overview
A simple web application to mark and store student attendance using JSP for frontend and Servlet + JDBC for backend.

### Features
- JSP form for attendance input
- Servlet handles data and inserts into database
- MySQL used for backend storage

### How to Run
1. Create MySQL database `studentdb`.
2. Run this SQL:
   ```sql
   CREATE TABLE attendance (
       id INT AUTO_INCREMENT PRIMARY KEY,
       student_id VARCHAR(50),
       date DATE,
       status VARCHAR(10)
   );
   ```
3. Deploy project on Apache Tomcat.
4. Access: `http://localhost:8080/StudentAttendancePortal/index.jsp`
