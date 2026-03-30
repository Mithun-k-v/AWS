# Implementation Plan: Student Record Manager

## Overview

Implement a single-page browser application using plain HTML, CSS, and JavaScript. The app manages student records with add/edit/delete, validation, search, filter, sort, and localStorage persistence. Files: `index.html`, `style.css`, `app.js`.

## Tasks

- [x] 1. Set up project structure and HTML skeleton
  - Create `index.html` with semantic markup: form section, search/filter controls, and table shell
  - Include input fields for student name, roll number, and subject marks (at least one subject)
  - Add search input above the table and a filter select with options: All, Passed, Failed
  - Add sortable column headers for name and average marks
  - Link `style.css` and `app.js`
  - _Requirements: 1.1, 4.1, 8.1, 9.1, 10.1, 12.3_

- [x] 2. Implement CSS layout and responsive styles
  - Write `style.css` with a responsive layout that works from 320px to 1920px
  - Use a single-column reflow for viewports below 600px
  - Style the form, table, notification area, and action buttons
  - _Requirements: 12.1, 12.2_

- [x] 3. Implement the Validator module
  - [x] 3.1 Write the `validate(formData, records, editingRollNumber)` function in `app.js`
    - Check all required fields are non-empty (name, roll number, each subject marks)
    - Check each marks value is numeric and within [0, 100]
    - Check roll number uniqueness, skipping the check when it matches `editingRollNumber`
    - Return `null` on success or a descriptive error string on failure
    - _Requirements: 1.2, 1.3, 2.1, 2.2, 3.1, 3.2, 5.2, 5.5_

  - [ ]* 3.2 Write property test for empty field validation (Property 1)
    - **Property 1: Empty field validation rejects and reports**
    - **Validates: Requirements 1.2, 1.3**

  - [ ]* 3.3 Write property test for valid submission acceptance (Property 2)
    - **Property 2: Valid submission adds record**
    - **Validates: Requirements 1.4**

  - [ ]* 3.4 Write property test for duplicate roll number rejection (Property 4)
    - **Property 4: Duplicate roll number is rejected**
    - **Validates: Requirements 2.1, 2.2, 2.3**

  - [ ]* 3.5 Write property test for invalid marks rejection (Property 5)
    - **Property 5: Invalid marks are rejected**
    - **Validates: Requirements 3.1, 3.2, 3.3**

  - [ ]* 3.6 Write property test for edit mode allowing same roll number (Property 8)
    - **Property 8: Edit mode populates form and allows same roll number**
    - **Validates: Requirements 5.1, 5.5**

- [x] 4. Implement the Model module
  - [x] 4.1 Implement in-memory `records[]` array and CRUD functions: `getRecords`, `addRecord`, `updateRecord`, `deleteRecord`
    - Compute `total` and `average` (rounded to 2 dp) when adding or updating a record
    - _Requirements: 1.4, 5.3, 6.1, 7.1, 7.2_

  - [ ]* 4.2 Write property test for total marks calculation (Property 12)
    - **Property 12: Total marks calculation is correct**
    - **Validates: Requirements 7.1**

  - [ ]* 4.3 Write property test for average marks calculation (Property 13)
    - **Property 13: Average marks calculation is correct**
    - **Validates: Requirements 7.2**

  - [x] 4.4 Implement `loadFromStorage` and `saveToStorage` functions
    - Read/write `"studentRecords"` key in localStorage as JSON
    - Wrap `setItem` in try/catch; show error notification if storage is unavailable
    - Handle malformed JSON by initializing to `[]` and clearing the bad key
    - On load, initialize `records = []` if storage is empty
    - _Requirements: 11.1, 11.2, 11.3_

  - [ ]* 4.5 Write property test for storage round-trip (Property 7)
    - **Property 7: Storage round-trip preserves all records**
    - **Validates: Requirements 4.2, 11.1, 11.2**

- [x] 5. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. Implement the View module
  - [x] 6.1 Implement `renderTable(records)` to build table rows from the records array
    - Each row shows name, roll number, marks per subject, total, average, and Edit/Delete buttons
    - Show an empty-state message when the records array is empty
    - _Requirements: 4.1, 4.3, 7.3_

  - [ ]* 6.2 Write property test for table rendering all required fields (Property 6)
    - **Property 6: Table renders all required fields**
    - **Validates: Requirements 4.1, 7.3**

  - [x] 6.3 Implement `showNotification(message, type)` to display a temporary on-screen message
    - Support `'success'` and `'error'` types with distinct styles
    - Auto-dismiss after a short timeout
    - _Requirements: 1.3, 1.5, 2.2, 3.2, 5.4, 6.2_

  - [ ]* 6.4 Write unit tests for notification display and auto-dismiss
    - _Requirements: 1.5, 5.4, 6.2_

  - [ ]* 6.5 Write property test for success notification on CRUD operations (Property 11)
    - **Property 11: Success notification shown on CRUD operations**
    - **Validates: Requirements 1.5, 5.4, 6.2**

  - [x] 6.6 Implement `populateForm(student)` and `clearForm()` functions
    - _Requirements: 5.1, 1.6_

  - [ ]* 6.7 Write property test for form cleared after successful add (Property 3)
    - **Property 3: Form is cleared after successful add**
    - **Validates: Requirements 1.6**

  - [x] 6.8 Implement `applyFilters()` to read search text, filter selection, and sort state, then call `renderTable`
    - Search: case-insensitive match on name or roll number; empty search shows all records
    - Filter: "Passed" = average >= 40, "Failed" = average < 40, "All" = no filter
    - Sort: ascending/descending by name or average
    - _Requirements: 8.2, 8.3, 9.2, 9.3, 9.4, 10.2, 10.3_

  - [ ]* 6.9 Write property test for search filter correctness (Property 14)
    - **Property 14: Search filters records correctly**
    - **Validates: Requirements 8.2, 8.3**

  - [ ]* 6.10 Write property test for pass/fail filter correctness (Property 15)
    - **Property 15: Pass/Fail filter correctness**
    - **Validates: Requirements 9.2, 9.3, 9.4**

  - [ ]* 6.11 Write property test for sort ordering (Property 16)
    - **Property 16: Sort produces ordered output**
    - **Validates: Requirements 10.2, 10.3**

- [x] 7. Implement the Controller module
  - [x] 7.1 Wire form submit event: run Validator, then call `addRecord` or `updateRecord`, save to storage, re-render, show notification, clear form
    - Track `editingRollNumber` state (null = add mode, string = edit mode)
    - _Requirements: 1.4, 1.5, 1.6, 2.3, 3.3, 5.2, 5.3, 5.4_

  - [x] 7.2 Wire delegated click events on the table body for Edit and Delete buttons
    - Edit: call `populateForm`, set `editingRollNumber`
    - Delete: call `deleteRecord`, save to storage, re-render, show success notification
    - _Requirements: 5.1, 6.1, 6.2_

  - [ ]* 7.3 Write property test for edit updates record in list and storage (Property 9)
    - **Property 9: Edit updates record in list and storage**
    - **Validates: Requirements 5.3**

  - [ ]* 7.4 Write property test for delete removes record from list and storage (Property 10)
    - **Property 10: Delete removes record from list and storage**
    - **Validates: Requirements 6.1**

  - [x] 7.5 Wire search input (`input` event), filter select (`change` event), and sortable column headers (`click` event) to call `applyFilters`
    - Toggle sort direction on repeated clicks of the same column header
    - _Requirements: 8.2, 9.1, 10.2, 10.3_

  - [x] 7.6 Call `loadFromStorage` on page load and render the initial table
    - _Requirements: 4.2, 11.2, 11.3_

- [x] 8. Write unit tests for DOM structure and edge cases
  - [ ]* 8.1 Write unit tests verifying form fields, search input, filter control, and sortable headers are present in the DOM
    - _Requirements: 1.1, 8.1, 9.1, 10.1_

  - [ ]* 8.2 Write unit test for empty-state message when records array is empty
    - _Requirements: 4.3_

  - [ ]* 8.3 Write unit test for empty storage initializing to `[]`
    - _Requirements: 11.3_

- [x] 9. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Property tests use **fast-check** with a minimum of 100 iterations per test
- Each property test must include the comment tag: `// Feature: student-record-manager, Property N: <property_text>`
- Unit tests and property tests are complementary — both are needed for full coverage
