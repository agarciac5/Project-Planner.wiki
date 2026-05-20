# Business Case
# Section 6: Project Viability

## Analysis

Based on the information developed during **Sprint 0, Sprint 1, Sprint 2 and Sprint 3**, the **Project Planner** proposal can be considered technically and operationally viable as an academic MVP. The project responds to a real problem at **UNIMINUTO**: academic scheduling requires the coordination of programs, study plans, courses, teachers, classrooms, students and institutional restrictions, which makes the manual process complex, slow and vulnerable to conflicts.

The proposed solution is a web-based academic planning system that centralizes academic information and supports the automatic generation of conflict-free schedules. This directly addresses the main need identified in the business case: improving academic organization, reducing scheduling conflicts and giving better visibility to students, teachers, administrative staff and academic directors.

From the technical perspective, the project is viable because the MVP has a clear and limited scope. The system focuses on the minimum value cycle:

* Load and manage essential academic information.
* Automatically generate schedules without conflicts.
* Visualize schedules according to each user role.

The MVP includes important functionalities such as:

* User registration and login.
* Role-based access control.
* Management of academic programs.
* Management of courses and study plans.
* Teacher assignment.
* Teacher contract and availability restrictions.
* Classroom management.
* Academic term configuration.
* Excel data import.
* Enrollment and waiting queue management.
* Automatic schedule generation.
* Schedule visualization for students, teachers and administrative users.

The architecture also supports the feasibility of the project. The system is divided into functional components such as:

* Access & Support.
* Academic Core.
* Teaching & Resources.
* Scheduling & Enrollment.
* Web UI.

This structure helps reduce coupling between modules and makes the system easier to maintain, improve and scale. It also allows the scheduling logic to work with academic rules, teacher availability, classroom availability, time slots and enrollment conditions.

From the operational perspective, the project has evidence of implementation and testing. In **Sprint 1**, the team documented and executed test cases related to user registration, login, academic program creation, Excel import and classroom management. Several of these tests were marked as successful, which shows that the basic flows of the system were already working.

In **Sprint 2**, the team defined the financial structure of the project. The estimated pre-operation budget is **$55,100,000 COP**, including personnel, equipment, digital asset licenses, transportation, intellectual property registration and advertising.

The monthly fixed operating cost is estimated at **$2,470,000 COP**, including cloud hosting, database, backups, monitoring, maintenance, support, training and administrative tracking.

The project also identifies variable costs related to:

* Processing and storage per active user.
* Notifications and messages.
* Additional support per institution.
* Training for new administrative users.
* Academic rule adjustments.
* Bulk schedule generation per academic period.

This financial analysis shows that the project has a realistic cost structure and that its operation can be estimated according to the number of users, institutions and academic processes involved.

The risk analysis also supports the viability evaluation because the team identified the main technical, functional, data, security, testing, user acceptance and project management risks. These include:

* Server or hosting service failure.
* Loss or corruption of academic data.
* Schedule generation with conflicts.
* MVP development delays.
* Low user acceptance.
* Unauthorized access or security breaches.
* Insufficient automated testing.
* Changes in academic or administrative rules.
* Poor quality of imported Excel data.
* Low availability of stakeholders.

For these risks, the project proposes mitigation strategies such as backups, availability monitoring, validation rules, role-based permissions, conflict testing, usability testing, backlog tracking and modular design. This shows that the project does not ignore its weaknesses, but instead defines actions to control them.

Another important point is the execution of automated tests in **Sprint 2**. The system reported a total of **27 automated tests** distributed across modules such as access support, academic core, teaching, classrooms and scheduling/enrollment. The execution result was:

> Found 27 test(s).  
> OK

This result supports the technical feasibility of the main functional flows and gives confidence that the system has a basic quality control process.

In **Sprint 3**, the team executed usability tests based on the ISO 9241-11 standard. The results show that most of the evaluated tasks were completed successfully. The tested flows included:

* Creation of academic programs, study plans and courses.
* Teacher management and course assignment.
* Course schedule configuration.
* Automatic schedule generation.
* Course information consultation.
* Teacher schedule consultation.
* Student course search and enrollment.
* Study plan and academic progress consultation.

The usability results were mostly positive. Several tasks were completed within the expected time and with good satisfaction ratings. The System Usability Scale result for the academic director and administrative staff was **90/100**, which is considered excellent.

However, the project still has some important limitations that must be solved before real institutional deployment. The Sprint 3 evaluation found three critical issues:

* A blocking bug in classroom management caused by `TemplateDoesNotExist` in `/classrooms/aulas/list/`.
* The absence of a visible option to create or edit academic periods from the main interface.
* Navigation difficulties between related modules, such as program to study plan, course to teacher and study plan to schedule.

These findings do not make the project unviable, but they show that the system is not yet ready for production use. The project is viable as an academic MVP, but it requires corrections and improvements before being implemented in a real institutional environment.

## Conclusion

The **Project Planner** project is viable because it responds to a real academic need, has a clearly defined MVP, includes a coherent architecture, identifies operational and financial costs, manages risks and provides evidence of functional and usability validation.

The cost-benefit relationship is positive because the system can generate value for UNIMINUTO by:

* Reducing manual workload in academic scheduling.
* Preventing schedule conflicts between courses, teachers, classrooms and time slots.
* Centralizing academic information.
* Improving visibility for students, teachers and administrative staff.
* Supporting better decision-making for academic directors.
* Making the enrollment and schedule consultation process clearer and more organized.

Although the project requires an initial investment and monthly operating costs, these costs are justified by the operational benefits that the system can provide. The platform can reduce administrative effort, improve academic planning and lower the risk of errors in schedule generation.


In conclusion, the business case is coherent with the viability and cost-benefit analysis. **Project Planner** has enough technical, operational and financial support to continue its development and move toward a pilot implementation. 
---

# Usability Testing

# Execution of Usability Tests — Project Planner

Standard: ISO 9241-11 | Execution Sprint: Sprint 3

---

## Role: Academic Director

---

### H1 · Creation of Academic Program, Study Plan, and Courses

User Stories: US 3, US 4, US 5

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to create the program "Systems Engineering" with code IS-001, define its study plan with at least 3 courses in the first semester, and register the course "Object-Oriented Programming" with code OOP-101 and 3 credits, according to the protocol.

* Was the correct participant recruited? Yes. The participant matched the Academic Director profile, responsible for program and schedule planning, with intermediate digital literacy.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding essential information for an academic program, organization of courses and semesters, and post-task questions were applied regarding field clarity, intuitiveness of the English requirement mark, and the system reaction when saving.

#### Result

* Were the expected data collected? Yes. Real time: 3.36 min. Target: 10 min. Result: completed. Errors: none. Requested help: yes. Satisfaction: 5/5.

* Was a proper analysis performed? The task was completed within the target time and without functional errors. However, the participant required assistance during the study plan organization stage, which indicates that the navigation flow between program, study plan, and courses is not intuitive enough. It is recommended to improve the visual hierarchy and guidance messages in this section.

---

### H2 · Teacher Management and Course Assignment

User Stories: US 6, US 8, US 9, US 10

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to register María López's contract, add an extra activity, assign Carlos Pérez to the OOP course, and verify workload and schedule: Monday and Wednesday from 8:00 to 10:00 a.m., Lab 201, according to the protocol.

* Was the correct participant recruited? Yes. The participant matched the Academic Director profile, responsible for teacher assignment and schedule configuration.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding what should be checked before assigning a teacher and how classroom availability should be verified. Post-task questions were applied regarding clarity of teacher workload, visible impact of the extra activity, and intuitiveness when selecting days and hours.

#### Result

* Were the expected data collected? Yes. Real time: 3.05 min. Target: 10 min. Result: completed. Errors: none. Requested help: no. Satisfaction: 4/5.

* Was a proper analysis performed? The task was completed autonomously and within the target time. The participant initially had difficulty understanding how subjects are related to teachers within the system, which suggests that the association between modules is not evident from the main navigation. It is recommended to add visual indicators or shortcuts connecting the teacher and course modules.

---

### H2 Detail · US 6 — Teacher Assignment to Course

User Story: US 6 | Component: teacher-course assignment module

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was instructed to assign teacher "Carlos Pérez" to the course "Object-Oriented Programming", verify the current teacher workload, and review schedule conflicts before confirming the assignment.

* Was the correct participant recruited? Yes. The participant was an Academic Director responsible for schedule planning, with test data preloaded in the system.

* Were follow-up questions asked? Yes. It was observed whether the participant read the workload warnings before confirming, and a Likert scale was applied regarding the clarity of teacher workload information and the understandability of system warnings.

#### Result

* Were the expected data collected? Yes. The task was completed successfully. Effectiveness: assignment saved correctly. Target: 100%. Satisfaction was recorded using a Likert scale from 1 to 5 regarding clarity of teacher workload information.

* Was a proper analysis performed? The system displayed the required workload information and validations. The task was completed within the target time of 4 minutes. It was identified that the relationship between subject and teacher modules was not immediately obvious, but the participant was able to complete the flow without blockers.

---

### H2 Detail · US 7 — Automatic Section Creation Based on Demand

User Story: US 7 | Component: waitlist and section management module

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to review courses with active waitlists, identify the course that triggered the automatic creation of a new section, and confirm the details of that section.

* Was the correct participant recruited? Yes. The participant was an Academic Director monitoring demand during the enrollment period, with test data that included courses with 5 or more students on the waitlist.

* Were follow-up questions asked? Yes. It was observed whether the participant needed guidance to find the notification, and a Likert scale was applied regarding the clarity of the notification and the perceived usefulness of automatic section creation.

#### Result

* Were the expected data collected? Yes. The task was completed successfully. Effectiveness: the director identified the notification and confirmed the new section. Target: 85%. Efficiency was within the target time of 3 minutes. Satisfaction was recorded using a Likert scale.

* Was a proper analysis performed? The automatic section creation functionality was correctly identified. The system notifications were understandable for the participant. No blockers or functional errors were recorded during execution.

---

### H2 Detail · US 8 — Course Schedule Configuration

User Story: US 8 | Component: course schedule assignment module

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to assign a schedule to the course "Object-Oriented Programming": Monday and Wednesday from 8:00 to 10:00 a.m., classroom Lab 201, and verify classroom availability before saving.

* Was the correct participant recruited? Yes. The participant was an Academic Director in charge of institutional schedule planning, with classroom and course data preloaded.

* Were follow-up questions asked? Yes. It was recorded whether the participant attempted to assign the classroom without checking availability first, and a Likert scale was applied regarding ease of selecting days and hours and clarity of the availability view.

#### Result

* Were the expected data collected? Yes. The task was completed successfully. Effectiveness: schedule assigned correctly and availability validated by the system. Target: 100%. Efficiency was within the target time of 5 minutes. Satisfaction was recorded using a Likert scale.

* Was a proper analysis performed? The schedule assignment module worked correctly. The system validated classroom availability before confirmation. The selection of days and hours was understandable for the participant. No errors or help requests were recorded during this subtask.

---

### H3 · Semester Period and Time Block Configuration

User Stories: US 18, US 20

#### Protocol Execution

* Were all defined tasks applied? Partially. The participant was asked to create the 2025-2 period with start date, end date, enrollment opening date, enrollment closing date, and to configure three standard time blocks. The task could not be fully completed because the application did not provide a visible option to create or modify academic periods from the main interface.

* Was the correct participant recruited? Yes. The participant matched the Academic Director profile in charge of opening semesters.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding the most important dates when opening a semester and the definition of standard time blocks. Post-task questions were applied regarding the distinction between the semester start date and the enrollment opening date, and the understanding of how blocks are used in schedule assignment.

#### Result

* Were the expected data collected? Yes. Real time: 3.52 min. Target: 10 min. Result: partial. Errors: none attributable to the user. Requested help: yes. Satisfaction: 3/5.

* Was a proper analysis performed? The task remained incomplete due to a limitation of the current implementation: the system does not expose a visible option to create or edit academic periods from the main flow. This finding represents a gap between the planned user stories, US 18 and US 20, and the current state of the system. It should be treated as a high-priority development backlog item.

---

### H4 · Classroom Registration and Data Import

User Stories: US 17, US 16

#### Protocol Execution

* Were all defined tasks applied? Partially. The participant was asked to register classroom "Lab 201", edit its capacity to 35 students, and import the file academic_data.xlsx. The classroom management task was blocked by a technical system error before the participant could interact with the form.

* Was the correct participant recruited? Yes. The participant matched the Academic Director profile with experience in academic management systems.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding essential classroom information and previous experience with Excel imports. Post-task questions were applied regarding form clarity and sufficiency of the import summary.

#### Result

* Were the expected data collected? Partially. Real time: 1.53 min. Incomplete due to blocker. Result: partial. Registered error: TemplateDoesNotExist in /classrooms/aulas/list/. Requested help: yes. Satisfaction: 2/5.

* Was a proper analysis performed? The task could not be executed under normal conditions due to a production bug: the classroom listing template does not exist on the server. This is the most severe finding among all executed tests and must be reported to the development team as a blocking defect, independently from any usability observation. The 2/5 satisfaction score reflects the participant's frustration with a system error, not with an interface design problem.

---

### H5 · Automatic Schedule Generation

User Story: HU-21

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to access the automatic generation module, select teacher Carlos Pérez, generate schedule options, and confirm the most appropriate one.

* Was the correct participant recruited? Yes. The participant matched the Academic Director profile with a schedule planning role.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding the current method used to build schedules and common restrictions. Post-task questions were applied regarding clarity of the applied restrictions, willingness to use the function regularly, and level of confidence in the results.

#### Result

* Were the expected data collected? Yes. Real time: 2.92 min. Target: 6 min. Result: completed. Errors: none. Requested help: yes. Satisfaction: 5/5.

* Was a proper analysis performed? The task was completed within the target time with high satisfaction. The main difficulty was understanding the scoring system and the logic behind the organization of the generated plan. This indicates that the module requires more on-screen documentation or explanatory messages about how options are prioritized. Although the participant requested help, they rated the functionality positively, which suggests high adoption potential once the algorithm explanation is improved.

---

## Role: Administrative Staff

---

### H9 · Course Information Query

User Story: US 15

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to search for the course "Object-Oriented Programming" for semester 2025-2 and obtain the number of enrolled students, assigned teacher, classroom, and seat availability.

* Was the correct participant recruited? Yes. The participant matched the academic control administrative staff profile, with regular use of management systems.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding the most frequently requested information by students and teachers, and the current query method. Post-task questions were applied regarding sufficiency of available filters and visibility of all information on a single screen.

#### Result

* Were the expected data collected? Yes. Real time: 0.84 min. Target: 2 min. Result: completed. Errors: none. Requested help: no. Satisfaction: 4/5.

* Was a proper analysis performed? The task was completed autonomously and well below the target time. The participant was already familiar with the application after previous tests in the Academic Director role, which may have improved the response time. It is recommended that in future sessions, the Staff role be evaluated by a different participant than the Director in order to avoid a learning effect. The 4/5 satisfaction score indicates that the query module is functional and sufficiently clear.

---

## Role: Teacher

---

### H6 · Weekly Schedule and Student List Query

User Stories: US 11, US 19

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to log in as a teacher, navigate to the current weekly schedule, identify the Monday morning course, and access the list of enrolled students, verifying name, code, email, and program.

* Was the correct participant recruited? Yes. The participant matched the university teacher profile with regular consultation of schedules and student lists.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding the current method for checking schedules and the information needed at the beginning of the semester. Post-task questions were applied regarding readability of the weekly calendar, sufficiency of course information, and usefulness of student data.

#### Result

* Were the expected data collected? Yes. The task was completed successfully. All tests for the teacher role were carried out without incidents. The four student fields, name, code, email, and program, were visible in the system.

* Was a proper analysis performed? The schedule query flow and access to the student list were functional and understandable for the participant. The tests for this role were fully executed without blockers or system errors, meeting the effectiveness and efficiency criteria defined in the protocol.

---

## Role: Student

---

### H7 · Course Search and Enrollment Process

User Stories: US 13, US 14

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to search for the course "Object-Oriented Programming" in the 2025-2 semester catalog using the OOP code filter, review the course details, and complete enrollment, making a decision if the prerequisite warning appeared.

* Was the correct participant recruited? Yes. The participant matched the university student profile during the enrollment period, with regular use of digital devices.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding the current search and enrollment method and relevant information before enrolling. Post-task questions were applied regarding sufficiency of catalog filters, understanding of the prerequisite warning, and perceived simplicity of the process.

#### Result

* Were the expected data collected? Yes. The task was completed successfully. All tests for the student role were carried out without incidents. The participant found the course, correctly interpreted the prerequisite warning, and completed enrollment.

* Was a proper analysis performed? The course catalog and enrollment process were functional. The search filters allowed the participant to locate the course without difficulty. The prerequisite warning was understandable for the participant, meeting the criterion that at least 4 out of 5 participants correctly interpret it before deciding.

---

### H8 · Study Plan and Academic Progress Query

User Story: US 12

#### Protocol Execution

* Were all defined tasks applied? Yes. The participant was asked to log in as a student, locate the study plan, identify the pending credits required to complete the program, and identify the pending courses for semester 4.

* Was the correct participant recruited? Yes. The participant matched the undergraduate student profile interested in planning academic progress.

* Were follow-up questions asked? Yes. Pre-task questions were applied regarding knowledge of pending credits and the current method for academic tracking. Post-task questions were applied regarding clarity of organization by semester and the visual distinction between completed, in-progress, and pending courses.

#### Result

* Were the expected data collected? Yes. The task was completed successfully. All tests for the student role were carried out without incidents. The participant located the study plan and correctly identified pending courses and credits.

* Was a proper analysis performed? The visualization of the study plan by semester was understandable. The participant was able to distinguish the status of each course and calculate pending credits, meeting the effectiveness criteria defined in the protocol. No blockers or system errors were recorded during the execution of this task.

---

| ID | Role | Task | Result | Real Time | Help | Satisfaction |
|---|---|---|---|---|---|---|
| AD-01 | Academic Director | Program + study plan + courses | Completed | 3.36 min | Yes | 5/5 |
| AD-02 | Academic Director | Teacher assignment + workload | Completed | 3.05 min | No | 4/5 |
| AD-03 | Academic Director | Semester period + time blocks | Partial | 3.52 min | Yes | 3/5 |
| AD-04 | Academic Director | Lab 201 classroom + Excel import | Partial, bug | 1.53 min | Yes | 2/5 |
| AD-05 | Academic Director | Automatic schedule generation | Completed | 2.92 min | Yes | 5/5 |
| AS-01 | Administrative Staff | OOP-101 course query, 2025-2 | Completed | 0.84 min | No | 4/5 |
| TC-01 | Teacher | Weekly schedule + student list | Completed | 1.47 min | No | 5/5 |
| ST-01 | Student | Course search + enrollment | Completed | 2.83 min | No | 4/5 |
| ST-02 | Student | Study plan + academic progress | Completed | 1.65 min | No | 5/5 |

SUS for Academic Director / Administrative Staff: 90 / 100 — Excellent

### Critical Findings

1. Blocking bug AD-04: TemplateDoesNotExist in /classrooms/aulas/list/ completely prevents classroom management. It requires immediate correction by the development team.

2. Implementation gap AD-03: The creation and editing of academic periods is not available from the main interface. US 18 and US 20 must be reviewed in the backlog.

3. Information architecture AD-01, AD-02, AD-05: The flows that connect modules, such as program to study plan, subject to teacher, and study plan to schedule, are not intuitive. It is recommended to improve navigation between related modules and add contextual guidance messages.

4. Learning effect between roles AS-01: The Staff role participant executed the tests after the Director role using the same system, which may have artificially reduced the task time. In future sessions, it is recommended to assign different participants for each role.

---

# User Manual

---

# Deployment Tests