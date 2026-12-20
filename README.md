# Sauce Demo: Manual Test Cases

🇬🇧 English | [🇵🇱 Polski](README.pl.md)

Requirements, test cases and a test plan for the demo web shop [Sauce Demo (Swag Labs)](https://www.saucedemo.com/), prepared as a manual testing portfolio project.

## About the project

The project covers the path from requirements to test cases:

1. analysis of the application and writing of assumed requirements,
2. designing test cases with test design techniques,
3. linking every test case to a requirement (traceability),
4. a test plan describing scope, approach, environment and criteria.

The requirements are the author's own assumptions, based on how an online shop typically works. They are not an official specification, and the project is not affiliated with Sauce Labs.

## Application under test

- **Site:** https://www.saucedemo.com/ (a demo shop created for testing practice)
- **Demo accounts:** `standard_user` and `locked_out_user`, password `secret_sauce` (public data for this site)
- No real personal data is used. All other test data is fictional.

## Scope

| Module | Prefix | Requirements | Test cases |
|---|---|---|---|
| Login | LOG | 9 (LOG-01 to LOG-09) | 13 (TC-001 to TC-013) |
| Product list | INV | 4 (INV-01 to INV-04) | 8 (TC-014 to TC-021) |
| Cart | CRT | 5 (CRT-01 to CRT-05) | 7 (TC-022 to TC-025 and TC-034 to TC-036) |
| Placing an order (checkout) | CHK | 4 (CHK-01 to CHK-04) | 8 (TC-026 to TC-033) |
| **Total** | | **22** | **36** |

Every requirement is covered by at least one test case.

## Repository contents

```
.
├── README.md
├── README.pl.md
├── Test_plan_EN.md
├── Plan_testow_PL.md
└── Test Cases/
    ├── Test_cases_EN.xlsx
    ├── Przypadki_testowe.xlsx
    ├── Test_Cases_CSV/
    │   ├── Requirements.csv
    │   ├── Test_cases.csv
    │   └── Legend.csv
    └── Przypadki_testowe_CSV/
        ├── Wymagania.csv
        ├── Przypadki_testowe.csv
        └── Legenda.csv
```

Each workbook contains three sheets: the requirements, the test cases and a legend (priority scale, status values, test data and scope). The CSV files are exports of these sheets and can be previewed directly on GitHub. The Polish and English versions contain the same test cases.

## Test case structure

| Column | Description |
|---|---|
| Test ID | Unique test case identifier (TC-001, TC-002, ...) |
| Req ID | The requirement(s) the test case verifies |
| Title | What the test case checks |
| Priority | 1 = critical for core functions, 2 = important, 3 = low |
| Preconditions | The state the user and the system must be in before the steps |
| Test data | The values entered or selected during the test |
| Steps | Numbered steps that anyone can repeat |
| Expected result | What should be observed, according to the requirement |
| Status | Not executed, PASS, FAIL or Blocked |

## Test design techniques

| Technique | Where it is used |
|---|---|
| Equivalence partitioning | Empty and filled fields, valid and invalid values (TC-003 to TC-007, TC-013, TC-026 to TC-029) |
| Decision table (informal) | Login: combinations of valid and invalid username, valid and invalid password, locked-out user (TC-002, TC-006, TC-007, TC-008, TC-013) |
| Boundary value analysis | Number of products in the cart: from 1 to 0 (TC-034), the maximum of 6 (TC-035), just below the maximum (TC-036) |
| Error guessing | Letter case in credentials (TC-009, TC-010), direct URL access without logging in (TC-011), checkout with an empty cart (TC-025) |
| State transition (simple) | Logging out (TC-012), cart contents preserved between pages (TC-024) |
| Scenario-based testing | The checkout flow from the cart to the order confirmation (TC-030 to TC-033) |

## Test plan

The test plan describes the scope, approach, environment, entry and exit criteria, defect management and risks: [Test_plan_EN.md](Test_plan_EN.md) (Polish version: [Plan_testow_PL.md](Plan_testow_PL.md)).

## Status

The project covers analysis and test design. All 36 test cases currently have the status *Not executed*; the *Status* column is prepared for recording execution results.

## Notes

- Expected results that contain an example message (marked "e.g.") give the expected kind of message. The exact wording on the live site may differ.
- The demo site may change over time, so the actual behaviour may differ from the expected results at the moment of execution.
- The number of products in the shop (6) is an assumption used in requirement CRT-05.

## Author

Adrian Kiliś | QA Tester | [LinkedIn](https://www.linkedin.com/in/adrian-kili%C5%9B-251284341)
