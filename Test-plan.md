# Test Plan

## Table of Contents

1. [Introduction and Testing Objectives](#1-introduction-and-testing-objectives)
2. [Test Scope](#2-test-scope)
3. [Test Approach](#3-test-approach)
4. [Testing Levels](#4-testing-levels)
5. [Entry and Exit Criteria](#5-entry-and-exit-criteria)
6. [Test Environment](#6-test-environment)
7. [Roles and Responsibilities](#7-roles-and-responsibilities)
8. [Risks and Assumptions](#8-risks-and-assumptions)
9. [Test Deliverables](#9-test-deliverables)

---

## 1. Introduction and Testing Objectives

### 1.1 Background

Börsibaar is a full-stack web application. The Application enables inventory management, transaction tracking and dynamic prices.  Drink prices change in real-time - based on demand, just like in stock market. The system consists of a Spring Boot backend (Java 21), a Next.js frontend (TypeScript), and a PostgreSQL database

### 1.2 Testing Objectives

The purpose of this test plan is to ensure the quality of the Börsibaar application and its compliance with requirements. Testing is a way to assess software quality and reduce the risk of software failures. 

Specific testing objectives are as follows:
| No. | Objective | Description | Functional / Business Context | 
|-----|-----------|-------------|-------------------------------|
| 1 | Functionality Testing | Ensure that all core functions (warehouse management, sales, dynamic pricing, authentication) work as required | | Core business logic depends on correct dynamic pricing and order processing; functional errors directly affect revenue and customer trust |
| 2 | Database Integrity | Verify that the database maintains data integrity and consistency across all operations | Sales history and pricing calculations rely on accurate and consistent data; data corruption can lead to incorrect prices and reporting |
| 3 | Security Testing | Verify that authentication, authorization, and organization isolation are working correctly | Unauthorized access could allow price manipulation or access to sensitive sales data, causing financial and reputational damage | 
| 4 | Performance Testing | Evaluate system performance under high load, especially with dynamic pricing and concurrent transactions | The application must support real-time price updates during peak bar hours to preserve the stock-market–style experience |
| 5 | User Interface Usability | Ensure that the frontend is intuitive and responsive | Customers and staff must clearly understand current prices and changes to avoid confusion and ordering errors | 
| 6 | Integration Testing | Verify that the frontend, backend, and database communicate correctly | Price calculations and updates must remain consistent across all stations (bar terminals, customer screens, mobile devices) |
| 7 | Regression Prevention | Ensure that new changes do not break existing functionality | Frequent adjustments to pricing logic or UI can unintentionally affect core functionality, making regression testing critical |
---

## 2. Test Scope

The test scope clearly defines which parts and functionalities of the application are included in testing and which are excluded.

### 2.1 In Scope
| Module | Functionality | 
|--------|---------------|
| **Authentication** | Google OAuth2 login, JWT token management, session handling |  
| **User Management** | User onboarding, profile management | 
| **Organizations** | CRUD operations for organizations, organization selection | 
| **Product Management** | Creating, modifying, and deleting products and categories | 
| **Inventory Management** | Stock level tracking, adding/removing products, transaction history | 
| **Point of Sale (POS)** | Creating sales transactions, shopping cart management, transaction history | 
| **Dynamic Pricing** | Automatic price adjustment based on demand (PriceCorrectionJob) | 
| **Public View** | Real-time display of drink prices in stock market style | 
| **API Endpoints** | All REST API endpoints (positive and negative scenarios) |

### 2.2 Out of Scope
|Field|Description|
|--------|---------------|
| **Google OAuth2 service internal logic** | Third-party service whose testing is outside our control. |
| **Stress Testing** | Extreme load testing requires specialized tools and resources not included in this project scope. |
| **Infrastructure Testing** | Testing of servers, network connections, and operating systems is outside the application testing scope. |
| **Mobile Application Testing** | The project does not include a separate mobile application. |

---

## 3. Test Approach

### 3.1 Strategy

We use a combined approach that includes both manual and automated testing. According to testing principles, it is important to start testing as early as possible, since the cost of fixing defects increases exponentially in later phases

**Testing principles:**
1. **Early testing** - testing starts during code writing (unit tests)
2. **Bug clustering** - we focus on the most critical components (sales, prices, warehouse)
3. **Pesticide control paradox** - we update tests regularly to find new bugs
4. **Context-sensitive testing** - we adapt the testing approach to the component
5. **Absence of bugs does not mean quality** - we also check non-functional requirements
6. **Impossibility of complete testing** - we focus on risk-based testing
7. **Bugs found in the early phase are cheaper** - CI/CD pipeline with automated tests

**Types of tests:**
- **Automated tests**: Unit tests, integration tests (JUnit, Mockito)
- **Manual tests**: UI testing, usability testing
- **UI tests**: Load performance, responsive design, browser compatibility.  E2E

### 3.2 Test Design Techniques

#### 3.2.1 Black-box techniques

**Equivalence class distribution**
- Price inputs: negative, zero, positive, very large
- Quantities: negative, zero, positive, more than stock
- String lengths: empty, normal, max length, too long

**Boundary Value Analysis**
- Price boundaries: minPrice, minPrice-0.01, maxPrice, maxPrice+0.01
- Quantity boundaries: 0, 1, stock, stock+1
- String lengths: 0, 1, 120 (max), 121

**Decision tables**
- User roles and allowed operations
- Price correction under different conditions

#### 3.2.2 White-box techniques

- **Code coverage** (goal: >80% actual coverage)

- **Path coverage** for critical functions (sales, price changes)

### 3.3 Test Data

The purpose of test data management is to ensure that testing is performed using realistic, controlled, and repeatable data that reflects real-world usage of the stock-market–style bar application.
Test data supports validation of dynamic pricing logic, order processing, concurrent transactions, and reporting accuracy.

The following types of test data are used during testing:
- Product Data: Drink definitions, base prices, minimum and maximum price limits, and stock levels.
- Pricing Data: Historical sales data used to influence dynamic pricing calculations.
- Order and Transaction Data: Single and concurrent orders with varying quantities and timing.
- User and Role Data: Test users representing different roles (e.g. bartender, administrator, customer).
- Configuration Data: Pricing rules, thresholds, and system configuration parameters.

### 3.4 Defect Management

Defects are identified during all testing activities, including unit testing, integration testing, end-to-end testing, performance testing, and exploratory testing.
When a defect is detected, it is reported in the backlog and during sprint meetings with sufficient detail to allow reproduction and analysis.

Each defect report includes:
- A clear and descriptive title
- Steps to reproduce the defect
- Expected result and actual result
- Affected system component (e.g. pricing logic, order processing, UI)
- Environment information (test environment, browser/device if applicable)
- Severity and priority classification

---

## 4. Testing Levels

### 4.1 Unit Testing
Test individual components (methods, classes) in isolation to find defects as early as possible in the development phase.
### 4.2 Integration Testing
Test the interaction between components and modules, focusing on interfaces and data exchange.
### 4.3 System Testing
Test the entire integrated system for compliance with functional and non-functional requirements.
### 4.4 System Integration Testing
Testing focuses on testing the interfaces of the system under test and other systems and external services
### 4.5 Acceptance Testing
Ensure system compliance with business requirements and readiness for deployment. 
---

## 5. Entry and Exit Criteria

### 5.1 Entry Criteria
Testing begins when the following conditions are met:

| No. | Criterion | Responsible |
|-----|-----------|-------------|
| 1 | Test plan is prepared and approved | Tester |
| 2 | Feature to be tested is developed and has passed code review | Developer |
| 3 | Code is deployed to test environment | Developer |
| 4 | All unit tests have passed successfully | Developer |
| 5 | Test environment is stable and configured | Developer |
| 6 | Test data is prepared | Tester |

### 5.2 Exit Criteria

Testing is considered complete when the following conditions are met:

| No. | Criterion | Metric |
|-----|-----------|--------|
| 1 | All planned test cases have been executed | 100% test case execution |
| 2 | Test case pass rate | ≥95% of test cases passed successfully |
| 3 | Critical defects | 0 open Blocker/Critical priority defects |
| 4 | High priority defects | All High priority defects fixed and verified |
| 5 | Testing documentation | Test summary report prepared |

## 6. Test Environment

Testing focuses on testing the interfaces of the system under test and other systems and external services

| Component | Specification |
|-----------|---------------|
| **Operating System** | Linux (Ubuntu 24.04.1 LTS |
| **Database** | PostgreSQL 15+ |
| **Web Server** | Nginx (reverse proxy) |
| **Backend** | Java 21, Spring Boot 3.5.5 |
| **Frontend** | Node.js 22+, Next.js 15 |
| **Containerization** | Docker, Docker Compose |
---

## 7. Roles and Responsibilities

| Role | Person | Main Responsibilities |
|------|-----------|----------------------|
| **Developer** || Writing unit and integration tests, fixing defects, code reviews |
| **Tester** || Preparing test plan, conducting system testing, reporting defects |
| **Team Lead** || Coordinating testing, resource planning, reporting |


## 8. Risks and Assumptions

### 8.1 Risks
| Risk | Probability (1 - low, 5 - high) | Impact (1 - low, 5 - high) | Risk score | Mitigation Measure |
|------|-------------|---------|--------|-------------------|
| **Time Constraints** | 3 | 5 | 15 | Risk-based test prioritization, testing critical features first |
| **Changing Requirements** | 3 | 3 | 9 | Sprint reviews with team, pair testing, regular updates to test plan and cases |
| **Test Environment Instability** | 2 | 5 | 10 | Early environment setup and validation, use of Docker containers |
| **Insufficient Test Data Coverage** | 3 | 4 | 12 | Development of test data strategy, early data generation |
| **Team Member Absence** | 2 | 3 | 6 | Knowledge sharing within team, up-to-date documentation |
| **Third-Party Service Unavailability** | 2 | 5 | 10 | Use of mock objects in testing (e.g., Google OAuth2) |
| **Drink prices are calculated incorrectly when demand changes** | 2 | 5 | 10 | Unit tests for pricing algorithm, boundary value testing, simulation of high/low demand scenarios |
| **Different stations (bar terminal, customer screens, mobile app) show different prices** | 3 | 5 | 15 | Integration tests, real-time synchronization checks, API contract testing |
| **Multiple orders placed at the same time cause incorrect price updates** | 3 | 5 | 15 | Load testing, race-condition testing, database transaction validation |
| **Delayed Price Updates** | 3 | 4 | 12 | Performance testing, latency monitoring, event-driven update tests |
| **Drink price at payment is different from price at order** | 3 | 5 | 15 | End-to-end testing, audit logging of prices |




### 8.2 Assumptions

The test plan is based on the following assumptions:

1. **Resources:** Sufficient time and team members are available for testing.
2. **Availability:** Developers are available for fixing defects during the testing period.
3. **Environment:** Test environment is stable and meets technical requirements.
4. **Documentation:** Requirements and specifications are available and up-to-date.
5. **Tools:** All necessary testing tools are available and licensed.

### 8.3 Testing focus

Based on the identified risks and their risk scores, the following system components are considered **higher risk** and therefore receive **increased testing attention**:

1. Time Constraints:
Limited testing time increases the risk that critical defects remain undetected, making it necessary to prioritize testing of the most business-critical and high-risk functionalities.

2. Different stations (bar terminal, customer screens, mobile app) show different prices:
Price inconsistencies across systems can lead to customer confusion, billing disputes, and loss of trust, requiring thorough integration and synchronization testing.

3. Multiple orders placed at the same time cause incorrect price updates:
Concurrent order processing introduces a high risk of race conditions and data inconsistencies, which can directly affect price accuracy and system reliability.

4. Drink price at payment is different from price at order:
Mismatches between displayed and charged prices have a direct financial and customer satisfaction impact, making end-to-end testing of the order and payment flow critical.


## 9. Test Deliverables

| Deliverable | Description | Responsible | Deadline |
|-------------|-------------|-------------|----------|
| **Test Plan** | This document describing testing strategy and processes | Tester | Before testing begins |
| **Test Cases** | Detailed test cases with steps, expected results, and criteria | Tester | Before testing begins |
| **Automated Tests** | Unit, integration, and E2E tests in codebase | Developer | Continuous |
| **Defect Reports** | Descriptions of found defects in GitHub Issues system | Tester | During testing |
| **Test Summary Report** | Summary of testing results and quality assessment | Tester | End of testing |
