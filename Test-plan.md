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
| No. | Objective | Description |
|-----|-----------|-------------|
| 1 | Functionality Testing | Ensure that all core functions (warehouse management, sales, dynamic pricing, authentication) work as required |
| 2 | Database Integrity | Verify that the database maintains data integrity and consistency across all operations |
| 3 | Security Testing | Verify that authentication, authorization, and organization isolation are working correctly |
| 4 | Performance Testing | Evaluate system performance under high load, especially with dynamic pricing and concurrent transactions |
| 5 | User Interface Usability | Ensure that the frontend is intuitive and responsive |
| 6 | Integration Testing | Verify that the frontend, backend, and database communicate correctly |
| 7 | Regression Prevention | Ensure that new changes do not break existing functionality |
---

## 2. Test Scope

The test scope clearly defines which parts and functionalities of the application are included in testing and which are excluded.

### 2.1 In Scope

- Mis on testimise sees.

### 2.2 Out of Scope

- Mis jääb teadlikult välja

---

## 3. Test Approach

### 3.1 Strategy

We use a combined approach that includes both manual and automated testing. According to testing principles, it is important to start testing as early as possible, since the cost of fixing defects increases exponentially in later phases
### 3.2 Test Design Techniques

### 3.3 Test Data

### 3.4 Defect Management

---

## 4. Testing Levels

### 4.1 Unit Testing

### 4.2 Integration Testing

### 4.3 System Testing

### 4.4 System Integration Testing

### 4.5 Acceptance Testing

---

## 5. Entry and Exit Criteria

### 5.1 Entry Criteria

### 5.2 Exit Criteria

---

## 6. Test Environment

### 6.1 Hardware/Software

### 6.2 Deployment Setup

### 6.3 Tools

---

## 7. Roles and Responsibilities

| Role | Person | Main Responsibilities |
|------|-----------|----------------------|
| **Developer** || Writing unit and integration tests, fixing defects, code reviews |
| **Tester** || Preparing test plan, conducting system testing, reporting defects |
| **Team Lead** || Coordinating testing, resource planning, reporting |


## 8. Risks and Assumptions

### 8.1 Risks

### 8.2 Assumptions

---

## 9. Test Deliverables

- Test plan (see dokument)
