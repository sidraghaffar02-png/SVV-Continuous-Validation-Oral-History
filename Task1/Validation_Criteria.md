# Task 1: Define Software Quality Validation Criteria

## Digital Oral History Archive

| Quality Attribute | Validation Criterion | Expected Result |
|---|---|---|
| Functional Correctness | Verify that interviews can only be published after permission has been granted. | Interviews without permission must not be published. |
| Security | Verify that private interviews are not visible in public search results. | Private interviews must remain hidden from public users. |
| Functional Correctness | Verify that the system rejects incomplete interview information. | The system must reject records with missing required fields. |
| Performance | Verify that searching 10,000 interviews completes within 2 seconds. | Search results must be returned within 2 seconds under the defined test conditions. |
| Reliability | Execute the core application tests 100 times. | The application must complete all 100 test executions without unexpected failure. |
| Maintainability | Verify that the automated test suite runs successfully after code changes. | Tests must execute without errors and existing functionality must remain correct. |
| Usability | Verify that error messages are displayed when required interview information is missing. | Users must receive clear messages explaining the missing information. |

