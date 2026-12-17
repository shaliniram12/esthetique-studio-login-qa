# Login Module — Manual QA Test Case Project
### Esthetique Studio E-Commerce Website

## 📌 Overview
This repository contains a manual testing project for the **Login module** of the Esthetique Studio e-commerce website. The goal was to simulate a real-world QA workflow: designing test cases, executing them manually, documenting results, and flagging defects — covering UI, functional, and usability aspects of the login experience.

## 🎯 Objective
To build a strong manual testing foundation by:
- Writing clear, well-structured test cases from scratch
- Covering positive, negative, and edge-case scenarios
- Documenting actual results against expected results
- Identifying and reporting real defects found during execution

## 🗂️ What's Inside
| File | Description |
|---|---|
| `Esthetique_Studio_Login_Test_Cases.xlsx` | Full test case sheet (41 test cases) + a Summary tab with pass/fail stats |

## 🧪 Test Coverage
- **UI Testing** — login panel layout, field alignment, labels, button appearance, responsiveness across screen sizes, keyboard focus visibility
- **Functional Testing** — valid/invalid login, redirects, session behavior, Enter-key submission
- **Negative Testing** — blank fields, incorrect credentials, unregistered usernames
- **Usability** — password masking, show/hide password toggle, "Remember me" behavior
- **Session Handling** — login persistence across navigation, logout invalidating the session
- **Password Recovery Flow** — "Lost your password?" navigation and recovery submission (valid & invalid email)

## 📊 Results Summary
- **Total Test Cases:** 41
- **Passed:** 38
- **Failed:** 3

### Key Defects Found
| ID | Issue |
|---|---|
| TC_015 | Submitting the login form with both fields blank does not show the expected "Username and password required" validation message |
| TC_026 | The password visibility (eye) icon appears doubled/unclear instead of a single clear icon |
| TC_031 | Required-field validation does not appear when both fields are left blank on submit |

## 🛠️ Tools Used
- **Excel** — test case design and documentation
- **Manual execution** — real browser testing on the live site

## 🧠 Key Takeaway
Small UI details and missing validation messages can meaningfully affect the user experience. This project reinforced how important thorough manual testing is for catching issues that automation alone might miss — and how clear documentation (expected vs. actual results) makes defects easy for developers to act on.

## 📬 Feedback
Open to feedback, suggestions, and collaboration — feel free to open an issue or connect on LinkedIn.
