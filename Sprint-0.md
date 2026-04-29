# Section 1: Project Overwiew

### Problem Description and its software solution
At the Uniminuto, academic planning involves multiple academic programs, study plans,courses, teachers and student groups. The current scheduling process requires a significant effort and coordination, which increases the risk of schedule conflicts, inefficient teachers assignment and limited visibility of academic information for students.
The proposed solution is an academic scheduling web system designed to support the academic planning needs of the Uniminuto. The system automatically generates schedules integrating study plans, courses, teachers, and time limiters.

### Development Team

### Target Audience
<img width="1536" height="1024" alt="b2e187cb-34c3-4148-ab20-de02fd2bdc98" src="https://github.com/user-attachments/assets/ab9e1a20-6f70-456a-989a-1e65e8cb2d4a" />

### Interaction Process
* Students: Register / Login, Watch/verify study plan, Look for a semester, Choose Courses and complete enrollment.
* Teachers: Watch schedule, Watch students, classroom and if needed watch list of students. 
* Administrative Staff: Consult courses (initial-final date, number of students, teacher, classroom, etc.) 
* Academic Directors (Super Admin): Assign/create courses and manage teachers, also manage time tables.


### Glossary
Academic scheduling: it’s the process of assigning courses, teachers and academic resources to academic programs following institutional rules and requirements.
Study Plan: The structure that defines the courses, semester and credits required to complete an academic program.
Course: An academic unit that is part of an academic plan and is delivered by an instructor.
Schedule conflict: Situation in which two or more courses, teachers or academic groups are assigned to the same time slot.
Circular Model: This means there are no prerequisites to select a course. For example, a student can take Calculus 3 without taking Calculus 1 first. The student is free to choose their courses.

The only requirements are English proficiency and having 75% of the academic credits approved in order to do the professional internship.


# Section 2: 


### Functional Requirements
The technique was a brainstorming to collect requirements from ideas and questions that we have, all the work team participate in the activity through a video call with the product owner.

* The system should allow the sign in and the user register 
* The system should allow the creation and management of Uniminuto academic programs.
* The system should allow defining study plans for each program.
* The system should assign teachers to courses.
* The system should generate schedules without conflicts.
* The system should know the type of contract of teachers, like, half-time contract, full time, and others. It also should know the requirements of each one, like minimum and maximum hours of work and teaching allowed.
* The system should know when a teacher can't be assigned to an academic program by maximum hours allowed by his type of contract.
* The system should know the extra activities or time that the teachers have to avoid conflicts of disponibility 
* The system should filter and search the academic programs and subjects.
* The system should have a management of different roles with its respective capacities and privileges.
* The system should import an excel document (actual database) to use  the  information in it.
* The system should take into account the quantity of credits and courses of the students to put academic restrictions.
* The system should open a new course if there are 5 or more students in the queue.
* The system should assign an unique ID to the courses.
* The system should, depending on the user, show an interface of schedule with the necessary information for each user.

### Competitor Analysis
Internal Academic Management System – Universidad de Antioquia (UdeA)

Company:
Developed and managed internally by Universidad de Antioquia (UdeA).

Cost:
Internal institutional system
Not available as a commercial product
No public pricing information

Description:
The University of Antioquia uses an internal academic management system that allows students and instructors to consult academic information such as courses, schedules, and instructor assignments. Academic scheduling is mainly managed by administrative staff.

Difference compared to our proposed solution:
The UdeA system is designed specifically for its own institutional needs and does not focus on automated scheduling.
The proposed solution focuses on automatic schedule generation, conflict prevention, and flexibility, allowing it to be adapted to different universities such as UNIMINUTO, regardless of the number of academic programs.

EPIK Eafit:
Developed internally by EAFIT University.

Cost:
Not a commercial product.
Restricted to internal institutional use.
No public pricing or license available.

Description:
EPIK is an internal academic and administrative platform used by EAFIT. It includes academic scheduling, instructor assignment, and schedule consultation for students and instructors.

Difference compared to our proposed solution:
Unlike EPIK, which is a closed system designed only for one university, our solution is generic and configurable, allowing it to be adapted to other institutions such as UNIMINUTO.

Moodle (with scheduling plugins):
Company
Moodle Pty Ltd. (open-source platform with external service providers).

Cost:
The core software is free (open source).
Additional costs may apply for hosting, support, customization, and plugins.

Description:
Moodle is a widely used Learning Management System (LMS). Through plugins or extensions, it allows basic scheduling features such as course calendars and schedule visualization for students and instructors.

Difference compared to our proposed solution;
The proposed solution focuses only on academic scheduling automation, while Moodle is a general LMS. Our system prioritizes automatic assignment of courses and instructors without schedule conflicts, which is not Moodle’s main feature.



# Section 3: User Story Mapping and Backlog

### Story Mapping + Visioning

Link: https://1drv.ms/x/c/ce2fcad4ee4932f7/IQDFu98_Sy7TTad5cwTegjMuAcP8meVzNfg9vtAXzbtClUA?e=nZ38q6

### Backlog

https://github.com/users/agarciac5/projects/3

### Sprint 1 Planning

- Sprint 1 Focus: Foundation & Data Setup

Key Deliverables Across All Users:

1. Authentication system (registration, login, roles)
2. Academic structure (programs, study plans, courses)
3. Data migration from Excel
4. Basic configuration (semesters, classrooms)
5. Initial dashboards for all user types

For more information go to https://github.com/agarciac5/Project-Planner/issues and filter by sprint or assignee

- Effort estimation: 

| User Story                         | Priority | Effort |
|-----------------------------------|----------|--------|
| US 2: User Login                  | Medium   | 3      |
| US 3: Create Academic Program     | High     | 5      |
| US 4: Define Study Plan           | High     | 8      |
| US 5: Create Course               | High     | 5      |
| US 16: Import Data from Excel     | High     | 8      |
| US 17: Manage Classrooms          | Medium   | 5      |
| US 18: Configure Semester Periods | High     | 3      |

- Sprint 1 Deliverables:

1. Directors can create programs and study plans
2. Directors can create courses
3. Directors can import existing data from Excel
4. Classrooms and semesters can be configured
5. Basic, but functional dashboard


# Section 4: Architecture Design 

### Non Functional Requirements:

### Performance

The system shall generate academic schedules in a maximum time of 5 seconds under normal load conditions.

The system shall support at least 100 ~ 200 concurrent users without noticeable performance degradation.

Schedule queries performed by students shall have a response time of no more than 2 seconds.

### Availability and Reliability

The system shall maintain an availability of at least 90% ~ 95% during active academic periods.

The system shall ensure data persistence in the event of unexpected failures.

The system shall allow data recovery in case of system failures.

### Security

The system shall implement authentication and role-based authorization for students, professors, and administrators.

The system shall ensure the confidentiality of personal data through encryption mechanisms.

The system shall be protected against common security attacks such as SQL injection, XSS, and CSRF.

The system shall log critical user actions for auditing purposes.

### Usability

The system shall provide a guided web interface.

The system shall allow students to clearly and organizedly view their academic schedules.

The system shall be accessible through the most commonly used web browsers.

The system shall display clear and informative messages when schedule conflicts or errors occur.

### Scalability

The system shall support the addition of new academic programs without affecting existing functionality.

The system shall handle growth in the number of students, professors, and courses.

### Maintainability

The system shall be developed following recognized coding and documentation standards.

The system shall allow updates to scheduling and assignment rules without requiring system redesign.

The system shall facilitate error correction and functional enhancements.

### Portability and Compatibility

The system shall be accessible from desktop computers.

The system shall operate correctly on modern operating systems.

The system shall be compatible with widely used relational database management systems.

### Scope
The MVP of PROJECT PLANNER is a web-based academic planning system for UNIMINUTO focused on delivering the minimum value cycle of the solution:

(a) Load and manage essential academic information → (b) automatically generate conflict-free schedules → (c) visualize schedules according to user role.

**The MVP includes:**

* User registration, login, and role-based access (students, teachers, administrative staff, Academic Director as super admin).

* Management of academic programs, courses, and study plans following the Circular Model rules and institutional restrictions.

* Teacher management with contractual hour limits and unavailable time blocks.

* Automatic generation of schedules without conflicts between teachers, courses, groups, classrooms, and time slots.

* Academic load restrictions for students based on credits and course limits.

* Automatic opening of new course groups when five or more students are in the waiting queue.

* Role-based schedule visualization.

* Initial system population through Excel data import from the current institutional base.

**Out of Scope for the MVP**

* Integration with external institutional systems (beyond Excel import).

* Advanced reports, analytics, or BI dashboards.

* Advanced optimization of the scheduling algorithm beyond conflict prevention.

* LMS features, financial modules, evaluations, or academic grading systems.

### Domain
The domain of PROJECT PLANNER represents the academic planning environment of UNIMINUTO and the conceptual entities required to automatically generate conflict-free schedules.

The system models the real academic world through the following main entities:

* User: any person interacting with the system.
* Role: defines permissions (student, teacher, administrative staff, academic director).
* AcademicProgram: degree program offered by the institution.
* StudyPlan (Pensum): structure of courses and academic rules under the Circular Model.
* Course: academic unit with a unique identifier.
* AcademicTerm: academic period (semester).
* CourseGroup (Section): instance of a course offered in a term.
* Teacher: instructor assigned to course groups.
* TeacherContract: defines contract type and allowed working hours.
* AvailabilityBlock: time blocks where a teacher is not available.
* TimeSlot: time interval used for scheduling.
* Schedule: result of valid assignments without conflicts.
* Enrollment (Queue): student enrollment and waiting list that can trigger new group creation.
* ImportJob: process that loads initial data from Excel.

**Domain Relationships and Business Rules**

These entities are related through academic business rules:

* Programs contain study plans; study plans contain courses.
* Courses may have multiple groups in a term.
* Groups are assigned to teachers and time slots.
* Teachers are restricted by contract hours and availability blocks.
* Conflicts occur when incompatible resources share the same time slot.
* Students enroll in groups, and queues larger than five students allow automatic group creation.
* The schedule is the final coordination of all these elements without violating constraints.

This domain model directly supports the automatic scheduling process defined in the project scope.

### Domain Class Diagram
(https://drive.google.com/file/d/1OjqaMUtO1VSng0V7OX1zx7sjiKTCqHHb/view?usp=sharing)
### Component Description

The component architecture of PROJECT PLANNER is organized into four main functional blocks that separate responsibilities and reduce coupling between modules. Each block exposes services through well-defined interfaces, allowing the system to remain modular, scalable, and maintainable.

The components are grouped as follows:

* Access & Support
* Academic Core
* Teaching & Resources
* Scheduling & Enrollment
* Web UI (Portal) as the external interaction layer

**Access & Support**

This block contains transversal services used by the entire system.

* Authentication: manages user login, authentication, and role-based authorization.
* UserManagement: stores and manages user and role information.
* ImportService: loads initial academic data from the institutional Excel file into the system.

These services are required before any academic or scheduling operation can occur.

**Academic Core**

This block represents the fundamental academic structure of the institution.

* AcademicProgram: manages the academic programs offered by the university.
* StudyPlan (Pensum): defines the academic structure and rules of each program under the Circular Model.
* CourseManagement: manages courses and their identifiers.
* AcademicTerm: defines the academic periods (semesters).

These components provide the academic information required for enrollment and schedule generation.

**Teaching & Resources**

This block models the real-world resources that create constraints in scheduling.

* TeacherManagement: manages teacher information and assignments.
* AvailabilityManagement: defines time blocks where teachers are not available.
* ClassroomManagement: manages classrooms and their availability.
* TimeSlotCatalog: defines the available time slots for scheduling.

These resources are consumed by the scheduling engine to prevent conflicts.

**Scheduling & Enrollment**

This block contains the core logic of the system.

* EnrollmentQueue: manages student enrollment and the waiting list. If five or more students are waiting, a new group can be created automatically.
* SchedulingService: generates schedules by combining courses, teachers, classrooms, and time slots.
* ConflictEngine: validates that no conflicts exist before confirming assignments.
* SchedulePublication: allows schedules to be queried and displayed according to the user role.

**Web UI (Portal)**

This component represents the web interface used by students, teachers, administrative staff, and academic directors.

The Web UI does not interact directly with internal logic. Instead, it consumes the services exposed by the system through interfaces such as authentication, enrollment, and schedule query, ensuring separation between presentation and business logic.

### Component Diagram 
(https://drive.google.com/file/d/1FgXBeZxSt9qMfwWqmDmcV7P4OYicVSFs/view?usp=sharing)
# Section 5: Mockup
 
<img width="1253" height="654" alt="image" src="https://github.com/user-attachments/assets/db290aac-d737-4ddc-9d4a-c818edac471b" />
<img width="1254" height="666" alt="image" src="https://github.com/user-attachments/assets/7db14e36-12d4-4ac3-8156-1b69350c7980" />
<img width="1271" height="656" alt="image" src="https://github.com/user-attachments/assets/e10a46ac-e915-4be4-91b4-ee904c85502d" />


# Section 6: Evidences

This section presents the evidence collected during the sprint to support the work completed by the team. The evidence includes screenshots, repository activity, test execution, project documentation, and any relevant artifacts related to the sprint deliverables.

## Evidence Repository

The evidence files are stored in the repository inside the `Evidences` folder.

**Evidence folder:**  
https://github.com/agarciac5/Project-Planner/tree/main/Evidences


## Visual Evidence
<img width="1139" height="747" alt="Captura de pantalla 2026-04-29 122808" src="https://github.com/user-attachments/assets/7861b2d1-b2ed-4371-b037-64e5f0b64cd2" />
<img width="1145" height="749" alt="Captura de pantalla 2026-04-29 122831" src="https://github.com/user-attachments/assets/8e25c5fc-26a6-4673-a578-60490
<img width="1133" height="684" alt="Captura de pantalla 2026-04-29 121524" src="https://github.com/user-attachments/assets/95e9540b-f6de-42a0-9af2-0b66e1e4ab64" />
11ff2a8" />


## Summary

The evidence shown above supports the progress made during this sprint and helps demonstrate the implementation, validation, and documentation of the project work. These artifacts provide proof of the team's activities and serve as a reference for reviewing the sprint outcomes.
