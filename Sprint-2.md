## Section 5

### Automatic software tests
## Automated Tests - Genetic Algorithm

| Functionality | Test Type | Justification |
|--------------|----------|--------------|
| Schedule generation using genetic algorithm | Unit Test | The main function `run_genetic_algorithm` is tested in isolation to verify that it produces valid results without relying on other system components. |
| Schedule generation with no groups (edge case) | Scenario Test | This test validates the system behavior when receiving empty input, ensuring it does not fail and correctly returns an empty list. |