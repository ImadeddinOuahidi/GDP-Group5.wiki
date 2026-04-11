# Burndown Entry: Functional Requirements Status

Date: April 10, 2026

## Summary

| Category | Count |
| --- | ---: |
| Completed (Completely tested and working) | 0 |
| Completed (Has tests but needs more tests or fixes) | 11 |
| Completed (Untestable in current workspace/integration setup) | 2 |
| Completed (Untested) | 3 |
| Uncompleted | 5 |

## Current Burndown Notes

- Remaining uncompleted final functional requirements: `5`
- Current automated coverage added in the demo project:
  - Backend: `37` passing unit tests and `1` skipped integration test
  - Frontend: `23` passing Jest tests
  - Mobile: `13` passing Jest tests
- Newly covered functional areas in this pass:
  - patient report submission service paths
  - staff login and profile access service paths
  - secure upload validation and upload request behavior
  - unauthorized access and role-based access middleware
  - summary-statistics and report-status service paths
- Main remaining risk areas:
  - end-to-end infrastructure-dependent features such as the full AI pipeline and urgent notifications
  - full multilingual coverage across every screen
  - full duplicate workflow alignment with the requirement wording that explicitly calls for AI or ChatGPT identification

## Evidence

- Submission document: [SafeMed Functional Requirements Status](https://github.com/ImadeddinOuahidi/GDP-Group5/blob/main/final_submission/testing/SafeMed_Functional_Requirements_Status.md)
- Final functional requirements page: [Functional Requirements List - Final - Group 5](./Functional-Requirements-List---Final---Group-5)
