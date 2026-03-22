**Group #5 Project Title:** SafeMed ADR Reporting System  
**Team Members:** Imadeddin Ouahidi, Anji Reddy Modugula, Lohitha Vodnala  
**Date:** March 2026  

---

## Introduction

### Purpose of the Document
This document defines the testing strategy for SafeMed, a cross-platform adverse drug reaction (ADR) reporting system that supports patients and healthcare staff across web and mobile clients. The plan validates patient reporting, doctor review, access control, secure uploads, export flows, notifications, and AI-supported analysis in the implementation.

### Summary of the Goals of the Test Plan
- Validate end-to-end ADR workflows from patient submission to doctor review and export.  
- Verify required-field validation, meaningful error handling, and role-based access control.  
- Confirm that reports, medications, notifications, and user data are stored and retrieved correctly.  
- Validate the implemented AI-assisted flows, including severity metadata and duplicate scoring/flagging.  
- Confirm the demo supports both web and mobile access for the primary user journeys.  

### Constraints
- Testing is centered on the current demo implementation rather than every aspirational wiki requirement.  
- Some requirements remain partial or in progress, including duplicate merging, full multilingual coverage, urgent staff notification, graph/statistics UI, and custom print layout.  
- AI analysis depends on external services and asynchronous processing, so some scenarios require seeded/demo data or a configured worker stack.  
- Performance, high availability, disaster recovery, and formal security validation require separate infrastructure-oriented testing.  

### References
- The project functional requirement GitHub link:  
  https://github.com/ImadeddinOuahidi/GDP-Group5/wiki/Functional-Requirements-List---Final---Group-5  

---

## Features to Be Tested

### Functional Features

| Feature | Requirements |
|--------|-------------|
| Authentication and account lifecycle | FR4, FR8, FR10, FR11, FR12 |
| Medication discovery and management | FR1, FR2, FR11, FR12 |
| Patient ADR report submission | FR1, FR2, FR3, FR9, FR14 |
| Voice-to-text capture, media attachment upload, upload validation, and secure file handling | FR1, FR6, FR7, FR12, FR14 |
| Doctor review and report status workflow | FR4, FR8, FR11, SHOULD4 |
| AI analysis and prioritization | FR5, FR6 |
| Duplicate detection | FR5 |
| Notifications | SHOULD3 |
| Export and printable summaries | SHOULD5, MAY1 |

---

## Features Not to Be Tested

| Feature | Rationale |
|--------|----------|
| Full duplicate report merging | Not fully complete |
| Full multilingual translation coverage | Language support is present only on selected screens and remains incomplete for the whole system |
| Visualization and graph analytics UI | Still not implemented |

---

## Approach

### Tools

#### Backend / Integration Testing
- Swagger UI, Postman, and direct API verification for the Express backend.  
- MongoDB seed/demo data for deterministic patient, doctor, medication, and report scenarios.  
- RabbitMQ and the consumer worker for async AI-processing verification.  
- MinIO/S3-compatible storage validation for report attachments and exported content.  

#### Web / Mobile Testing
- Manual browser testing for the React/MUI web application.  
- Manual device/emulator testing for the Expo/React Native mobile client.  
- Existing repository test scaffolding: React Testing Library/Jest on web, Jest on mobile, and backend Supertest/Jest scripts that can be extended later.  

### Methods
- Functional testing of patient, doctor, and admin-facing scenarios.  
- API and integration testing across auth, reports, medications, uploads, notifications, exports, and symptom progression.  
- Role-based access validation for protected report and export flows.  
- Cross-platform smoke testing across the web and mobile clients.  
- AI-assisted workflow verification using seeded data, async processing, and report metadata inspection.  

---

## Test Deliverables
- SafeMed Test Plan  
- SafeMed Test Case Excel  

---

## Pass / Fail Criteria
- A test case passes when the observed system behavior matches the expected behavior across the supported client and API path.  
- A test case fails when validation, persistence, access control, notifications, exports, or linked workflows do not meet the documented expected result.  