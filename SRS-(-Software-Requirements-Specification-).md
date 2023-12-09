# Introduction
A Student Management System (SMS) is a System that handles the records of student regarding their information and admission part. A Student Management System (SMS) is designed to help universities for management of their students. This software serves as a centralized repository for managing, processing, and retrieving student data through-out their academic journey. Viewing student data, managing their information and reshuffling, board, semester, faculty and for examination, subject management, scheduling exam, result and related issues are made simple and easy. There are systems where custom search capabilities will be available in finding student information and student records. This functionality can make the system easier to navigate and to use effectively within times. SMS keeps personal data in a form that can be easily accessed and analyzed within a moment to help students.

# Purpose
The project is about to handle all the information of the student regarding admission, examination and performances. It also shows every notice of their corresponding departments. It aims to streamline administrative tasks, enhancing communication between administration and students to provide valuable insights into student performance and progress. The project aims at the following matters:
* Automation of admission and enrolment as per category and available seats.
* Managing information of student, faculty and courses.
* Renovating information of all the students consistently.

# Intended Audience
The Software Requirements Specification will be used by administrators of the software, business analysts (BAs), project managers (PMs), developers, QA/QC engineers, users (sellers and buyers), marketing staffs, testers, investors etc. 

# Intended Use
The system facilitates the retrieval and management of student data in a user-friendly manner. Administrators will use it for overall system management and tracking student information and performance. Students will use it for accessing their academic information, results, important notices etc. Parents will use it for monitoring their child’s educational progress.

# Product scope
* Secure registration, login and profile facilities for students.
* Admin can identify the student’s information details.
* Admin can add and remove students.
* Notice facilities for students so that they can get information about their institute.
* Admins can create, update and delete notices.
* Students can easily check their course enrollment and other information.
* Students can easily find their semester results.
* Maintaining the database of student information.

# Risk definition
The typical risks that a student information management system will encounter are:
* Weaknesses in authentication and authorization of student identities.
* Server crashes, unavailability of the system and technical issues.
* Security risk is one of the major problems because hackers can breach the network and get information from the database.
* The wrong result for the student is mistakenly posted.

# Overall Description
This section includes details about what is and is not expected of our Student Management System (SMS) in addition to which cases are intentionally unsupported and assumptions that will be used in the creation of the Student Management System (SMS).

## 2.1 User Classes and Characteristics
The Student Management System (SMS), a web-based application, is intended to manage and arrange various aspects of a student’s life in an educational setting. The SMS primarily caters to two user groups: administrators and students. It provides a centralized platform to manage student records, progress, and academic outcomes.

## 2.2 User Classes and Characteristics
### 2.2.1 Student
* Enrolled in the educational institution
* Access to student dashboard
* View and update personal information
* Access results and notices
* Ability to search for information
* Ability to generate reports
### 2.2.2 Administrator
* Manages the student management system
* Access to student dashboard
* Create, edit, and delete student accounts
* Publish results
* Manage notices and announcements
* Generate reports

### 2.3 User Needs
**1. Student**
* Using their email address or other pertinent information, quickly create an account.
* Create a strong password and get secure password recovery option.
* Easily to the student dashboard after logging in successfully.
* Update personal data, such as emergency contacts and contact details.
* Get access to announcements and outcomes that are pertinent to their academic path.
* Make use of the search feature to find specific information fast.
* Create reports for your own records and comprehension of your academic progress.

**2. Administrator**
* Create, modify, and oversee student accounts with efficiency.
* Assign suitable access privileges according to user roles, such as administrator and student.
* Accurate data may be easily added, edited, and updated for students’ records..
* Results will be published and made available to students via the system.
* Make and oversee announcements, notices, and other critical communications.
* Produce thorough reports on attendance, academic performance, and other pertinent data.

### 2.4 Operating Environment
**2.4.1 Web Server**
Nginx or Apache: Use a web server like Nginx or Apache to serve static files and act as a reverse proxy for the Django application. Both servers are well-documented for Django deployment.
