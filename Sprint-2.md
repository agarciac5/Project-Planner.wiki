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
| Generated schedule review | Integration | Confirms generated schedule detail pages render correctly and proposals can be approved by authorized roles. |

## Coverage

| Module | Tests |
| --- | --- |
| `access_support` | 8 |
| `academic_core` | 4 |
| `teaching` | 2 |
| `classrooms` | 2 |
| `scheduling_enrollment` | 13 |
| **Total** | **29** |

## Execution

```powershell
python manage.py test access_support.tests academic_core.tests teaching.tests classrooms.tests scheduling_enrollment.tests
```

## Result

```text
Found 29 test(s).
.............................
OK
```

## Current gaps

- Role-based dashboards (`home`) still do not have direct automated coverage.
- `profile`, `settings`, and `calendar` views are still uncovered.
- The semester planner lifecycle views (`save`, `select`, `apply`, `revert`, `publish`, `delete`) still need direct view-level tests.
- `access_support/urls.py` still contains duplicated route patterns for some academic management views, which is a code smell even though the current suite passes.

