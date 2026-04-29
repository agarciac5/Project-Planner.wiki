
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

The usability testing protocol was planned following the ISO 9241-11 standard, which defines usability as the degree to which a system can be used by specific users to achieve specific goals with effectiveness, efficiency, and satisfaction in a specific context of use. The execution of all planned tests will take place during Sprint 3.


A total of 21 tests were planned, one for each User Story developed in the project. Each test was designed to evaluate a specific system component from the perspective of the user who will interact with it, ensuring that the protocol covers all four user roles defined in the system: Academic Director, Teacher, Student, and Administrative Staff.

For each test, the following elements were defined. First, the component to test and the test objective, which establishes what the test aims to validate in concrete terms. Second, the user task, written as a realistic, goal-oriented action that the participant must complete without prior guidance, reflecting a real-world usage scenario. Third, the participant profile, which describes the type of user expected to perform the test, including their role and relevant technical background. Fourth, the test environment, specifying the hardware (desktop or laptop computer), software (Windows 10/11, Chrome or Edge), and session setup conditions. Finally, the usability metrics, organized into three categories: effectiveness (whether the user completes the task correctly), efficiency (how long it takes and how many errors or steps are involved), and satisfaction (measured through a post-task Likert scale 1–5 and open-ended questions).

The tasks were written to be comprehensible and free of technical jargon, so that participants can focus on interacting with the system naturally rather than interpreting instructions. Each task is aligned with a specific hypothesis about the system's behavior, derived from design decisions made during the sprint. The measurable criteria — such as success rates, time targets, and satisfaction thresholds — were defined before execution to allow objective comparison of results once the tests are run in Sprint 3.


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