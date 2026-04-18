# QA Testing (manual) Portfolio – Elvin Javier

This repository contains several Quality Assurance testing projects focused on functional testing, negative testing, and bug reporting.

The goal of this portfolio is to demonstrate my skills as a Junior QA Tester, including:

- Test case design
- Functional testing
- Negative testing
- Bug reporting
- Software testing documentation

---

## Portfolio Context

All projects included in this repository were created for **academic and practice purposes** as part of my Software Engineering studies.

Some projects analyze existing applications in order to practice software testing techniques, while others are based on **prototype or fictional systems** created for learning and testing exercises.

The objective of these projects is to demonstrate QA skills such as test case design, test execution, bug reporting, and documentation.

---

## Projects Included

- MFA Authentication Testing  
- Mercado Abierto RD – Login Testing  
- Temu Purchase Flow Testing  

---

## Project 1 – MFA Authentication Testing

### Description

This project focuses on testing a Multi-Factor Authentication (MFA) system similar to the functionality used in the Microsoft Authenticator application.

The objective was to validate the security of the authentication process and ensure the system correctly handles verification codes, login flows, and error messages.

### Testing Scope

The tests covered:

- Account registration
- Login validation
- Verification codes
- OTP authentication
- Error handling
- Security validation

### Test Environment

- Device: Redmi Note 14 Pro+ 5G  
- OS: Android 15  
- Network: Mobile data  
- Application analyzed: Microsoft Authenticator  

### Test Cases

| ID | Test Case | Result |
|----|-----------|--------|
| TC-001 | Login with Microsoft account | Pass |
| TC-002 | Enter expired verification code | Fail |
| TC-003 | Enter incorrect verification code | Pass |
| TC-004 | Leave verification code empty | Pass |
| TC-007 | Login using OTP code | Pass |

### Bug Found

**BG-001 – Expired code message not displayed correctly**

- Severity: Medium  
- Priority: Medium  

The system does not correctly show the message indicating that the verification code has expired.

---

## Project 2 – Mercado Abierto RD Login Testing

### Description

Mercado Abierto RD is a **fictional digital marketplace prototype** designed for academic purposes.  
The interface of the platform was created using Figma and used as a base to practice login functionality testing.

This project focuses on testing the login functionality to validate user authentication and error handling.

### Features Tested

- User login
- Credential validation
- Error messages
- Password recovery process

### Test Cases

| ID | Test Case | Result |
|----|-----------|--------|
| TC-001 | Login with correct credentials | Pass |
| TC-002 | Login with incorrect credentials | Pass |
| TC-003 | Login with correct email but wrong password | Pass |
| TC-004 | Login with empty fields | Pass |
| TC-005 | Password recovery | Fail |

### Bug Found

**BG-001 – Password recovery code not sent**

- Severity: High  
- Priority: High  

The system does not send the verification code required to reset the password.  
This prevents users from recovering their accounts.

---

## Project 3 – Temu Purchase Flow Testing

### Description

This project analyzes the purchase flow in the Temu mobile application **for learning and testing practice purposes**.

The objective was to validate the main steps of the purchasing process and identify possible usability or functional issues.

### Flow Tested

- User login
- Product search
- Add to cart
- Checkout process
- Order confirmation

### Testing Types

- Functional testing
- UI testing
- Negative testing

### Testing Methodology

The testing process followed these steps:

1. Requirement analysis  
2. Test case design  
3. Test execution  
4. Bug reporting  
5. Documentation of results  

---

## Tools Used

Tools used in this portfolio:

- GitHub
- Microsoft Word
- Azure DevOps
- Figma

---

## About the Author

**Name:** Elvin Javier  
**Role:** Junior QA Tester / Software Engineering Student  

### Skills Demonstrated

- Test Case Design
- Functional Testing
- Negative Testing
- Bug Reporting
- Software Testing Documentation
