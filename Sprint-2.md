
# Bussines Case 

# Finances

## Pre-Operation Budget

The pre-operative budget covers the costs required to develop, prepare, and deliver the Project Planner web application before it begins operation. The estimate was organized following the logic of personnel, equipment, digital assets, transportation, intellectual property, and initial advertising costs. All values are expressed in Colombian pesos and are approximations for an academic MVP.

| **Item** | **Unit** | **Unit Cost** | **Quantity** | **Subtotal** |
| --- | --- | --- | --- | --- |
| PERSONNEL | Hour/person | $40,000 | 950 | $38,000,000 |
| EQUIPMENT | Device | $2,500,000 | 5 | $12,500,000 |
| DIGITAL ASSET LICENSES | Package | $1,800,000 | 1 | $1,800,000 |
| TRANSPORTATION | Trip | $20,000 | 30 | $600,000 |
| INTELLECTUAL PROPERTY REGISTRATION | Filing | $1,000,000 | 1 | $1,000,000 |
| ADVERTISING | Package | $1,200,000 | 1 | $1,200,000 |
| **TOTAL** |  |  |  | **$55,100,000** |

This table provides the approximate budget required to develop the product or service and leave it ready for operation.

## Operations Budget

Once the development budget is established, the costs of distributing, maintaining, and running the platform are budgeted. These costs are divided into fixed and variable costs.

### Fixed Costs

Costs that remain constant regardless of the number of users or clients. Approximate monthly values are estimated.

| **Item** | **Monthly Cost** |
| --- | --- |
| Cloud hosting, application server, and database | $300,000 |
| Domain, SSL certificate, institutional email, and basic digital services | $120,000 |
| Backups, monitoring, and storage | $150,000 |
| Preventive and corrective technical system maintenance | $1,200,000 |
| Functional support and basic training for administrative users | $500,000 |
| Administration, communications, and operational service tracking | $200,000 |
| **TOTAL MONTHLY FIXED COSTS** | **$2,470,000** |

### Variable Costs

Costs associated with the number of users, clients, requests, or processes carried out within the platform.

| **Item** | **Unit** | **Cost per unit or client** |
| --- | --- | --- |
| Processing and storage per active user per month | Active user/month | $800 |
| Notifications, emails, or messages per user per month | Active user/month | $300 |
| Additional support per client institution | Institution/month | $150,000 |
| Training per new administrative user | Administrative user | $30,000 |
| Academic rule adjustments per special request | Request | $120,000 |
| Bulk schedule generation per academic period | Academic period | $50,000 |

These values allow estimation of how operational costs increase as the number of students, teachers, administrators, or institutions using the application grows.

# Risks

## Risk Inventory

The following table identifies the main risks associated with the development and operation of Project Planner. Technical, functional, data, security, testing, user, and project tracking risks were all considered.

| **Code** | **Risk** | **Description** |
| --- | --- | --- |
| R1 | Server or hosting service failure | The system could be temporarily unavailable due to server failures, network issues, or infrastructure errors. |
| R2 | Loss or corruption of academic data | Information about programs, courses, teachers, classrooms, or groups could be lost or damaged during import, editing, or storage. |
| R3 | Schedule generation with conflicts | The system could generate schedules with conflicts if academic rules, teacher availability, or constraints are incomplete or misconfigured. |
| R4 | MVP development delay | Some functionalities committed for the sprint might not be completed on time due to poor organization, technical errors, or overly broad scope. |
| R5 | Low user acceptance | Students, teachers, or administrators might find the application difficult to use if the interface is unclear or does not meet their real needs. |
| R6 | Unauthorized access or security breach | Users without permissions could access sensitive information or perform actions outside their role. |
| R7 | Insufficient automated testing | Critical errors could reach the MVP if automated tests are not implemented for the main and alternative flows. |
| R8 | Changes in academic or administrative rules | The institution could modify scheduling conditions, teacher contracts, groups, or constraints, affecting the system's logic. |
| R9 | Poor quality of data imported from Excel | The initial file may contain incomplete, duplicate, or inconsistent data, which would affect schedule generation. |
| R10 | Low availability of the Product Owner or stakeholders | Lack of timely feedback can cause poor design decisions, delays, or features that do not address the real problem. |

## Qualitative Risk Analysis

The following table summarizes root causes, effects, existing controls, and qualitative ratings.

| **Code** | **Root Cause(s)** | **Effects or Impacts** | **Existing Controls** | **Control Rating** |
| --- | --- | --- | --- | --- |
| R1 | Dependency on cloud services, configuration errors, or lack of monitoring. | Interruption of schedule consultation and generation during academic periods. | Use of stable hosting, backups, and basic monitoring. | Moderate |
| R2 | Database errors, insufficient validations, or failures during Excel import. | Incorrect schedules, loss of traceability, and administrative rework. | Prior data validation, backup of original file, and database persistence. | Moderate |
| R3 | Incomplete rules, inconsistent data, or algorithm without sufficient test cases. | Conflicts between teachers, classrooms, groups, or activities, affecting academic planning. | Conflict engine, availability validation, classrooms, and teacher contract limits. | Moderate |
| R4 | Large stories, poor prioritization, technical blockers, or debt from previous sprint. | Incomplete deliverables, less MVP progress, and risk during the presentation. | Sprint planning, backlog tracking, and team progress review. | Moderate |
| R5 | Design without early validation, unclear flows, or unfamiliar language. | Reduced application usage and rejection of the proposed solution. | Guided interface design and usability testing protocol planning. | Moderate |
| R6 | Authentication errors, insufficient permissions, or incomplete validations on administrative routes. | Exposure of personal data, improper changes to academic information, and loss of trust. | Authentication, roles, form validations, and permission controls. | Moderate |
| R7 | Limited development time, manual-only testing, or lack of a testing strategy. | Regressions, failures during the technical demo, and low product quality. | Testing strategy and test cases for Sprint 2 functionalities. | Weak |
| R8 | Institutional changes, curriculum adjustments, new teacher workload rules, or calendar changes. | Rework in business rules and adjustments to the scheduling algorithm. | Modular design and rules separated from the interface. | Moderate |
| R9 | Manual data sources, repeated names, empty fields, or different formats. | Errors in courses, teachers, classrooms, or groups generated by the application. | Import with manual review and basic validations. | Weak |
| R10 | Difficulty scheduling reviews, low availability, or delayed responses. | Blockers in functional decisions and reduced alignment with user needs. | Follow-up meetings and sprint decision logging. | Moderate |

## Probability and Impact Matrix

| **PROBABILITY / IMPACT** | **Negligible** | **Marginal** | **Moderate** | **Critical** | **Catastrophic** |
| --- | --- | --- | --- | --- | --- |
| **Certain** | Low Risk | Moderate Risk | High Risk R3 | Extreme Risk | Extreme Risk |
| **Very Likely** | Minimal Risk | Low Risk | Moderate Risk R4, R9 | Moderate Risk | Extreme Risk |
| **Possible** | Minimal Risk | Low Risk R10 | Moderate Risk R5, R8 | Moderate Risk R1, R7 | High Risk R2 |
| **Unlikely** | Minimal Risk | Low Risk | Low Risk | Moderate Risk | High Risk R6 |
| **Rare** | Minimal Risk | Minimal Risk | Low Risk | Moderate Risk | High Risk |

**Risk rating summary:**

| **Code** | **Probability** | **Impact** | **Risk Level** |
| --- | --- | --- | --- |
| R1 | Possible | Critical | Moderate Risk |
| R2 | Possible | Catastrophic | High Risk |
| R3 | Certain | Moderate | High Risk |
| R4 | Very Likely | Moderate | Moderate Risk |
| R5 | Possible | Moderate | Moderate Risk |
| R6 | Unlikely | Catastrophic | High Risk |
| R7 | Possible | Critical | Moderate Risk |
| R8 | Possible | Moderate | Moderate Risk |
| R9 | Very Likely | Moderate | Moderate Risk |
| R10 | Possible | Marginal | Low Risk |

## RACI Matrix

RACI stands for: R = Responsible, A = Accountable, C = Consulted, I = Informed.

| **ID** | **Activity** | **PO** | **Scrum Master (Dorian)** | **Tech Lead (Juan)** | **Developer (Alejandro)** | **Tester (Carlos)** | **Tester (Sebastian)** | **Stakeholder** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Identify project risks | A | R | C | C | C | C | I |
| 2 | Analyze probability and impact | C | A/R | R | C | C | C | I |
| 3 | Define mitigation strategies | A | R | R | C | C | C | C |
| 4 | Implement technical mitigations | I | I | A | R | C | C | I |
| 5 | Validate mitigations through testing | I | C | C | R | A/R | A/R | I |
| 6 | Monitor risks during the sprint | C | A/R | C | I | I | I | I |
| 7 | Communicate risks to client or professor | A | R | C | I | I | I | I |

## Mitigation Strategies

After identifying and analyzing the risks associated with the project, response strategies are proposed to reduce the probability or impact of each risk. Strategies include responsible parties and expected evidence to facilitate sprint tracking.

| **Code** | **Risk** | **Response Type** | **Mitigation Strategy** | **Responsible** | **Evidence or Indicator** |
| --- | --- | --- | --- | --- | --- |
| R1 | Server or hosting service failure | Mitigate | Define periodic backups, monitor availability, and document a recovery plan to restore service quickly. | Tech Lead / Developer | Verified backups, active monitoring, and documented recovery procedure. |
| R2 | Loss or corruption of academic data | Mitigate | Implement automatic backups, validations before saving critical information, and version control of the initial Excel file. | Tech Lead / Developer | Backup log, import validations, and tested restoration. |
| R3 | Schedule generation with conflicts | Mitigate | Clearly define conflict rules and run tests with real cases and edge cases before publishing schedules. | Tech Lead / Tester | Overlap test cases, conflict report, and algorithm results. |
| R4 | MVP development delay | Mitigate | Prioritize critical user stories, break large tasks into subtasks, and document anything that does not fit the sprint as technical debt. | Scrum Master | Updated backlog, task board, and technical debt log. |
| R5 | Low user acceptance | Mitigate | Plan usability tests with end users, collect feedback, and simplify main flows before the next delivery. | Product Owner / Tester | Usability protocol, test tasks, and prioritized improvement list. |
| R6 | Unauthorized access or security breach | Mitigate | Review role-based permissions, protect administrative routes, validate forms, and test access for students, teachers, and administrators. | Tech Lead / Developer | Permission tests, protected routes, and reviewed role matrix. |
| R7 | Insufficient automated testing | Mitigate | Create at least two automated tests per delivered functionality: one for the happy path and one for an alternative flow. | Tester / Developer | Unit tests, integration tests, pull request execution, and coverage report. |
| R8 | Changes in academic or administrative rules | Mitigate | Keep academic rules configurable and separate business logic from the interface to allow changes without redesigning the entire system. | Tech Lead / Product Owner | Configurable parameters and academic rules documentation. |
| R9 | Poor quality of data imported from Excel | Mitigate | Create import validations to detect empty fields, duplicates, incorrect formats, and non-existent relationships before loading definitive data. | Developer / Tester | Import error report and corrected file before loading. |
| R10 | Low availability of the Product Owner or stakeholders | Active acceptance | Schedule reviews in advance, leave specific questions, and document agreements to avoid development blockers. | Scrum Master | Meeting minutes, logged decisions, and follow-up commitments. |

These strategies aim to reduce the probability of risk occurrence or lessen their impact if they materialize. Each risk is also assigned a primary responsible party and a tracking evidence indicator.

# Usability Testing Protocol


**Project:** Project-Planner: Academic Schedule Management System
**Standard:** ISO 9241-11
**Planning phase:** Sprint 2 | **Execution phase:** Sprint 3

---

## 1. Main Objective

Evaluate the usability of the Project Planner web application to ensure an effective, efficient, and satisfactory experience for all end users. The evaluation is structured around the three usability dimensions defined by ISO 9241-11: **effectiveness** (whether users complete tasks correctly), **efficiency** (time and effort required), and **satisfaction** (the user's subjective experience).

A total of **21 tests** were planned, one per User Story, covering all four user roles defined in the system. Tests were planned during Sprint 2 and will be executed during Sprint 3.

---

## 2. Methodology

Tests will be conducted individually with one participant at a time. The moderator assigns tasks without providing guidance on how to complete them, observing natural interaction with the system. Sessions are recorded for later analysis and metrics are collected through direct observation, a stopwatch, and a SUS questionnaire at the end of each session.

**Equipment and tools:**
- Desktop or laptop computer per participant
- Windows 10/11, Chrome or Edge (latest version)
- Stopwatch or timer
- Session recording software
- Printed informed consent form
- Printed SUS questionnaire

---

## 3. Test Logistics

**Location:** Computer lab or administrative meeting room with stable internet connection.
**Date:** To be defined during Sprint 3.
**Duration:** 20–30 minutes per participant. 15 minutes of preparation before each session.

**Roles and Responsibilities:**
- **2 moderators:** Guide the session, deliver task instructions, take notes.
- **1 observer:** Records errors, hesitations, and unexpected behaviors.
- **Test participants:** Execute assigned tasks (see Section 4).

---

## 4. Participant Sample

Tests are organized by the four user roles defined in Project Planner. At least one representative participant per role is required.

| Role | Profile |
|---|---|
| Academic Director | Responsible for academic planning: programs, courses, teachers, schedules. Intermediate digital literacy. |
| Teacher | University teacher who consults schedules and student rosters. Basic-to-intermediate digital literacy. |
| Student | Undergraduate student in the enrollment period. Regular use of digital devices. |
| Administrative Staff | Records and academic control staff. Regular use of management systems. |

---

## 5. Session Activity Flow

1. Equipment setup and technical review.
2. User contextualization: explanation of the study's purpose. Participants are informed that the **system** is being evaluated, not them.
3. Signing of the informed consent form.
4. Session execution: task assignment, observation, and metric recording.
5. Post-task questions and SUS questionnaire.
6. Thank you and closing.

---

## 6. Hypotheses, Tasks, and Questions

---

### Role: Academic Director

---

#### Hypothesis 1 · Program and Study Plan Setup (US 3, US 4, US 5)

If the program and course creation forms use clear labels and validate duplicate codes in real time, the Academic Director will be able to create a program, define its study plan, and add courses without errors and in under 10 minutes.

**Pre-task questions:**
1. What information do you consider essential when registering a new academic program?
2. How do you currently organize the courses and semesters of a study plan?

**Task 1**

*Scenario:* You need to register a new academic program and set up its structure in Project Planner.

*Instruction:* Create an academic program named **"Systems Engineering"**, code **IS-001**, degree type **Professional**. Then define its study plan by adding at least 3 courses to the first semester, one of them marked as an English requirement. Finally, create the course **"Object-Oriented Programming"**, code **OOP-101**, 3 credits, in-person modality. Confirm everything appears correctly in the system.

**Post-task questions:**
1. Were all the required fields clear and understandable?
2. Was it intuitive to mark a course as an English requirement?
3. Did the system react as expected when you tried to save?

**Evaluation Criteria:**
- 4 out of 5 participants complete all three steps without assistance.
- Task completed in under 10 minutes.
- System correctly rejects duplicate program codes.
- Total credits are calculated and displayed correctly.

---

#### Hypothesis 2 · Teacher Management and Schedule Assignment (US 6, US 8, US 9, US 10)

If the teacher assignment module displays current workload clearly and the schedule configuration shows classroom availability in real time, the director will be able to assign a teacher and set a course schedule without generating conflicts.

**Pre-task questions:**
1. What information do you consult before assigning a teacher to a course?
2. How do you currently verify that a classroom is available for a given time slot?

**Task 2**

*Scenario:* You need to assign a teacher to a course, configure their contract, register an extra activity, and set the course schedule.

*Instruction:* Register teacher **María López's** contract as **Full-time**, minimum 16 and maximum 24 teaching hours per week. Add an extra activity: **"Curriculum Committee"**, administrative type, 4 hours per week, Fridays 2:00–4:00 p.m. Then assign teacher **Carlos Pérez** to the course **"Object-Oriented Programming"**, verify his workload, and assign the schedule: **Monday and Wednesday, 8:00–10:00 a.m., classroom Lab 201**. Verify availability before saving.

**Post-task questions:**
1. Was the workload information shown before the assignment clear?
2. After adding the extra activity to María López, was it obvious that her available hours decreased?
3. Was it intuitive to select days and times when setting the schedule?

**Evaluation Criteria:**
- 4 out of 5 participants complete all steps without assistance.
- Teacher's available hours correctly decrease after adding the extra activity.
- System warns about conflicts or overload before confirming assignment.
- Schedule correctly associated with the course.

---

#### Hypothesis 3 · Semester Configuration and Time Blocks (US 18, US 20)

If date fields are clearly labeled and the relationship between time blocks and course schedules is visible, the director will configure a full semester period and its time blocks in under 10 minutes without confusion between the semester start date and the enrollment opening date.

**Pre-task questions:**
1. What dates do you consider most important when opening a new academic semester?
2. Do you currently define standard time slots for class scheduling?

**Task 3**

*Scenario:* The new semester is about to start and you need to configure it in the system.

*Instruction:* Create semester period **2025-2**: start **July 28**, end **November 30**, enrollment opening **July 1**, enrollment deadline **July 25**. Then configure three standard time blocks: **Block 1: 7:00–9:00 a.m., Block 2: 9:00–11:00 a.m., Block 3: 2:00–4:00 p.m.** Verify the period is active and the blocks appear as options when assigning course schedules.

**Post-task questions:**
1. Was the difference between "semester start date" and "enrollment opening date" clear?
2. After creating the time blocks, was it obvious how they would be used in course scheduling?

**Evaluation Criteria:**
- 4 out of 5 participants complete both configurations without assistance.
- Task completed in under 10 minutes.
- System prevents enrollment outside the configured period.
- Time blocks appear as options when assigning course schedules.

---

#### Hypothesis 4 · Classroom Management and Data Import (US 17, US 16)

If the classroom registration form is clear and the Excel import module provides an understandable result summary, the director will be able to register a classroom and import academic data without errors and in under 10 minutes total.

**Pre-task questions:**
1. What information do you consider essential when registering a classroom?
2. Have you ever imported data from Excel into an academic system? What was that experience like?

**Task 4**

*Scenario:* You need to register a new classroom and load initial academic data into the system.

*Instruction:* Register classroom **"Lab 201"** in Building A, capacity **30 students**, equipment: computers and projector. Then edit the capacity to **35 students**. Finally, import the provided file **"academic_data.xlsx"** and verify that the system shows a summary of the imported records.

**Post-task questions:**
1. Was the classroom form clear? Was the equipment list adequate?
2. Was the import process straightforward? Did the result summary give you enough information?

**Evaluation Criteria:**
- Classroom created and edited correctly.
- System validates that course enrollment does not exceed classroom capacity.
- File imported without errors.
- Import summary is understandable to the participant.

---

#### Hypothesis 5 · Automatic Schedule Generation (HU-21)

If the automatic schedule generation module clearly explains the constraints applied (contract type, availability, extra activities), the director will be able to select and confirm a valid schedule option in under 6 minutes and will trust the system's output over manual assignment.

**Pre-task questions:**
1. How do you currently build teacher schedules — manually or with a tool?
2. What constraints do you normally consider when assigning a teacher's weekly schedule?

**Task 5**

*Scenario:* You want the system to automatically generate a schedule proposal for a teacher.

*Instruction:* Access the automatic schedule generation module. Select teacher **Carlos Pérez** (full-time contract, available Monday–Friday). Generate the schedule options and select the one that best fits the department's needs. Confirm the selection.

**Post-task questions:**
1. Did the system explain clearly why it generated those specific options?
2. Would you use this feature regularly instead of assigning schedules manually?
3. How confident did you feel about the generated results?

**Evaluation Criteria:**
- System generates at least one valid schedule option (target: 100%).
- 4 out of 5 participants select and confirm an option without assistance.
- Task completed in under 6 minutes.
- Average confidence rating ≥ 4/5 on post-task Likert scale.

---

### Role: Teacher

---

#### Hypothesis 6 · Weekly Schedule and Student Roster (US 11, US 19)

If the weekly calendar view is readable and student roster access is available directly from each course block, teachers will find their schedule and open the student list in under 2 minutes without assistance.

**Pre-task questions:**
1. How do you currently consult your class schedule each semester?
2. What student information do you need at the start of a semester?

**Task 6**

*Scenario:* It is the first week of the semester and you want to review your schedule and your students.

*Instruction:* Log in as a teacher and navigate to your schedule for the current week. Identify the course on **Monday morning** and access the list of enrolled students. Confirm you can see each student's **name, ID, email, and program**.

**Post-task questions:**
1. Was the weekly calendar easy to read and navigate?
2. Was the information shown for each course in the calendar sufficient?
3. Is the student information available enough to prepare your classes?

**Evaluation Criteria:**
- 4 out of 5 participants find the schedule and access the roster without assistance.
- Task completed in under 2 minutes.
- All 4 student fields (name, ID, email, program) are visible.
- Calendar readability rated ≥ 4/5 on post-task Likert scale.

---

### Role: Student

---

#### Hypothesis 7 · Course Browsing and Enrollment (US 13, US 14)

If the course catalog provides clear filters and the enrollment process communicates prerequisite warnings in plain language, students will complete their enrollment in under 4 minutes without abandoning the process due to confusion.

**Pre-task questions:**
1. How do you currently search for and enroll in courses each semester?
2. What information do you consider essential before enrolling in a course?

**Task 7**

*Scenario:* The enrollment period for semester 2025-2 is open and you want to register for a course.

*Instruction:* Search the catalog for semester **2025-2**. Filter by the code **OOP** and review the details of the course **"Object-Oriented Programming"**: schedule, teacher, and available spots. Then enroll in the course. If the system shows a prerequisite warning, read it and decide whether to continue.

**Post-task questions:**
1. Were the catalog filters sufficient to find what you were looking for?
2. When the prerequisite warning appeared, was it clear what it meant and what your options were?
3. Did the enrollment process feel simple and straightforward?

**Evaluation Criteria:**
- 4 out of 5 participants find the course and complete enrollment without assistance.
- Task completed in under 4 minutes.
- 4 out of 5 participants correctly interpret the prerequisite warning before deciding.

---

#### Hypothesis 8 · Study Plan Consultation (US 12)

If the study plan is organized by semester with clear visual differentiation between completed, in-progress, and pending courses, students will identify their pending credits and missing courses in under 2 minutes without assistance.

**Pre-task questions:**
1. Do you know exactly how many credits you still need to complete your degree?
2. How do you currently track your academic progress?

**Task 8**

*Scenario:* You want to review your academic progress and plan ahead.

*Instruction:* Log in as a student and find your study plan. Identify **how many credits you still need to complete** your degree, and which courses are pending in **semester 4**.

**Post-task questions:**
1. Was the semester-by-semester organization of the study plan clear?
2. Could you easily distinguish between completed, in-progress, and pending courses?

**Evaluation Criteria:**
- 4 out of 5 participants locate the study plan without assistance.
- Task completed in under 2 minutes.
- 4 out of 5 participants correctly identify pending credits and courses in semester 4.

---

### Role: Administrative Staff

---

#### Hypothesis 9 · Course Information Query (US 15)

If the course query module provides filters by semester, program, and teacher, administrative staff will obtain complete course information in a single search in under 2 minutes.

**Pre-task questions:**
1. What information about courses do students and teachers most frequently ask you for?
2. How do you currently look up that information?

**Task 9**

*Scenario:* A student calls asking for details about a specific course and you need to respond quickly.

*Instruction:* Search for the course **"Object-Oriented Programming"** for semester **2025-2**. Find the number of enrolled students, the assigned teacher, the classroom, and whether there are available spots.

**Post-task questions:**
1. Were the available filters sufficient to find the information quickly?
2. Was all the information you needed visible on a single screen?

**Evaluation Criteria:**
- 5 out of 5 participants obtain all required information.
- Task completed in under 2 minutes.
- No participant needs more than one search to find the course.

---

## 7. SUS Questionnaire (System Usability Scale)

Administered to all participants after completing all assigned tasks. Participants rate each statement on a scale from **1 (Strongly disagree)** to **5 (Strongly agree)**:

1. I would like to use this application frequently.
2. I found the application unnecessarily complex. *(Reverse)*
3. I thought the application was easy to use.
4. I needed help from someone to use the application. *(Reverse)*
5. The functions of the application were well integrated.
6. I thought there was too much inconsistency in this application. *(Reverse)*
7. I learned to use the application very quickly.
8. I found the application cumbersome to use. *(Reverse)*
9. I felt confident using the application.
10. I needed to learn many new things before I could use this application. *(Reverse)*


The complete set of planned tests, including all details for each User Story, is available in the following document: [Usability Testing Protocol](https://eafit-my.sharepoint.com/:x:/g/personal/daguisaoo_eafit_edu_co/IQAIjfECoBL8RoRFpVfe7UvfAcOUoD388W3JwjoD_rK8Zlg?e=G8aGUM)


# Automated Software Testing

## Summary

The project uses automated tests to validate the main functional flows of the platform.  
Each covered feature includes at least:

- one happy path test
- one alternative flow, validation, or controlled-error test

## Testing strategy

| Functionality | Test Type | Justification |
| --- | --- | --- |
| User registration | Integration | Verifies student account creation and institutional email validation. |
| User login | Integration | Confirms successful authentication and invalid credential handling. |
| Student profile setup | Integration | Validates profile creation, auto-generated student codes, and role restrictions. |
| Student import | Integration with mocks | Checks bulk student/profile creation without depending on a physical Excel file. |
| Course management | Integration | Validates course creation and duplicate code validation. |
| Study plan lookup | Scenario-based | Confirms filtering by program and empty-state behavior. |
| Teacher management | Integration | Verifies teacher creation and availability validation. |
| Classroom management | Integration | Confirms classroom creation and invalid form input handling. |
| Semester planning services | Service / Integration | Verifies semester plan generation, partial-plan handling, and assignment summaries. |
| Student enrollment | Integration | Confirms enrollment requests are created once and kept in waiting state until scheduling is processed. |
| Personal schedules | Integration | Verifies published student and teacher schedules, plus access restrictions when required profiles are missing. |

## Coverage

| Module | Tests |
| --- | --- |
| `access_support` | 8 |
| `academic_core` | 4 |
| `teaching` | 2 |
| `classrooms` | 2 |
| `scheduling_enrollment` | 11 |
| **Total** | **27** |

## Execution

```powershell
python manage.py test access_support.tests academic_core.tests teaching.tests classrooms.tests scheduling_enrollment.tests
Found 27 test(s).
OK
```

# Evidences

This section presents the evidence collected during the sprint to support the work completed by the team. The evidence includes screenshots, repository activity, test execution, project documentation, and any relevant artifacts related to the sprint deliverables.

## Evidence Repository

The evidence files are stored in the repository inside the `Evidences` folder.

**Evidence folder:**  
https://github.com/agarciac5/Project-Planner/tree/main/Evidences

## Visual Evidence
<img width="1918" height="1078" alt="evidence20-03" src="https://github.com/user-attachments/assets/aba62cce-daf6-42df-a1e3-caa9672918bc" />


## Summary

The evidence shown above supports the progress made during this sprint and helps demonstrate the implementation, validation, and documentation of the project work. These artifacts provide proof of the team's activities and serve as a reference for reviewing the sprint outcomes.