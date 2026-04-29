## Section 5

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

# Section 6: Evidences

This section presents the evidence collected during the sprint to support the work completed by the team. The evidence includes screenshots, repository activity, test execution, project documentation, and any relevant artifacts related to the sprint deliverables.

## Evidence Repository

The evidence files are stored in the repository inside the `Evidences` folder.

**Evidence folder:**  
https://github.com/agarciac5/Project-Planner/tree/main/Evidences

## Visual Evidence
<img width="1918" height="1078" alt="evidence20-03" src="https://github.com/user-attachments/assets/aba62cce-daf6-42df-a1e3-caa9672918bc" />


## Summary

The evidence shown above supports the progress made during this sprint and helps demonstrate the implementation, validation, and documentation of the project work. These artifacts provide proof of the team's activities and serve as a reference for reviewing the sprint outcomes.