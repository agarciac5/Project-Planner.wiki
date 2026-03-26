# Business Case

### Business Description

Our project was created based on a need we identified at Uniminuto when organizing and planning academic schedules. Although it may seem simple at first, it is actually a complex process because many factors must be considered at the same time, such as academic programs, courses, study plans, teachers, groups, and different conditions that can affect how a schedule is built. Because of this, the planning process often becomes slow, confusing, and prone to conflicts or poor distribution of classes.

From this situation, the idea emerged to develop a web application that helps improve this process within the university. Our goal is not only to have a system that shows schedules, but also a tool that helps organize all the information and, based on it, generate clearer, more organized, and more useful schedules for everyone involved.

The main value of our proposal is that it does not focus only on displaying a finished schedule, but also on supporting its creation in a more efficient way. It considers real constraints of the academic environment and improves the visualization of information for students, teachers, and administrative staff. With this, we aim to improve organization, reduce conflicts, and make the entire process more practical, understandable, and comfortable for everyone.

### Mission

Develop a web application that optimizes academic planning through the centralized management of programs, courses, teachers, and institutional constraints, allowing the automatic generation of conflict-free schedules. The system aims to support administrative staff and improve the experience of students and teachers by providing clear, organized, and accessible information.

### Vision

To become an adaptable and efficient academic solution for schedule generation in higher education institutions, standing out for its automation capabilities, conflict reduction, and ease of use, with the goal of being implemented in different universities beyond Uniminuto.

### Market Research

Higher education institutions manage a large amount of academic information, including programs, courses, teachers, groups, classrooms, and schedules. This makes academic planning a complex process that requires strong organization. If not managed properly, it can lead to schedule conflicts, poor time distribution, and difficulties for both students and teachers.

At Uniminuto, this need is even more important, as it is necessary to ensure clear and efficient scheduling for the academic community. This creates an opportunity for a technological solution that centralizes information and helps generate more organized and functional schedules.

Although there are existing academic platforms that allow users to view information and schedules, they do not always address the specific needs of schedule planning and optimization. For this reason, our project focuses on developing a web application that improves this process by generating more efficient schedules while considering different academic constraints.

Our target market is the education sector, especially universities that need to improve their academic planning processes. Our application aims to add value by simplifying schedule management and improving the experience for students, teachers, and administrative staff.

### Market Segmentation

Our application is mainly designed for the education sector, specifically for universities that need to improve how they manage their academic planning processes. In our case, the main focus is on Uniminuto, where we identified the need for a tool that helps plan and generate schedules in a more organized and efficient way.

Within this market, there are several key user groups. Students need clear and well-structured schedules to better manage their academic routines. Teachers require balanced schedules that avoid conflicts and poor workload distribution. Additionally, administrative and academic staff are responsible for organizing courses, groups, classrooms, and other important information, so a tool like this can simplify their work and make the process more efficient.

In general, our market includes the entire academic community, especially students, teachers, and administrative staff, who all share the need for clearer, more organized, and more useful schedules within the institution.

### Target Customers

Our target customers are mainly students, teachers, and administrative staff at Uniminuto, as they are the most affected by academic planning and schedule organization. Since Sprint 0, the system was designed to support different roles, each with a specific way of interacting with the platform.

Students need clear and well-organized schedules to manage their academic routines, as well as better visibility of courses, groups, and restrictions to make informed decisions. Teachers require balanced schedules without conflicts, adapted to their availability and contract conditions. The system also considers workload limits and additional activities to avoid assignment issues.

Administrative staff and academic directors are key users, as they are responsible for managing programs, courses, groups, and teacher assignments. For them, the application simplifies the process by centralizing information and reducing manual work.

Overall, our target users are people who need a clear, useful, and easy-to-use tool to improve academic organization. The system aims to provide better-planned, conflict-free, and easy-to-access schedules for all user types.

### Product or Service Description

Our project consists of developing a web application designed to support academic planning at Uniminuto, especially in the organization and generation of schedules for students and teachers. The main goal is to centralize important information such as programs, courses, teachers, groups, and constraints, allowing schedules to be created in a more organized and efficient way.

The application is not only focused on displaying schedules, but also on supporting their creation by considering key factors involved in academic planning. It aims to reduce schedule conflicts, improve time distribution, and provide clearer and more convenient schedules for both students and teachers.

Additionally, the system is designed for different types of users, including students, teachers, and administrative staff, allowing each one to view or manage information according to their needs. In this way, the application serves as a useful tool to improve academic organization and simplify the planning process.

Overall, the product provides a technological solution to a real institutional need, helping optimize schedule planning and improve the experience of all users involved.

### Value Proposition

Our value proposition is that the application not only displays schedules, but also helps create them in a more organized and useful way for the academic community at Uniminuto. The goal is to go beyond simply showing information and instead make the entire planning process easier and less complex.

The system offers a tool that centralizes important information such as courses, groups, teachers, and other key data, allowing the creation of more convenient and well-structured schedules. This helps prevent common problems such as class conflicts, long idle times, and poor time distribution for both students and teachers.

Additionally, the application provides value to different users within the university. It is not only designed for students, but also supports teachers and administrative staff, as all of them are involved in academic organization and need a clearer and more efficient process.

In short, our proposal aims to solve a real need at Uniminuto by offering a practical, clear, and easy-to-use tool that improves schedule organization and enhances the academic experience for everyone.

***
# Test Cases

***


##  HU 1: User Registration

### TC-1: Valid registration

Given that the user is on the registration form,
when they enter a valid institutional email (@uniminuto.edu.co) and complete all required fields,
then the system should successfully register the user.

### TC-2: Invalid email

Given that the user is on the registration form,
when they attempt to register with a non-institutional email,
then the system should display an error and prevent the registration.

### TC-3: Role assignment

Given that the user completes the registration process,
when they select a role (student, teacher, or staff),
then the system should assign the corresponding permissions based on the selected role.

##  HU 2: User Login

### TC-4: Successful login

Given that the user is already registered,
when they enter valid credentials,
then the system should grant access and redirect them to their corresponding dashboard.

### TC-5: Incorrect password

Given that the user attempts to log in,
when they enter an incorrect password,
then the system should display an error message.

##  HU 3: Create Academic Program

### TC-6: Successful program creation

Given that the academic director accesses the program module,
when they create a program with all required fields,
then the system should save the program successfully.

### TC-7: Duplicate program code

Given that a program with a specific code already exists,
when the user attempts to create another program with the same code,
then the system should reject the operation.

### TC-8: Missing required fields

Given that the user attempts to create a program,
when required fields are left empty,
then the system should display a validation error and not save the program.

##  HU 4: Define Study Plan

### TC-9: Course assignment

Given that the academic director selects an existing program,
when they assign courses to specific semesters,
then the system should save the study plan correctly.

### TC-10: Credits visualization

Given that a study plan has been configured,
when the user views the plan,
then the system should display credits per semester and the total credits.

##  HU 5: Create Course

### TC-11: Successful course creation

Given that the academic director accesses the course module,
when they create a course with all required data,
then the system should save it in the database.

### TC-12: Missing course fields

Given that the user attempts to create a course,
when required fields are missing,
then the system should display a validation error and not save the course.

##  HU 16: Import Data from Excel

### TC-13: Successful import

Given that the user uploads a valid Excel file,
when the system processes the file,
then it should correctly import the data.

### TC-14: Invalid file

Given that the user uploads an invalid or corrupted file,
when the system attempts to process it,
then it should display an error message.

##  HU 17: Manage Classrooms

### TC-15: Create classroom

Given that the academic director accesses the classroom module,
when they register a new classroom with all required data,
then the system should save it successfully.

### TC-16: Capacity validation

Given that a course is assigned to a classroom,
when the number of students exceeds the classroom capacity,
then the system should prevent the assignment.

##  HU 18: Configure Semester Periods

### TC-17: Create semester period

Given that the academic director configures a semester period,
when they enter valid dates,
then the system should save the period correctly.

### TC-18: Date validation

Given that registration dates are defined in the system,
when a student attempts to register outside the allowed period,
then the system should block the action.
***
# Test Case Execution
***
## Test Case TC-US1-01 – Register with non-institutional email

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US1-01                              |
| User Story       | US 1 – User Registration               |
| Description      | Attempt to register with invalid email |
| Preconditions    | User is not registered                 |
| Steps            | 1. Go to register page <br> 2. Enter Gmail <br> 3. Submit |
| Expected Result  | Error message is shown                 |
| Actual Result    | Wrong "@" message appeared                 |
| Status           | Pass                  |
<img width="1902" height="908" alt="image" src="https://github.com/user-attachments/assets/325989ac-a3e2-4674-8123-5ab32fa99150" />

## Test Case TC-US1-02 – Register with valid UNIMINUTO email

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US1-02                                  |
| User Story       | US 1 – User Registration                   |
| Description      | Register using valid institutional email   |
| Preconditions    | User is not registered                     |
| Steps            | 1. Go to register <br> 2. Enter valid email <br> 3. Submit |
| Expected Result  | User is successfully registered            |
| Actual Result    | Account created succesfully                     |
| Status           | Pass                    |
<img width="1917" height="908" alt="image" src="https://github.com/user-attachments/assets/9a3a7868-ebfb-4d9b-95bf-da97166915d2" />

## Test Case TC-US1-03 – Register with correct assigned role

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US1-03                              |
| User Story       | US 1 – User Registration               |
| Description      | register with correct role |
| Preconditions    | User is not registered                 |
| Steps            | 1. Go to register page <br> 2. Create Account <br> 3. Submit |
| Expected Result  | Role assigned succesfully                 |
| Actual Result    | User was registered as student                 |
| Status           | Pass               |
<img width="1611" height="20" alt="image" src="https://github.com/user-attachments/assets/46f8b3a7-60b1-4a13-8a61-ebb11fca23c3" />

## Test Case TC-US2-01 – Login with valid credentials

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US2-01                              |
| User Story       | US 2 – User Login                      |
| Description      | Login with valid email and password    |
| Preconditions    | User is registered                     |
| Steps            | 1. Go to login <br> 2. Enter credentials <br> 3. Submit |
| Expected Result  | Redirect to dashboard                  |
| Actual Result    | The user war redirected to the dashboard succesfully                 |
| Status           | Pass              |
<img width="1898" height="912" alt="image" src="https://github.com/user-attachments/assets/0834ccf7-aa0c-4345-a717-066a0661d9f4" />

## Test Case TC-US2-02 – Login with invalid password

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US2-02                              |
| User Story       | US 2 – User Login                      |
| Description      | Attempt login with wrong password      |
| Preconditions    | User exists                            |
| Steps            | 1. Enter wrong password <br> 2. Submit |
| Expected Result  | Error message is shown                 |
| Actual Result    | Invalid credentials message appeared                 |
| Status           | Pass                  |
<img width="1919" height="911" alt="image" src="https://github.com/user-attachments/assets/c9f90216-a961-461f-a247-2457918e9194" />

## Test Case TC-US3-01 – Create An Academic Program

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US3-01                              |
| User Story       | US 3 – Create Academic Program                     |
| Description      | Create program with valid data     |
| Preconditions    | User is Academic Director                             |
| Steps            | 1. Fill form <br> 2. Submit |
| Expected Result  | Program is created succesfully                |
| Actual Result    | (Fill after execution)                 |
| Status           | Pending / Pass / Fail                  |
## Test Case TC-US3-02 – Duplicate program code

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US3-02                              |
| User Story       | US 3 – Create Academic Program                     |
| Description      | Create program with duplicate code     |
| Preconditions    | Program exists                            |
| Steps            | 1. Enter duplicate code <br> 2. Submit |
| Expected Result  | Error message               |
| Actual Result    | (Fill after execution)                 |
| Status           | Pending / Pass / Fail                  |
## Test Case TC-US3-03 – Duplicate program code

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US3-03                              |
| User Story       | US 3 – Create Academic Program                     |
| Description      | Create program with missing required fields     |
| Preconditions    | User is Academic Director                            |
| Steps            | 1. Don't fill form <br> 2. Submit |
| Expected Result  | Error message               |
| Actual Result    | (Fill after execution)                 |
| Status           | Pending / Pass / Fail                  |
## Test Case TC-US4-01 – Assign courses to study plan

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US4-01                              |
| User Story       | US 4 – Define Study Plan                   |
| Description      | Assign courses to semesters     |
| Preconditions    | Program exists                            |
| Steps            | 1. Select program <br> 2. Add courses |
| Expected Result  | Study plan saved               |
| Actual Result    | (Fill after execution)                 |
| Status           | Pending / Pass / Fail                  |
## Test Case TC-US4-02 – Assign courses to study plan

| Field            | Value                                  |
|------------------|----------------------------------------|
| ID               | TC-US4-02                              |
| User Story       | US 4 – Define Study Plan                   |
| Description      | Save study plan without courses     |
| Preconditions    | Program exists                            |
| Steps            | 1. Do not add courses <br> 2. Save |
| Expected Result  | Error message               |
| Actual Result    | (Fill after execution)                 |
| Status           | Pending / Pass / Fail                  |
## Test Case TC-US5-01 – Create course successfully

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US5-01                                  |
| User Story       | US 5 – Create Course                       |
| Description      | Create a course with valid data            |
| Preconditions    | User is Academic Director                  |
| Steps            | 1. Fill course form <br> 2. Submit         |
| Expected Result  | Course is saved successfully               |
| Actual Result    | Down from the chart                     |
| Status           | Pending / Pass / Fail                      |
<img width="1919" height="913" alt="test1" src="https://github.com/user-attachments/assets/022c21d6-83d5-41f8-a2dd-bcb074b97a91" />

<img width="1248" height="140" alt="image" src="https://github.com/user-attachments/assets/7d5b6f3a-b84e-4299-916e-beeb31208dfb" />

## Test Case TC-US5-02 – Missing course fields

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US5-02                                  |
| User Story       | US 5 – Create Course                       |
| Description      | Create a course with invalid data            |
| Preconditions    | User is Academic Director                  |
| Steps            | 1. Fail to fill fields <br> 2. Submit         |
| Expected Result  | Error message               |
| Actual Result    |  Down from the chart                       |
| Status           |  Pending / Pass / Fail                               |
<img width="1115" height="834" alt="image" src="https://github.com/user-attachments/assets/6e4260d4-683a-41e9-b8f0-c16b4dec6097" />

## Test Case TC-US16-01 – Import Excel file

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US16-01                                 |
| User Story       | US 16 – Import Data                        |
| Description      | Upload valid Excel file                    |
| Preconditions    | File exists                                |
| Steps            | 1. Upload file <br> 2. Submit              |
| Expected Result  | Data is imported correctly                 |
| Actual Result    | Down from the chart                        |
| Status           | Pass                                       |
<img width="1338" height="545" alt="image" src="https://github.com/user-attachments/assets/6d1a8435-90d5-47d6-82d1-d7ce7a5c4a07" />


## Test Case TC-US16-02 – Import invalid Excel file

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US16-02                                 |
| User Story       | US 16 – Import Data                        |
| Description      | Upload invalid Excel file                    |
| Preconditions    | File exists                                |
| Steps            | 1. Upload file <br> 2. Submit              |
| Expected Result  | Error message                 |
| Actual Result    | Down from the chart                     |
| Status           |  Pass                                   |
<img width="1573" height="727" alt="image" src="https://github.com/user-attachments/assets/9cc12a11-5bf1-405f-99b3-075e47faee53" />

## Test Case TC-US17-01 – Create classrooms

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US17-01                                 |
| User Story       | US 17 – Manage classrooms                        |
| Description      | Create classroom                    |
| Preconditions    | User is Academic Director                                |
| Steps            | 1. Fill form <br> 2. Submit              |
| Expected Result  | Classroom registred                |
| Actual Result    | Down from the chart                     |
| Status           | Pending / Pass / Fail                      |
<img width="1193" height="624" alt="image" src="https://github.com/user-attachments/assets/b4cab0ba-19b2-4941-bf1d-abadc16f07fd" />
<img width="1270" height="107" alt="image" src="https://github.com/user-attachments/assets/4d4f5cc2-5370-43c9-87f2-b312e186edb9" />

## Test Case TC-US17-02 – Duplicate classroom code validation

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US17-02                                 |
| User Story       | US 17 – Manage classrooms                        |
| Description      | Validate whether a classroom can be successfully created with a duplicate classroom code.                   |
| Preconditions    | User is Academic Director                                |
| Steps            | 1. Enter duplicate code <br> 2. Submit              |
| Expected Result  | Error message               |
| Actual Result    | Down from the chart                     |
| Status           | Pending / Pass / Fail                      |
<img width="1247" height="691" alt="image" src="https://github.com/user-attachments/assets/dbf82173-ad3d-42ac-b9bf-6c4f41f5207d" />

## Test Case TC-US18-01 – Create semester periods

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US18-01                                 |
| User Story       | US 18 – Configure Semester Periods         |
| Description      | Director configures a semester period      |
| Preconditions    | User is Academic Director             |
| Steps            | 1. Enter valid dates <br> 2. Save             |
| Expected Result  | Semester configured succesfully                |
| Actual Result    | (Fill after execution)                     |
| Status           | Pending / Pass / Fail                      |
## Test Case TC-US18-02 – Date Validation

| Field            | Value                                      |
|------------------|--------------------------------------------|
| ID               | TC-US18-02                                 |
| User Story       | US 18 – Configure Semester Periods         |
| Description      | Student attempts to register outside the allowed period      |
| Preconditions    | User is Student             |
| Steps            | 1. Registers outside allowed date <br> 2. Submit             |
| Expected Result  | Error message                |
| Actual Result    | (Fill after execution)                     |
| Status           | Pending / Pass / Fail                      |

# Software Quality
## Naming Conventions Compliance

The project follows the **PEP 8** standard as a guideline for writing clean and consistent Python code.

Most parts of the codebase comply with PEP 8, including:

- Use of `snake_case` for variables and functions
- Use of `PascalCase` for classes
- Consistent file naming conventions
- Structured Django application layout

However, during static analysis with Flake8, some minor issues were identified:

- Unused imports (F401)
- Unused variables (F841)
- Import position issues (E402)
- Redefinitions (F811)

These issues do not affect functionality but are being progressively corrected to improve code quality.

---

## Conclusion

Although the project does not fully comply with PEP 8 in all cases, it follows the standard in most aspects, supported by tools such as Black and Flake8.

This approach ensures a balance between development speed and code quality.
***

# Static Code Analysis

## Tools Used

- **Flake8**
- **Black**

---

## Flake8

Flake8 is used to detect:

- Syntax errors
- Unused imports
- Style violations (PEP 8)
- Complexity issues

### Configuration

We follow a semi-strict configuration:

- Max line length: 88 characters
- Ignore some warnings in migrations (auto-generated files)

---

## Black

Black is used as a code formatter.

### Features

- Automatically formats code
- Enforces consistent style
- Reduces manual formatting effort

### Configuration

- Line length: 88 characters (default)
- Applied to the entire project

---

## Justification

We selected these tools because:

- **Flake8** enforces coding standards and detects errors
- **Black** automatically fixes formatting issues
- Both are widely used in Python and Django projects
- They improve code quality and team collaboration

---

## Benefits

- Consistent code style across the team
- Early detection of bugs
- Cleaner and more readable code
- Faster development process

---
# Git Branching Strategy

## Strategy Used: Simplified Two-Branch Model

The project uses a simplified branching strategy based on two main branches:

- `main` → Stable and production-ready code
- `development` → Integration and active development

---

## Workflow

1. Developers make changes locally
2. Changes are pushed to the `development` branch
3. Pull Requests (PR) are created for review
4. Changes are validated and merged into `development`
5. Once stable, `development` is merged into `main`

---

## Pull Requests

Pull Requests are used to:

- Review code before merging
- Ensure code quality
- Maintain team collaboration

---

## Justification

We selected this simplified strategy because:

- The team is small
- The project scope is manageable
- It reduces complexity compared to full GitFlow
- It allows faster development and integration

---