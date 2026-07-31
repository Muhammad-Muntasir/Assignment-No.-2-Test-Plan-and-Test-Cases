Test Plan and Test Cases — Online Book Store (Assignment 2)
Project Overview

This repository contains my submission for the QA Internship Test Plan and Test Cases assignment. It covers test planning, test case design, execution tracking in TestWorthy, and reporting for the Online Book Store system.

Repository Contents
.
├── README.md
├── Test_Plan_Online_Book_Store.docx
├── Test_Cases_Export_CSV.csv
└── Test_Execution_Report.pdf
File	Description
Test_Plan_Online_Book_Store.docx	High-level test plan: introduction, scope, objectives, test environment, testing types, entry/exit criteria, risks & assumptions, and deliverables.
Test_Cases_Export_CSV.csv	21 test cases exported from TestWorthy, covering functional and non-functional scenarios, each with ID, title, suite, test type, priority, steps, expected result, and execution status.
Test_Execution_Report.pdf	Test run summary generated from TestWorthy showing final Pass/Fail/Blocked results.
1. Test Plan Summary

The test plan defines how testing was organized for the Online Book Store web application — an e-commerce platform for registering, browsing/searching a book catalog, managing a cart, completing checkout/payment, and viewing order history.

In Scope: User Authentication, Book Catalog, Shopping Cart, Checkout & Payment, Order Management, and Non-Functional Testing (security, performance, usability, scalability, availability).
Out of Scope: Third-party payment gateway internals, native mobile apps, and backend/admin content management.
Test Environment: Staging build of the Online Book Store, tested on latest Chrome/Firefox/Edge, with TestWorthy used for test management and execution tracking.
Exit Criteria: All 21 test cases executed at least once, ≥95% pass rate target, no unresolved blocker-severity defects.

Full details are in Test_Plan_Online_Book_Store.docx.

2. Test Cases (21 total)

Test cases are organized into 5 suites:

Suite	Test Cases
Authentication	TC-1 Verify User Registration, TC-2 Verify User Login, TC-3 Verify Invalid Login, TC-16 Verify Invalid Login (Negative)
Book Catalog	TC-4 Browse Book Catalog, TC-5 Search Book by Title, TC-6 Search Book by Author, TC-7 View Book Details
Shopping Cart	TC-8 Add Book to Cart, TC-9 Remove Book from Cart, TC-10 Update Book Quantity
Checkout & Payment	TC-11 Checkout with Valid Payment, TC-12 Checkout with Empty Cart, TC-13 Payment Failure
Order Management	TC-14 Verify Order Confirmation, TC-15 View Order History
Non-Functional Testing	TC-17 Security, TC-18 Performance, TC-19 Usability, TC-20 Scalability, TC-21 Availability

Test types used: Smoke, Regression, Negative, Automation Candidate, and (for non-functional cases) Security / Performance / Usability.

Full step-by-step details are in Test_Cases_Export_CSV.csv.

3. Test Execution Results

Generated from TestWorthy on 31 July 2026 (Test Run: Assignment 2):

Metric	Count
Total Test Cases	21
Passed	19
Failed	1
Blocked	1
Pass Rate	~90%

Defects identified:

TC-13 — Payment Failure: entering invalid payment details fails as expected, but the application displays an incorrect/unclear error message instead of a proper decline notice.
TC-15 — View Order History: blocked — the Order History service was temporarily unavailable during test execution and needs to be re-run once the service is restored.

Full report: Test_Execution_Report.pdf.

Tools & Technologies
TestWorthy — test case management and execution tracking
Microsoft Word — test plan documentation
CSV export — test case and results submission
GitHub — assignment submission
Author

Muhammad Muntasir — QA Internship Candidate