# Requirements Document

## Introduction

The Student Record Manager is a browser-based application that allows educators and administrators to manage student data for basic academic use. It provides a clean, simple interface to add, view, edit, and delete student records, with input validation, duplicate prevention, and optional features like search, filtering, sorting, and local storage persistence. The application is built with plain HTML, CSS, and JavaScript to remain beginner-friendly and accessible.

## Glossary

- **Application**: The Student Record Manager web application running in the browser.
- **Student**: An entity with a name, roll number, and subject marks.
- **Record**: A single student entry stored in the Application.
- **Roll_Number**: A unique alphanumeric identifier assigned to a student.
- **Marks**: A numeric score between 0 and 100 (inclusive) for a given subject.
- **Subject**: A named academic course for which a student has a Marks value.
- **Form**: The HTML input form used to enter or edit student data.
- **Table**: The HTML table used to display all student Records.
- **Storage**: The browser's localStorage used to persist Records across sessions.
- **Validator**: The component responsible for checking input correctness.
- **Notification**: A temporary on-screen message indicating success or failure of an action.

---

## Requirements

### Requirement 1: Add a New Student Record

**User Story:** As an educator, I want to add a new student with a name, roll number, and marks for multiple subjects, so that I can maintain an up-to-date list of students.

#### Acceptance Criteria

1. THE Form SHALL include input fields for student name, roll number, and marks for at least one subject.
2. WHEN the user submits the Form, THE Validator SHALL check that no field is empty.
3. IF any required field is empty, THEN THE Validator SHALL display a Notification describing which field is missing.
4. WHEN the user submits the Form with all valid inputs, THE Application SHALL add the student Record to the Table.
5. WHEN a new Record is successfully added, THE Application SHALL display a success Notification.
6. WHEN a new Record is successfully added, THE Application SHALL clear the Form fields.

---

### Requirement 2: Prevent Duplicate Roll Numbers

**User Story:** As an educator, I want the system to prevent duplicate roll numbers, so that each student has a unique identifier.

#### Acceptance Criteria

1. WHEN the user submits the Form, THE Validator SHALL check whether the entered Roll_Number already exists in the stored Records.
2. IF the Roll_Number already exists, THEN THE Validator SHALL display a Notification stating that the Roll_Number is already in use.
3. IF the Roll_Number already exists, THEN THE Application SHALL not add the duplicate Record.

---

### Requirement 3: Validate Marks Input

**User Story:** As an educator, I want marks to be validated as numeric values within a valid range, so that the data remains accurate.

#### Acceptance Criteria

1. WHEN the user submits the Form, THE Validator SHALL check that each Marks value is a number between 0 and 100 inclusive.
2. IF a Marks value is non-numeric or outside the range 0–100, THEN THE Validator SHALL display a Notification identifying the invalid field.
3. IF a Marks value is invalid, THEN THE Application SHALL not add or update the Record.

---

### Requirement 4: Display All Student Records

**User Story:** As an educator, I want to see all student records in a table, so that I can review the full class list at a glance.

#### Acceptance Criteria

1. THE Table SHALL display all stored Records with columns for name, roll number, marks per subject, total marks, average marks, and action buttons.
2. WHEN the Application loads, THE Table SHALL render all Records retrieved from Storage.
3. WHEN no Records exist, THE Table SHALL display a message indicating that no records are available.

---

### Requirement 5: Edit an Existing Student Record

**User Story:** As an educator, I want to edit a student's details, so that I can correct or update information.

#### Acceptance Criteria

1. WHEN the user clicks the Edit button for a Record, THE Form SHALL populate with that Record's existing data.
2. WHEN the user submits the Form while editing, THE Validator SHALL apply the same validation rules as for adding a new Record.
3. WHEN the user submits a valid edited Record, THE Application SHALL update the existing Record in the Table and in Storage.
4. WHEN a Record is successfully updated, THE Application SHALL display a success Notification.
5. WHEN the user submits an edited Record, THE Validator SHALL allow the existing Roll_Number of the Record being edited without treating it as a duplicate.

---

### Requirement 6: Delete a Student Record

**User Story:** As an educator, I want to delete a student record, so that I can remove outdated or incorrect entries.

#### Acceptance Criteria

1. WHEN the user clicks the Delete button for a Record, THE Application SHALL remove that Record from the Table and from Storage.
2. WHEN a Record is successfully deleted, THE Application SHALL display a success Notification.

---

### Requirement 7: Calculate Total and Average Marks

**User Story:** As an educator, I want the application to automatically calculate total and average marks, so that I can assess student performance without manual calculation.

#### Acceptance Criteria

1. WHEN a Record is added or updated, THE Application SHALL calculate the total Marks by summing all subject Marks values for that student.
2. WHEN a Record is added or updated, THE Application SHALL calculate the average Marks by dividing the total Marks by the number of subjects, rounded to two decimal places.
3. THE Table SHALL display the calculated total and average Marks for each Record.

---

### Requirement 8: Search Students

**User Story:** As an educator, I want to search for students by name or roll number, so that I can quickly locate a specific record.

#### Acceptance Criteria

1. THE Application SHALL provide a search input field above the Table.
2. WHEN the user types in the search field, THE Application SHALL filter the Table to show only Records whose name or Roll_Number contains the search string (case-insensitive).
3. WHEN the search field is cleared, THE Application SHALL display all Records in the Table.

---

### Requirement 9: Filter Students by Pass or Fail Status

**User Story:** As an educator, I want to filter students by pass or fail status, so that I can identify students who need additional support.

#### Acceptance Criteria

1. THE Application SHALL provide a filter control with options: All, Passed, and Failed.
2. WHEN the user selects "Passed", THE Application SHALL display only Records where the average Marks is 40 or above.
3. WHEN the user selects "Failed", THE Application SHALL display only Records where the average Marks is below 40.
4. WHEN the user selects "All", THE Application SHALL display all Records.

---

### Requirement 10: Sort Records

**User Story:** As an educator, I want to sort student records by name or marks, so that I can organize the list for easier review.

#### Acceptance Criteria

1. THE Table SHALL provide sortable column headers for name and average marks.
2. WHEN the user clicks a sortable column header once, THE Application SHALL sort the Table in ascending order by that column.
3. WHEN the user clicks the same sortable column header again, THE Application SHALL sort the Table in descending order by that column.

---

### Requirement 11: Persist Records Using Local Storage

**User Story:** As an educator, I want student records to be saved in the browser, so that data is not lost when the page is refreshed.

#### Acceptance Criteria

1. WHEN a Record is added, updated, or deleted, THE Application SHALL write the updated Records array to Storage.
2. WHEN the Application loads, THE Application SHALL read all Records from Storage and render them in the Table.
3. IF Storage contains no data on load, THEN THE Application SHALL initialize with an empty Records array.

---

### Requirement 12: Responsive and Accessible UI

**User Story:** As an educator, I want the application to work on different screen sizes and be easy to use, so that I can access it from any device.

#### Acceptance Criteria

1. THE Application SHALL render correctly on viewport widths from 320px to 1920px without horizontal scrolling.
2. THE Form and Table SHALL reflow to a single-column layout on viewport widths below 600px.
3. THE Application SHALL use semantic HTML elements so that screen readers can interpret the Form and Table structure.
