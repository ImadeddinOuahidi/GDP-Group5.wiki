# Burndown Entry: Functional Requirements Status

Date: April 15, 2026

## Summary

| Category | Count |
| --- | ---: |
| Completed (Completely tested and working) | 0 |
| Completed (Has tests but needs more tests or fixes) | 15 |
| Completed (Untestable in current workspace/integration setup) | 2 |
| Completed (Untested) | 0 |
| Uncompleted | 4 |

## Current Burndown Notes

- Remaining uncompleted final functional requirements: `4`
- Current automated coverage added in the demo project:
  - Backend: `41` passing unit tests and `1` skipped integration test
  - Frontend: `28` passing Jest tests
  - Mobile: `13` passing Jest tests
- Newly covered functional areas in this pass:
  - report submission timestamp defaults and status-history initialization
  - password hashing and schema-level password field protection
  - staff dashboard filtering by severity, date range, and drug name
  - dashboard trend and summary chart rendering
  - patient report-status timeline and doctor-review visibility
- Main remaining risk areas:
  - end-to-end infrastructure-dependent features such as the full AI pipeline and urgent notifications
  - full multilingual coverage across every screen
  - full duplicate workflow alignment with the requirement wording that explicitly calls for AI or ChatGPT identification

## Evidence

- Submission document: [SafeMed Functional Requirements Status](https://github.com/ImadeddinOuahidi/GDP-Group5/blob/main/final_submission/testing/SafeMed_Functional_Requirements_Status.md)
- Final functional requirements page: [Functional Requirements List - Final - Group 5](./Functional-Requirements-List---Final---Group-5)
