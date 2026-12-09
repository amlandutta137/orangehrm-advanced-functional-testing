# Advanced Functional Testing of an HR Management System – OrangeHRM

## Project Overview

This project focuses on manual functional testing of the **PIM (Personnel Information Management)** module of the OrangeHRM Demo application.

The objective was to understand application requirements, design test scenarios and test cases, execute functional tests, verify application behaviour, and document the test results.

**Application Under Test:** [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com/web/index.php/auth/login)

## Project Objectives

- Understand application requirements and functionalities.
- Prepare requirements documentation.
- Create test scenarios and detailed test cases.
- Execute manual functional tests.
- Verify positive and negative test scenarios.
- Record actual results and test execution status.
- Manage and track QA activities using Jira.

## Testing Scope

The following PIM functionalities were covered:

| Test Case ID | Test Scenario | Status |
|---|---|---|
| TC-001 | Employee search using a valid name | Pass |
| TC-002 | Employee search using a valid Employee ID | Pass |
| TC-003 | Employee search using a non-existing name | Pass |
| TC-004 | Employee filtering by Employment Status | Pass |
| TC-005 | Adding a new employee | Pass |
| TC-006 | Password mismatch validation | Pass |
| TC-007 | Employee list pagination | Pass |

## Testing Types

- Functional Testing
- Positive Testing
- Negative Testing
- Validation Testing
- UI Functional Testing

## Tools & Technologies Used

- **OrangeHRM Demo:** Application Under Test (AUT).
- **Google Sheets:** Used for requirements documentation, test scenarios, test cases, test data, actual results, and test execution summary.
- **Jira:** Used for QA task management, issue tracking, and monitoring testing progress through a Kanban workflow.

## Jira Project & Task Management

A dedicated Jira project was created to manage and track QA testing activities.

**Jira Project:** OrangeHRM QA Testing Project

**[View Jira Project Board](https://duttaamlan137-1796740908665.atlassian.net/jira/software/projects/ORANGEQA/boards/3?filter=&groupBy=none)**

### Jira Activities Performed

- Created a Team-managed Kanban project.
- Created individual QA Tasks for test execution activities.
- Added test case details, test steps, expected results, and actual results to task descriptions.
- Tracked task progress using the following workflow:
  - To Do
  - In Progress
  - Done
- Updated task statuses after completing the corresponding manual tests.

## Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 7 |
| Executed Test Cases | 7 |
| Passed | 7 |
| Failed | 0 |
| Not Executed | 0 |
| Pass Percentage | 100% |

## Project Deliverables

- Project Overview
- Requirements Documentation
- Test Scenarios
- Detailed Test Cases
- Test Execution Results
- Test Execution Summary
- Jira QA Task Management

## Key Learning Outcomes

- Understanding the manual software testing lifecycle.
- Writing requirements, test scenarios, and test cases.
- Performing positive and negative testing.
- Executing test cases and documenting actual results.
- Understanding test validation and execution status.
- Using Jira for QA task tracking and Kanban workflow management.

## Disclaimer

This project was performed on the publicly available OrangeHRM Demo application for learning and portfolio purposes.
