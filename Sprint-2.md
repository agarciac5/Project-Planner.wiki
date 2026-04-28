## Section 5

# Automated Software Testing

## Summary

An automated testing strategy was implemented to validate the main system features.  
Each covered functionality includes at least:

- one happy path test
- one alternative flow or validation test

## Testing Strategy

| Functionality | Test Type | Justification |
| --- | --- | --- |
| User registration | Integration | Validates user creation and institutional email restriction. |
| User login | Integration | Verifies successful authentication and invalid credential handling. |
| Student import | Integration with mocks | Confirms user and profile creation without depending on a real file. |
| Course management | Integration | Validates course creation and unique code rules. |
| Study plan lookup | Scenario-based | Verifies filtering by program and no-results behavior. |
| Teacher management | Integration | Checks teacher creation and availability handling. |
| Classroom management | Integration | Validates classroom creation and form restrictions. |
| Genetic algorithm | Unit | Verifies execution with valid data and the no-groups case. |

## Coverage

| Module | Tests |
| --- | --- |
| `access_support` | 6 |
| `academic_core` | 4 |
| `teaching` | 2 |
| `classrooms` | 2 |
| `scheduling_enrollment` | 2 |
| **Total** | **16** |

## Execution

```powershell
python manage.py test access_support.tests academic_core.tests teaching.tests classrooms.tests scheduling_enrollment.tests
```

## Result

```text
Found 16 test(s).
................
OK
```

## Conclusion

The current suite covers authentication, import processes, academic management, teachers, classrooms, and the genetic scheduling algorithm, with **16 successful automated tests**.
