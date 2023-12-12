#  1. Introduction
A Student Management System (SMS) is a System that handles the records of student regarding their information and admission part. A Student Management System (SMS) is designed to help universities for management of their students. This software serves as a centralized repository for managing, processing, and retrieving student data through-out their academic journey. Viewing student data, managing their information and reshuffling, board, semester, faculty and for examination, subject management, scheduling exam, result and related issues are made simple and easy. There are systems where custom search capabilities will be available in finding student information and student records. This functionality can make the system easier to navigate and to use effectively within times. SMS keeps personal data in a form that can be easily accessed and analyzed within a moment to help students.

## 1.1 Purpose
The project is about to handle all the information of the student regarding admission, examination and performances. It also shows every notice of their corresponding departments. It aims to streamline administrative tasks, enhancing communication between administration and students to provide valuable insights into student performance and progress. The project aims at the following matters:
* Automation of admission and enrolment as per category and available seats.
* Managing information of student, faculty and courses.
* Renovating information of all the students consistently.

## 1.2 Intended Audience
The Software Requirements Specification will be used by administrators of the software, business analysts (BAs), project managers (PMs), developers, QA/QC engineers, users (sellers and buyers), marketing staffs, testers, investors etc. 

## 1.3 Intended Use
The system facilitates the retrieval and management of student data in a user-friendly manner. Administrators will use it for overall system management and tracking student information and performance. Students will use it for accessing their academic information, results, important notices etc. Parents will use it for monitoring their child’s educational progress.

## 1.4 Product scope
* Secure registration, login and profile facilities for students.
* Admin can identify the student’s information details.
* Admin can add and remove students.
* Notice facilities for students so that they can get information about their institute.
* Admins can create, update and delete notices.
* Students can easily check their course enrollment and other information.
* Students can easily find their semester results.
* Maintaining the database of student information.

## 1.5 Risk definition
The typical risks that a student information management system will encounter are:
* Weaknesses in authentication and authorization of student identities.
* Server crashes, unavailability of the system and technical issues.
* Security risk is one of the major problems because hackers can breach the network and get information from the database.
* The wrong result for the student is mistakenly posted.

# 2. Overall Description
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

**2.4.2 Database**
* **SQLite**: SQLite is a relational database management system (RDBMS) that is self-contained, serverless, and requires no configuration.

**2.4.3 Django project**
* Django Version: Use the latest stable version of Django. Install it in a virtual environment to manage dependencies.
* Django App Structure: Organize your Django project into apps representing different components of the SMS (e.g., students, courses, grades).
* Database Models: Define Django models to represent the data structure of the SMS.

**2.4.4 Front-end**
* HTML, CSS, JavaScript: Use these languages to create the front-end of the application. Django’s template engine allows you to integrate dynamic conten into your HTML templates.
* Bootstrap or Other Front-End Frameworks: Utilize front-end frameworks like Bootstrap to enhance the user interface.

**2.4.5 Authentication and Authorization**
* Django Authentication System: Leverage Django’s built-in authentication system for user authentication.
* User Roles and Permissions: Implement user roles and permissions to control access to different features of the SMS.

**2.4.6 Deployment and Hosting**
* **Version Control**: Use a version control system like Git for source code management.
* **Continuous Integration/Continuous Deployment (CI/CD):** Set up CI/CD pipelines to automate testing and deployment processes.
* **Docker:** Containerize your Django application using Docker for easier deployment and scalability.

**2.4.7 Security**
* **SSL/TLS:** Enable HTTPS using an SSL/TLS certificate to secure communication.
* **Secure Settings:** Configure Django settings for security, including secret key management, secure cookies, etc.

**2.4.8 Monitoring and Logging**
* **Logging:** Implement logging for debugging and monitoring purposes.
* **Monitoring Tools:** Use monitoring tools (e.g., Sentry, Prometheus) to track errors and performance metrics.

### 2.5 Implementation Constraints
1. **User Constraints**
* Limited concurrent user sessions due to server capacity.
* Restricted data access based on user roles and permissions.
* Limited user registration options (e.g., only authorized email addresses).
2. **System Performance Constraints**
* Performance limitations on older or low-end devices.
* Possible restrictions on network bandwidth that could impact response.
* System scalability constraints with large user base or data volume.
3. **Data Protection and Storage Constraints**
* Limited data storage capacity on the server.
4. **Functionality Constraints**
* Limited feature set in initial release with phased rollout of additional features.
* Limited data exchange capabilities with other platforms and applications.
5. **Additional Constraints**
* Development budget and resource limitations.
* Project timeline and delivery schedule constraints.
* Maintenance and support requirements after initial deployment.

### 2.6 Assumptions
* There will be dependable internet connectivity available to users.
* Users will be familiar with the fundamentals of using computers and surfing the web.
* The educational institution’s network will be the main application for the SMS.
* Data privacy and security measures will be implemented to protect user information.
* The SMS will be regularly maintained and updated to ensure optimal performance and security.
* User registration will be done using valid email addresses or other unique identifiers.
* Users will follow password security rules and generate strong passwords.
* Administrators will have the necessary authority and expertise to manage the SMS.
* Data backups will be performed regularly to prevent data loss.

# 3. Requirements
## 3.1 Functional Requirements
## User Registration
* Students can register in the system
* Student needs to provide some personal information like name , date of birth , academic information ,address, email,phone number etc to register.
### Success
If student provides all required information for registration and after verifying all given information by the authority , If they think that all information provided by the student is valid then registration will be successful.
### Failure:
* If student dose not provide some information those are must required for registration.
* Fake or invalid information provided by the student.
* Poor internet connection during registration process or server issue.

## User Authentication
* Two types of user(Student and Admin) can login in the system.
* System will varify their ID and Password before login.
### Success
If user provide valid id and password and the internet connectivity is normal.
### Failure
* Wrong id and password.
* Attempt to login as an incorrect user type.
* Poor internet connection during registration process or server issue.

## Student Login
* There are two different user interface and access level for two different types of user.
* Students can see their academic results and profile .

### Success
After login successfully student can view their profile , results and notice .
### Failure
* Wrong id and password.
* Poor internet connection during login process or server issue

## Student Profile Lookup and Search
 Admin can see student list, manage all student’s information and see details and search specific student.
### Success
If the login is successful as admin then they can manage student information ,search student, print student list etc.
### Failure
* Search any information that doesn't exist.
* Poor internet connection during login process or server issue.
* Search by wrong information or value.

## Add,update,delete student information
* Admins can add, delete, or update student information like student id, name,update result etc.
* Admins can search for a specific student based on criteria like name or ID or department or hall.

### Success
* Admin successfully adds, deletes, or updates student information by providing valid values.
* Admin searches for a specific student based on criteria like name, ID, department, or hall.

### Failure
* Poor internet connection during registration process or server issue.
* Try add or update any information by invalid value.


### Post or Update Result
* Admin can update student’s results.
* Students can see their academic result which are uploaded by admin.

### Success
* Admin can update result within a valid range for a valid student.
* CGPA should be within 0.00 to 4.00.

### Failure
* System errors and restrictions.
* Connectivity problem or server issue.
* Update result by an invalid value(CGPA : 5).


## Add, delete Notice 
Admins can create and delete notices but can not edit notice . Notice date should be visible to everyone.
### Success
* Admin can create and delete notices.
* Students can view notice with post date

### Failure
* Admin encounters an error while creating or deleting notices.
* Edit attempt.
* Connectivity problem or server issue.

## Application Submission by Student
Students can send application to admin by maintaining the given required format or in an organized way.
### Success
* Students can successfully submit applications to the admin through the system.
* Maintain the application format.

### Failure
* If there's an issue with the submission process (technical errors, server issues) then the submission is not recorded.
* If the application format is invalid.

## Non-Functional Requirements
### Performance
* System should be able to handle many users simultaneously.
* Each operation should be completed with a fixed range of time.

### Security
* User passwords should be securely stored using encryption so that hackers can’t get any important information.

### User Interface
* The user interface should be user-friendly and dose not show anything that is not useful.
* Responsive design for various devices (desktop, tablet, mobile) should be implemented also.

### Reliability
* The system should be available 24/7 with a minimal amount of downtime for maintenance so that user can trust the system .
* Backups of the database should be performed regularly.

### Compatibility
* We can use the system using modern web browsers like Chrome, Firefox, Safari, Edge etc.

### Documentation
* Documentation is useful in many ways like updating and understanding the system easily.

### Maintainability
* Code should be well-organized and documented to facilitate future maintenance.
* The system should be easily upgradable with new features.

# 4. System Features
## 4.1 User Registration
Students can register on the systme by providing their personal information.

## 4.2 User Authentication
Students and admins can login the system with valid ID and password.
## 4.3 Student Dashboard
Personalized interface for students to view profiles and some other information like notice and result.
## 4.4 Admin Dashboard
Exclusive access given to admins to manage all student information and access all information of students.
## 4.5 Information Management
Admins can add, delete, or update student information like name, result etc.
## 4.6 Search Functionality
Admins can search for any particular student based on name , id , hall , department etc.
## 4.7 Result Display
Students can view view their own result.
## 4.8 Notice Management
Admins can create and delete notices which are visible to all students.
## 4.9 Notice date display
Everyone can see notice date.
## 4.10 Search and Reporting
Admins can search for students and download or print student information lists with specific properties.

# 5. Other Nonfunctional Requirements
## 5.1 Performance Requirements
* Sign in within 25 seconds.
* Search results shown within few seconds.
* Valid authentication.
* System should respond to any user interaction quickly.
## 5.2 Safety Requirements
Database may get crushed at any certain time due to virus or operating system failure. There for it is required to take the database backup so that the database is not lost.
## 5.3 Security Requirements
* System will use secure database.
* Student can’t edit or modify existing information except their personal information.

## 5.4 Software Quality Attributes
* The system is easy to use.
* The system will be easy to learn how to operate it.
* The system provide uniform look and feel between all the web pages.
* Data accuracy and integrity.
* Performance efficiency.

# Appendix A
## Glossary
* **SSL/TLS:** Cryptographic protocols called TLS (Transport Layer Security) and SSL (Secure Sockets Layer) are created to enable safe communication over computer networks, usually the internet..
* **CI/CD:** Continuous Integration and Continuous Delivery, often known as Continuous Deployment, or CI/CD, is an acronym for a collection of procedures and equipment designed to streamline and enhance the software development, testing, and deployment processes.
* **SQLite:** SQLite is a relational database management system (RDBMS) that is self-contained, serverless, and requires no configuration.
* **Nginx:** Pronounce it "engine-x" Nginx is a well-known open-source web server and reverse proxy. It is renowned for its excellent concurrent connection management, scalability, and high performance.
* **Sentry:** Sentry is an open-source platform that offers software applications real-time error tracking and monitoring.
* **CAPTCHA:** CAPTCHA is a type of challenge–response test used in computing to determine whether the user is human in order to deter bot attacks and spam
