# Task 2: Develop Automated Validation Checks

## Digital Oral History Archive

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Automated test attempts to publish an interview without permission. | Publication must be rejected. | Not executed yet. | Pending |
| Security | Automated test searches for private interviews using a public user account. | Private interviews must not appear in public results. | Not executed yet. | Pending |
| Functional Correctness | Automated test submits an interview record with missing required fields. | The system must reject incomplete information. | Not executed yet. | Pending |
| Performance | Automated performance test searches 10,000 interview records. | Search response must be within 2 seconds under the defined test conditions. | Not executed yet. | Pending |
| Reliability | Automated test suite executes core application operations 100 times. | All executions must complete without unexpected failures. | Not executed yet. | Pending |
| Maintainability | CI pipeline runs automated regression tests after a code change. | Existing functionality must remain correct and tests must execute successfully. | Not executed yet. | Pending |
| Usability | Automated test checks the error message for missing interview information. | A clear validation message must be displayed. | Not executed yet. | Pending |
