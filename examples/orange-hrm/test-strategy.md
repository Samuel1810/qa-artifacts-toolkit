# Test Strategy — OrangeHRM Demo

## Goal
Validate critical HR flows (authentication + employee lifecycle) with a small, high-value E2E suite.

## Scope
- In scope: login, add/search/edit/delete employee via PIM
- Out of scope: full module regression, cross-browser, perf/security/a11y

## Key risks
- Authentication blocks all usage (High)
- Employee data integrity (High)
- Destructive actions (delete) (High)

## Approach
- Primary: UI E2E (Cypress)
- Evidence: written test cases + coverage map + run reports
