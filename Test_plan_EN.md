# Test Plan: Sauce Demo (Swag Labs)

🇬🇧 English | [🇵🇱 Polski](Plan_testow_PL.md)

| | |
|---|---|
| **Project** | Sauce Demo: Manual Test Cases |
| **Document version** | 1.0 |
| **Author** | Adrian Kiliś |
| **Date** | December 2026 |

## 1. Purpose and context

This document describes what is tested, how, and under what conditions in a project whose subject is the demo web shop [Sauce Demo](https://www.saucedemo.com/). The plan complements the workbook with requirements and test cases (`Test Cases/Test_cases_EN.xlsx` and `Test Cases/Przypadki_testowe.xlsx`).

The requirements are the author's own assumptions and are not an official specification. The project is not affiliated with Sauce Labs.

## 2. Scope

### 2.1 In scope

| Module | Prefix | Requirements | Test cases |
|---|---|---|---|
| Login | LOG | 9 (LOG-01 to LOG-09) | 13 (TC-001 to TC-013) |
| Product list | INV | 4 (INV-01 to INV-04) | 8 (TC-014 to TC-021) |
| Cart | CRT | 5 (CRT-01 to CRT-05) | 7 (TC-022 to TC-025 and TC-034 to TC-036) |
| Placing an order (checkout) | CHK | 4 (CHK-01 to CHK-04) | 8 (TC-026 to TC-033) |
| **Total** | | **22** | **36** |

### 2.2 Out of scope

- performance and load testing,
- security testing,
- accessibility testing,
- compatibility testing across multiple browsers and mobile devices (testing is done on one configuration),
- API and database testing,
- the other demo accounts offered by the site (tests use the `standard_user` and `locked_out_user` accounts),
- payments and integrations with external systems (the site does not provide them).

## 3. Test item

The Sauce Demo web application, available at https://www.saucedemo.com/ (the version available on the day of test execution). The demo site may change over time, so the date of testing is stated in the execution report.

## 4. Test approach

### 4.1 Test level and type

- **Level:** system testing performed through the user interface (testing from the user's side). Integration with the back end and the database is not verified, because the site does not expose them.
- **Type:** functional testing (positive and negative paths), boundary value testing and experience-based testing.
- **Execution:** manual, following the test cases in the workbook.

### 4.2 Test design techniques

| Technique | Application |
|---|---|
| Equivalence partitioning | Empty and filled fields, valid and invalid values (login, checkout form) |
| Decision table (informal) | Login data combinations: valid and invalid user, valid and invalid password, locked-out user |
| Boundary value analysis | Number of products in the cart: from 1 to 0, the maximum of 6, just below the maximum |
| Error guessing | Letter case in credentials, direct URL access without logging in, checkout with an empty cart |
| State transition (simple) | Logging out, cart contents preserved between pages |
| Scenario-based testing | The checkout flow from the cart to the order confirmation |

### 4.3 Priorities

Test case priority scale: **1** = critical for core functions, **2** = important, **3** = low. Priority 1 test cases are executed first, then 2 and 3.

## 5. Environment and test data

| Item | Value |
|---|---|
| Application | https://www.saucedemo.com/ |
| Operating system and browser | a desktop browser in its current version; the name and version are recorded in the execution report |
| Tools | Excel workbook with test cases, GitHub repository |
| Test accounts | `standard_user` and `locked_out_user`, password `secret_sauce` (public data for this site) |
| Other data | fictional data (e.g. Jan Kowalski, postal code 00-001) |

No real personal data is used in the project.

## 6. Entry and exit criteria

**Entry criteria:**
- requirements and test cases are written and reviewed,
- the demo site is available and working,
- the environment (browser, operating system) is described in the execution report.

**Exit criteria:**
- all 36 test cases have been executed and have a status in the workbook,
- every test case that ended with FAIL has a defect report,
- the workbook contains no test cases with the status "Not executed", except justified ones (then the status is "Blocked" with the reason described).

## 7. Roles and schedule

| Role | Person | Responsibilities |
|---|---|---|
| Analyst and tester | Adrian Kiliś | requirements, test cases, test execution, defect reports, summary |

| Stage | State |
|---|---|
| Requirements and test cases | completed (December 2026) |
| Test execution | planned |
| Defect reports and execution summary | after test execution |

## 8. Deliverables

- workbook with requirements and test cases (Polish and English versions),
- this test plan,
- execution statuses in the workbook,
- reports of the defects found (if testing reveals deviations from the requirements),
- a short test execution summary (number of PASS, FAIL and blocked test cases, and a list of defects).

## 9. Defect management and reporting

- Every difference between the actual and the expected result is marked as FAIL in the workbook and described in a separate defect report.
- **Report content:** title, linked test case and requirement, environment, steps to reproduce, expected and actual result, severity, screenshot (if helpful).
- **Severity scale:** critical (prevents a core function), major (a function works incorrectly), minor (a small inconsistency), trivial (appearance, typos).
- When the result differs from the expected one because of an assumption in the requirement and not a defect in the application, correcting the requirement is considered and noted in the report.
- **Reporting:** after testing, a summary of the number of test cases by status (PASS, FAIL, Blocked, Not executed) and a list of open defects.

## 10. Risks and mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| The demo site changes or becomes unavailable | Test results may differ from the expected ones | Recording the test date and browser version, repeating tests after a change |
| Requirements are the author's own assumptions | Some deviations may result from the assumptions | Verifying behaviour on the site and correcting the requirement or describing the difference |
| Error messages in the expected results are examples | A false FAIL caused by different message wording | Checking the exact wording on the site before execution and correcting the expected result |
| One tester and one configuration | No verification on other browsers | Clearly stating the scope limitation (section 2.2) |

## 11. Assumptions and constraints

- The requirements are assumed and described in the workbook (the "Requirements" sheet).
- Tests are executed by one person on one configuration.
- The site has 6 products (an assumption used in requirement CRT-05).
- The test data and demo accounts are public and meant for practice.

## 12. Traceability

The link between requirements and test cases is in the workbook: the *Req ID* column in the test cases sheet and the *Number of test cases* and *Coverage* columns in the requirements sheet. Each of the 22 requirements is covered by at least one test case.
